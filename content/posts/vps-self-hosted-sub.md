Title: 一台 93MB 内存的小鸡，自建节点加私有订阅
Date: 2026-12-09 12:20
Category: 折腾
Tags: VPS, xray, Cloudflare, Workers, 订阅
Slug: vps-self-hosted-sub
Summary: NAT 小鸡跑 xray，套上 Cloudflare，再用自己的 Worker 发订阅链接。写给第一次折腾的朋友。

前几天手上多了一台 NAT 小鸡，Alpine 系统，内存 93MB，硬盘不到 1G。这么小的机器能干嘛？跑个节点刚刚好~

折腾了一整天，从装节点到自己发订阅，顺手还加了去广告和住宅 IP 分流。记下来，给想自己动手的朋友当个参考，也给以后忘了的自己留个底。

## 先搞明白几个词

刚接触的话，下面几个词会反复出现：

- VPS / 小鸡：一台租来的远程服务器。NAT 小鸡是共享公网 IP 的便宜货，只给你几个映射端口。
- 节点：服务器上跑着的代理程序，这里用的是 xray。
- 订阅链接：一个网址，客户端（Clash、v2rayN、小火箭这些）打开它，就能拿到一串节点配置，不用一个个手动填。
- Cloudflare（CF）：帮你的域名做 CDN。流量先到 CF，再转到你的服务器，服务器的真实 IP 藏在后面。

整体就是这么一条路：

```
手机/电脑客户端 → Cloudflare → 你的 VPS（xray）→ 目标网站
                     ↑
        订阅链接（Cloudflare Worker 生成）
```

## 要准备的东西

1. 一台 VPS。NAT 小鸡也行，记住商家给的端口映射，比如外部 3528 对应内部 80。
2. 一个托管在 Cloudflare 的域名。
3. Cloudflare 账号的 Global API Key（个人资料 → API 令牌 → Global API Key）。

**Global API Key 权限很大，等于账号钥匙，别发给任何人，别写进公开仓库。**

## 第一步：装节点

我用的是 byJoey 的 [xray-cf-lite](https://github.com/byJoey/xray-cf-lite)，一个脚本搞定，不用装面板，256MB 内存的机器都能跑。

SSH 登录 VPS，Alpine 先装 bash：

```bash
apk add bash curl jq
bash <(curl -fsSL https://raw.githubusercontent.com/byJoey/xray-cf-lite/main/xray_cf_lite.sh)
```

选「1. 安装节点」，按提示填：

- 子域名，比如 `node.example.com`
- CF 邮箱和 Global API Key
- 协议：vless、trojan、vmess 三个都要了
- NAT 的话，每个协议填一组「内部端口 / 外部端口」

脚本会自己把 DNS 记录、SSL、回源端口规则（Origin Rules）在 CF 那边配好。装完以后输入 `x` 就能再调出菜单。

有一点要注意：脚本为了让节点顺利通过 CF，会把这个域名的安全级别、浏览器检查、Bot Fight 都关掉。同一个域名下要是还有别的网站，心里得有个数。

## 第二步：订阅链接为什么要自己发？

脚本装完会给一个订阅链接，走的是公共的优选工具站。链接里直接带着你的 UUID（相当于节点密码）。公共的东西用着总不踏实，谁知道日志里留了什么呢？

于是我把 [yx-auto](https://github.com/byJoey/yx-auto) 的代码搬到自己的 Cloudflare 账号下，做成一个私有 Worker。它干的活是：

- 拿到你的节点信息；
- 再配上一批「优选 IP」和「优选域名」（CF 节点里在国内连得比较快的那些），每个生成一个节点；
- 打包成客户端认得的格式吐出来。

### 加一层锁

yx-auto 原版是谁拿到链接谁就能用，UUID 还明晃晃写在网址里。我在外面套了一层，只认一个自己定的暗号（TOKEN），对不上一律回 404：

```javascript
const PROTOS = {
  vless:  { ev: 'yes', et: 'no',  mess: 'no',  suffix: 'vl' },
  trojan: { ev: 'no',  et: 'yes', mess: 'no',  suffix: 'tr' },
  vmess:  { ev: 'no',  et: 'no',  mess: 'yes', suffix: 'vm' },
};
export default {
  async fetch(request, env, ctx) {
    const url = new URL(request.url);
    const m = url.pathname.match(/^\/([^\/]+)\/(vless|trojan|vmess)$/);
    if (!m || !env.TOKEN || m[1] !== env.TOKEN) return new Response('Not Found', { status: 404 });
    const p = PROTOS[m[2]];
    const q = new URLSearchParams({
      domain: env.DOMAIN, epd: 'yes', epi: 'yes', egi: 'no', dkby: 'yes', ipv6: 'no',
      ev: p.ev, et: p.et, mess: p.mess, path: `/${env.PATH_PREFIX}-${p.suffix}`,
    });
    const t = url.searchParams.get('target'); if (t) q.set('target', t);
    const inner = new URL(`https://${env.DOMAIN}/${env.UUID}/sub?${q}`);
    return upstream.fetch(new Request(inner, request), env, ctx);
  }
};
```

这里的 `upstream` 就是 yx-auto 原来的那个 `export default` 对象，改个名字留在同一个文件里。

### 部署步骤

1. CF 控制台 → Workers 和 Pages → 新建一个 Worker，把改好的代码贴进去，部署。
2. Worker 的「设置 → 变量和机密」里加四个：
    - `DOMAIN`：节点域名，比如 `node.example.com`
    - `PATH_PREFIX`：安装时的 WS 路径前缀（`x` 菜单里「查看当前配置」能看到）
    - `UUID`：节点 UUID，**选「机密」类型**
    - `TOKEN`：自己编一串长一点的随机字符，**也选「机密」**
3. 「设置 → 域和路由」里绑一个自己的子域名，比如 `sub.example.com`。`workers.dev` 的默认地址在国内经常打不开。

UUID 和 TOKEN 都存在 CF 的机密里，代码里一个字都没有，代码就算给别人看也没关系。

### 用起来

订阅地址长这样：

```
https://sub.example.com/你的TOKEN/vless
https://sub.example.com/你的TOKEN/trojan
https://sub.example.com/你的TOKEN/vmess
```

v2rayN、小火箭直接导入。Clash 系的客户端在后面加 `?target=clash`。

哪天觉得链接泄露了？去 Worker 里把 TOKEN 改掉就行，旧链接立刻失效。

## 第三步：小内存的几个照顾

93MB 内存跑 xray，说宽裕是假的。我做了这几件事：

- 关访问日志：xray 默认每个连接记一行，硬盘和内存都吃不消，改成只记错误。
- 限制 Go 内存：`/etc/conf.d/xray` 里加 `GOMEMLIMIT=24MiB` 和 `GOGC=50`，让它早点回收内存。
- 加 swap：256MB 的 swap 文件，再加 128MB 的 zram（压缩内存）。
- 看门狗：写个小脚本每分钟查一次，内存快见底就清缓存，实在不行重启 xray。

现在 xray 平时只占 16MB 左右，开了十几个小时没出过事。

## 第四步：顺手加的小功能

这几项不加也能用，看自己需要。

去广告：每周自动拉一份广告域名清单（MetaCubeX 的 category-ads-all），写进 xray 的路由规则，命中直接丢弃。广告少了，流量也省了。

住宅 IP 分流：VPS 是机房 IP，有些 AI 网站、Reddit、Twitter 对机房 IP 不太友好。我手上有美国的住宅代理，在 xray 里加一个出口，只让这几类网站走住宅 IP，其他还是走 VPS 直连。住宅代理一般按流量算钱，只分一部分过去更省。

故障切换：住宅代理备了两个，脚本每 5 分钟测一次当前用的那个，连续两次不通就换另一个，两个都挂了就先直连，等恢复了再切回来。开了 13 个小时，查了 174 次，一次都没切过，还挺稳~

防火墙：只开 SSH 和节点用的几个端口，其他全关。同一个 IP 一分钟内连 SSH 超过 5 次就拦掉，挡一挡扫端口和爆破的。

## 踩过的坑

- **UUID 写进公开链接了。** 一开始用公共站的订阅链接，后来想想不放心，把 UUID 换了一个，才有了上面的私有 Worker。早知道一开始就自己发。
- **大的屏蔽清单塞不进去。** 想换成 HaGeZi 那种几万到几十万条的清单，测了一下，最小的 light 版（八万多条）xray 就要吃掉近 60MB 内存，小鸡根本扛不住。小鸡还是用小清单，大清单交给 DNS 那边去处理吧。

前后折腾下来，一台小鸡，节点、订阅、去广告、住宅 IP 全齐了。东西都在自己手里，用着踏实多了，大概这就是折腾的乐趣吧？
