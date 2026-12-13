Title: 谷歌云白嫖一台免费服务器，顺便把坑都踩了一遍
Date: 2026-12-13 09:30
Category: 折腾
Tags: GCP, 谷歌云, VPS, xray, Cloudflare, WARP
Modified: 2026-12-13 22:00
Slug: gcp-free-vps
Summary: 谷歌云永久免费的 e2-micro，从注册、建机到搭节点、限流量、安全加固，一步步写给第一次玩的朋友，踩过的坑都标出来了。

周末一大早，账单页面上那个 $0.00 看着特别顺眼。

谷歌云（GCP）有一台永久免费的小机器，e2-micro，2 核共享 CPU、1G 内存，跑个节点、挂个小脚本足够了。听着简单，真动手才发现，一不小心就会被扣钱。前前后后折腾了一个多礼拜，重建过一次机器，删过一台误开的，最后才稳定下来。记下来，给想白嫖的朋友少走点弯路~

## 先说清楚：免费的到底是什么

官方的 Free Tier 写得很清楚，每个结算账号每个月：

- 1 台 e2-micro，只能在这三个区：`us-west1`（俄勒冈）、`us-central1`（爱荷华）、`us-east1`（南卡）
- 30 GB 标准永久磁盘（standard persistent disk）
- 1 GB 从北美出去的流量，**发往中国和澳大利亚的流量不算在免费里**

这 1 GB 是默认的高级层（Premium）网络。网络改用标准层（Standard）的话，每个月有 200 GiB 免费出站，宽裕多了。IPv6 用标准层目前还是预览版，下面会讲怎么设。

注意，免费是按时间算的，不是按台数。一个月 720 多个小时，开两台 e2-micro，免费时长就用一半的时间耗光了，后半个月照样收钱。

另外两个容易误会的：

- 新用户有 $300 试用金，90 天有效，这是另一回事，过期就没了。e2-micro 免费是一直有的。
- 公网 IPv4 **不免费**。每小时 $0.005，每个账号每个月只送 1 小时，挂满一个月大概 $3.6。

## 要准备的东西

1. 一个谷歌账号
2. 一张能付外币的信用卡（注册时会预授权一笔 $0~1，过几天退回，不是真扣）
3. 一个托管在 Cloudflare 的域名（后面走隧道用，不想搭节点可以不要）

## 第一步：注册，先把预算警报设上

打开 [Google Cloud 控制台](https://console.cloud.google.com/)，按提示绑卡。新账号会自动建一个项目叫 My First Project。

进去第一件事不是开机器，是设预算：结算 → 预算和提醒 → 创建预算，金额填 $1，提醒比例勾 50% 和 100%。

**预算只会发邮件提醒，不会帮你自动关机。** 真要卡死花费，得靠后面在机器上自己限流量。

顺手去 [Google Developer Program](https://me.developers.google.com/) 看看有没有赠金。我这个普通账号居然挂着 4 张 $10 的 Gen AI 和 Cloud 赠金一直没领，在「福利」里选上结算账号点 Apply 就到账了，整个 GCP 都能抵。白捡 $40，不领白不领！

## 第二步：建一个 IPv6 网络（省钱关键）

既然 IPv4 要钱，那就干脆只用 IPv6。

VPC 网络 → 创建 VPC 网络，自定义子网：

- 区域选 `us-west1`（或另外两个免费区）
- IP 栈类型选「IPv4 和 IPv6（双栈）」
- IPv6 访问类型选「外部」
- 有网络层级选项的话选 Standard（标准层）

**坑一：网络层级是跟着子网走的。** 我一开始用的子网是默认的高级层（Premium），免费出站只有 1 GB，标准层有 200 GiB，差了两百倍！后来想换标准层，发现已有 IPv6 的机器根本不让换子网，只能删掉实例，保留磁盘，在新子网上重建。所以一开始就建对，省得折腾。

防火墙只留一条：允许 `35.235.240.0/20` 访问 tcp 22。这是谷歌 IAP 的地址段，后面在网页上 SSH 就靠它。别的入站一律不开。

默认的 default 网络带着几条全放行的规则，用不上就整个删掉。

## 第三步：开机器

Compute Engine → 虚拟机实例 → 创建实例：

| 项目 | 选什么 |
| --- | --- |
| 区域 | us-west1-b（跟子网同一个区） |
| 机器类型 | e2-micro |
| 启动磁盘 | Debian 12，**标准永久磁盘**，30 GB |
| 网络 | 选刚建的 IPv6 子网，外部 IPv4 选「无」 |
| 服务账号 | 不用就选「无服务账号」 |
| 安全 | 勾上安全启动（Secure Boot） |

**坑二：磁盘类型默认是「平衡永久磁盘」(balanced)，它不在免费范围里。** 一定要手动改成标准（standard）。

**坑三：外部 IPv4 默认是「临时」，开着就按小时扣钱。** 选「无」。

**坑四：别手滑多建一台。** 我有一次在控制台点着点着多出来一台实例，还带着 IPv4，发现时已经跑了好几天。两台一起吃免费时长，月底准超。建完回列表数一下，只留一台。

建好后在实例那一行点 SSH，浏览器里就弹出终端了，不用自己配密钥。

## 第四步：搭节点

机器只有 IPv6，客户端那边很多网络只有 IPv4，怎么连？用 Cloudflare 的固定隧道（Argo Tunnel）。机器主动连出去到 Cloudflare，不用开任何入站端口，客户端连 Cloudflare 就行。

节点我用的是 xray，XHTTP 传输，cloudflared 把域名指到本机的 `localhost:8001`。安装过程跟 [上一篇 93MB 小鸡]({filename}/posts/vps-self-hosted-sub.md) 差不多，这里不重复了。

**隧道令牌（Token）别放进实例的「元数据」里。** 元数据项目里谁都能看，机器上的任何程序也能读。我原先图省事放在那，后来体检时挪到了只有 root 能读的文件里：

```
# /etc/xray/cf.env，权限 600
TUNNEL_TOKEN=你的令牌
```

cloudflared 的 systemd 服务里加一行 `EnvironmentFile=/etc/xray/cf.env`，启动命令里去掉 `--token xxx`，它会自己从环境变量读。这样 `ps` 也看不到令牌了。

## 第五步：自己给流量上锁

预算只报警不刹车，那就在机器上自己刹。下面这个小脚本每 5 分钟看一眼网卡发出去多少，一个月超过上限就把节点停了，下个月 1 号自动恢复。标准层我设 180 GiB，留 20G 余量；还在高级层的话，改成 800 MiB：

```
#!/bin/bash
# /root/cap.sh：每月出站超过上限停服务
LIMIT=$((180*1024*1024*1024))   # 高级层改成 $((800*1024*1024))
NIC=ens4
ST=/var/lib/cap; mkdir -p $ST
M=$(date +%Y-%m)
if [ "$(cat $ST/month 2>/dev/null)" != "$M" ]; then
  echo $M > $ST/month; echo 0 > $ST/used; rm -f $ST/last
  systemctl start xray cloudflared
fi
NOW=$(cat /sys/class/net/$NIC/statistics/tx_bytes)
LAST=$(cat $ST/last 2>/dev/null || echo $NOW)
[ $NOW -lt $LAST ] && LAST=0   # 重启过，计数器从 0 开始
USED=$(( $(cat $ST/used) + NOW - LAST ))
echo $USED > $ST/used; echo $NOW > $ST/last
[ $USED -gt $LIMIT ] && systemctl stop xray cloudflared
```

```
chmod 700 /root/cap.sh
(crontab -l; echo '*/5 * * * * /root/cap.sh') | crontab -
```

余量是留给系统更新和别的杂七杂八的。

再省一点：在 xray 的路由里把广告域名丢进黑洞，发往中国 IP 的也拦掉（这部分本来就不免费）。澳大利亚同理，也不在免费里。xray 自带的 geoip.dat 是精简版，没有澳大利亚，我换成了 Loyalsoldier 的完整版 `geoip-full.dat`，规则里写 `ext:geoip-full.dat:au` 就能拦，内存几乎没涨。如果只有 1 GB，视频站（YouTube、Netflix、B 站这些）也一起拦了吧，刷两个视频就没了。我换到标准层以后，视频就放开啦~

## 第六步（可选）：没 IPv4 的网站怎么办

纯 IPv6 机器有个尴尬：只有 IPv4 的网站打不开，比如 GitHub。

办法是套一层 Cloudflare WARP：用 [wgcf](https://github.com/ViRb3/wgcf) 注册一个免费 WARP 账号，生成 WireGuard 配置，只让 IPv4 走 WARP，IPv6 照旧直连。出口 IP 会变成 Cloudflare 的，想换就重新注册一个账号。

**坑五：别让所有流量都走 WARP。** 下面这几个地址必须留在原来的网关上，不然机器会跟谷歌失联：

- `169.254.169.254`：元数据服务器，机器靠它拿配置
- `35.235.240.0/20`：IAP，网页 SSH 走这
- `10.0.0.0/8`：内网

我改路由的时候加了个 4 分钟自动回滚，改坏了也能自己恢复，强烈建议这么干。失联的机器只能停机救援，麻烦得很。

## 第七步：体检加固

都跑起来以后，顺手做一轮安全检查：

- SSH：禁止 root 登录、禁止密码登录、最多试 3 次（在 `/etc/ssh/sshd_config.d/` 下面加个配置文件，`sshd -t` 测过再 reload）
- 打开自动安全更新：`apt install unattended-upgrades`
- 配置文件和 WireGuard 密钥都改成只有 root 能读：`chmod 600`
- 关掉没用的监听，比如 systemd-resolved 的 LLMNR（5355 端口）
- 实例开「删除保护」，免得手滑删了
- 不用的 API（Drive、Firestore 之类）可以关掉
- 域名那边，Cloudflare 的「SSL/TLS → 边缘证书」里把最低 TLS 版本调到 1.2，再打开 HSTS。TLS 1.3 是默认就开着的，这么一调 SSL Labs 直接给 A+
- xray、geoip/geosite 规则文件、cloudflared 都不会自己更新。我写了个脚本每周跑一次：下载新版、校验哈希、测一下配置，节点不通或者内存不够就自动退回旧版

我那台检查下来，7 天里 SSH 失败登录 0 次，毕竟只有 IAP 能进。

## 第八步：开 BBR，顺手提个速

BBR 是谷歌自己搞的 TCP 拥塞控制算法，丢包多、延迟高的线路上比默认的 cubic 快不少。Debian 12 的内核自带，只是默认没开。我那台一查，还是 cubic....

网上有一键脚本，比如 [bbr-script](https://github.com/adsorgcn/bbr-script)，带换 BBRv3 内核的选项。小鸡上我不建议换内核，重启起不来只能停机救援，不值当。原生 BBR 两行配置就够，不用重启：

```
echo tcp_bbr | sudo tee /etc/modules-load.d/bbr.conf
sudo modprobe tcp_bbr
printf 'net.core.default_qdisc=fq\nnet.ipv4.tcp_congestion_control=bbr\n' | sudo tee /etc/sysctl.d/99-bbr.conf
sudo sysctl -p /etc/sysctl.d/99-bbr.conf
cat /proc/sys/net/ipv4/tcp_congestion_control   # 显示 bbr 就成了
```

**小坑：普通用户直接敲 `sysctl` 会提示找不到命令**，它在 `/sbin` 下面，前面加 `sudo` 就行。写进 `sysctl.d` 以后，重启也会自动生效。

## 第九步：备份一份，坏了能重建

机器上改了这么多东西，哪天手滑或者被回收，从头再来可受不了。我把配置都打包放进了 GitHub 的私有仓库：

- xray、cloudflared、WireGuard 的配置，cap.sh 和各种定时任务的脚本
- 一个 `restore.sh`：新开一台 Debian 12，跑一下就自动装软件、建 swap、注册新的 WARP、下载 xray 和 cloudflared、把配置放回原位
- 一份 README，按顺序写清楚重建步骤

**令牌、代理密码、WARP 私钥这些，备份前一律打码，别写进仓库，私有的也不行。** 重建时让脚本从环境变量里读，现填就是了。

## 还有几个小坑

- **Cloud Shell 粘贴长命令会吞换行。** 一长串脚本贴进去经常变成一行乱码。用 Cloud Shell 右上角菜单的「上传」把脚本传上去，再 `bash 脚本名` 执行，稳多了。
- **数据中心 IP 会被一些网站当机器人。** 我想在这台机器上跑个自动登录续期的脚本，Cloudflare 的人机验证死活过不去，最后挪到 GitHub Actions 上才成。
- **改网络、换子网之前先看清楚能不能回头。** 能用新建代替修改的，先新建、验证好，再删旧的。

## 最后

折腾完看了眼账单，本月用量 $1.80，全被免费额度抵掉，实付 $0。

一台免费机器，要守住「免费」两个字，比搭起来难多了....设预算、关 IPv4、选对磁盘、用标准层、自己限流量，这几样做到，基本就不会收到账单惊喜了。
