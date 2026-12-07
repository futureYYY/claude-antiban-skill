# 双服务器链式：让 AdsPower 不开本机 Clash 也有美国出口

> 适用：AdsPower 需要一个固定的美国出口，但本机不想常驻 Clash。
> 手里有两台海外服务器：一台**国内可达的中转**（韩国 / 香港 / 日本），一台**美国出口**。

## 一、先把结论说清楚

- **AdsPower 只接受一个代理端点**：HTTP / HTTPS / SOCKS5 / SSH；它不支持 Shadowsocks，也**不会自己把两个代理串起来**。
- 所以「双服务器链式」必须**在服务端实现**：AdsPower 只连中转，中转再把流量转给美国。
- 直连测试结论：**明文 SOCKS5 在跨境线路上会被间歇重置**（表现为时通时断、`ERR_CONNECTION_RESET`、8 秒超时）；换成 **SSH 加密隧道**才稳定。
- 最终效果：网站看到**美国 IP**；**美国出口服务器只看到中转 IP**，看不到你家宽；中转服务器会记录你的家宽 IP（SSH 登录日志）——它不是跑 Claude 的那台，可接受。

## 二、拓扑

```
AdsPower
  │  SSH（22 端口，加密、密码认证）
  ▼
中转服务器（韩国/香港/日本）  ── 专用账号 sshd 动态转发
  │  iptables 按 UID 劫持（只匹配这个账号）
  ▼
本机 gost redirect ──SS（加密）──▶ 美国出口服务器:34567 ──▶ 网站
  │
  └─ unbound DNS ──TCP 经同一条链──▶ 美国 ──▶ 1.1.1.1 / 8.8.8.8
```

链路是两跳：**AdsPower → 中转 → 美国**。对 AdsPower 来说，它只看见一个 SSH 代理。

### 为什么服务器之间也用 SS，而不是明文 SOCKS5

- SOCKS5 只转发、不加密：韩国→美国这一段在公网是明文，SOCKS5 账号密码、目标域名、流量特征都能被看见，理论上可被篡改；
- 网站内容多是 HTTPS，账号密码不会因此被直接读走，但"代理凭据被嗅探 + 流量可被改写"仍是真实风险；
- SS（Shadowsocks）对这一段做加密和认证，gost 用 `-F=ss://method:password@host:port` 即可；
- 结论：**跨境段 / 服务器到服务器段一律用 SS；SOCKS5 只用于本机回环（如 `127.0.0.1:1080`）或可信内网**。

## 三、前置条件（先实测，别假设）

1. **家宽 → 中转的 22 端口可达**。注意：美国→中转通 **不等于** 家宽→中转通；必须在关掉本机代理的状态下，从家宽 `Test-NetConnection <中转IP> -Port 22` 实测。
2. **中转服务器**：Ubuntu / Debian，可 sudo，能装 gost、unbound；最好是非生产机（如果是生产机，只加专用账号和独立服务，不碰 80/443）。
3. **出口服务器**：优先跑一个 **Shadowsocks**（如 shadowsocks-libev / gost `-L=ss://method:password@0.0.0.0:34567`），让"中转 → 出口"这一段也是加密的；只有实在没有 SS 时才退回带认证的 SOCKS5，并尽量只在中转/回环内使用。
4. 云厂商（阿里云/腾讯云等）的**安全组/防火墙**与机器内 UFW 是两层，两边都要放行。

## 四、配置步骤

### Step 1 · 中转服务器建专用账号

```bash
sudo useradd -m -s /bin/bash relayuser
echo 'relayuser:<强随机密码>' | sudo chpasswd
```

密码用 32 位十六进制随机即可（例如 `openssl rand -hex 16`）。不要复用 root 密码。

### Step 2 · sshd 只对这个账号开密码认证

新建 `/etc/ssh/sshd_config.d/50-relayuser.conf`：

```
Match User relayuser
    PasswordAuthentication yes
    KbdInteractiveAuthentication no
    AllowTcpForwarding yes
    PermitOpen any
```

然后 `sudo sshd -t && sudo systemctl reload ssh`。
注意：全局仍然保持 `PasswordAuthentication no`，root/其他账号继续只认密钥。

### Step 3 · 中转装 gost，提供「透明转发 → 美国」

```bash
# gost v2 发布资产名是 gost_<版本>_linux_amd64.tar.gz
# 上游优先用 SS（加密）；-F=ss://method:password@host:port
gost -L=redirect://127.0.0.1:22345 \
     -F=ss://chacha20-ietf-poly1305:<美国SS密码>@<美国出口IP>:34567
```

- `redirect://` 会读 `SO_ORIGINAL_DST`，保留浏览器真正想访问的目标；
- `-F ss://...` 把连接从美国发出去，**韩国→美国这一段也是加密的**；
- 如果只有明文 SOCKS5 可用（`-F socks5://user:pass@<美国出口IP>:28443`），要清楚这一段在公网是明文：SOCKS5 凭据、目标域名可见，且可被篡改（HTTPS 内容仍受 TLS 保护）；能换 SS 就换。
- 用 systemd 托管（`Restart=always`），进程以 root 运行（透明代理需要）。

### Step 4 · 按 UID 劫持（只影响这个账号）

```bash
# relayuser 的普通 TCP（除 DNS 53）→ gost
iptables -t nat -A OUTPUT -m owner --uid-owner relayuser -p tcp ! --dport 53 \
  -j REDIRECT --to-ports 22345

# relayuser 的 DNS（UDP/TCP 53）→ 本机 unbound
iptables -t nat -A OUTPUT -m owner --uid-owner relayuser -p udp --dport 53 \
  -j REDIRECT --to-ports 5353
iptables -t nat -A OUTPUT -m owner --uid-owner relayuser -p tcp --dport 53 \
  -j REDIRECT --to-ports 5353

# unbound 自己的 TCP DNS → gost（让 DNS 也从美国出去）
iptables -t nat -A OUTPUT -m owner --uid-owner unbound -p tcp --dport 53 \
  -j REDIRECT --to-ports 22345
```

要点：
- **必须是普通用户**（非 root）才能用 `--uid-owner` 区分；sshd 动态转发正是以登录用户身份去建连的；
- 规则建议放进一个 oneshot 的 systemd 服务里（`ExecStart` 幂等加、`ExecStop` 删），重启自动恢复；
- 只匹配专用账号，**不影响同机其它服务**。

### Step 5 · DNS 美国化（unbound）

安装 unbound，新建 `/etc/unbound/unbound.conf.d/relay-dns.conf`：

```
server:
    interface: 127.0.0.1@5353
    access-control: 127.0.0.0/8 allow
    do-ip4: yes
    do-ip6: no
    do-udp: yes
    do-tcp: yes
    tcp-upstream: yes
forward-zone:
    name: "."
    forward-addr: 1.1.1.1
    forward-addr: 8.8.8.8
```

这样：
- 专用账号的 DNS 查询被劫持到 unbound（5353）；
- unbound 用 **TCP** 向上游查询，而它的 TCP 出站又被劫持进 gost → 美国。

不做这一步的后果：**IP 显示美国，DNS 却显示中转国（韩国/日本）**，轻微不一致。

### Step 6 · 防火墙

- 中转机 UFW 放行 22（能用固定来源 IP 最好；家庭 IP 会变，可先放开 + 强密码 + fail2ban）；
- 云厂商控制台的**安全组 / 轻量应用服务器防火墙**放行 22；
- 出口服务器的 **SS 端口（如 34567）** 要对中转 IP 放行；
- **不要对浏览器代理端口使用 `ufw limit`**（见踩坑第 2 条）。

### Step 7 · AdsPower 环境配置

| 字段 | 值 |
|---|---|
| 代理类型 | **SSH** |
| 主机 | `<中转服务器IP>` |
| 端口 | `22` |
| 代理账号 | `relayuser` |
| 代理密码 | 第 1 步生成的强密码 |
| WebRTC | **禁用**（SSH 只带 TCP） |
| 启动参数（高级设置） | `--disable-quic`（防 QUIC/UDP 绕过隧道直连） |

### Step 8 · 验收（缺一不可）

1. 环境内打开 `https://ipinfo.io`：出口 = **美国出口 IP**；
2. `https://ippure.com/DNS-Leak-Detect.html`：全部为**美国**解析器（Cloudflare / Google 等），没有中转国、没有中国；
3. `https://ippure.com/Browser-WebRTC-Leak-Detect.html`：显示**未检测到 WebRTC IP 泄露**（无候选）；
4. 出口服务器侧 `journalctl` / `ss`：来源应是**中转 IP**，不是家宽 IP；
5. 中转服务器 `auth.log`：能看到家宽 IP 的 SSH 登录（这是唯一会记录家宽的地方）。

## 五、踩坑清单（按踩到的顺序）

| 现象 | 根因 | 解法 |
|---|---|---|
| AdsPower「检查代理」红字「连接测试失败」、启动页「代理失败」 | AdsPower 自身的 IP 检测接口 bug：日志里 `[CHECK_CLIENT_IP_DOMAIN] … Protocol "http:" not supported. Expected "https:"`，而服务器侧**零连接** | 无视红字，以环境内 `ipinfo` / 实际浏览为准；不要把服务器改坏去迎合它 |
| 代理「时通时断」、浏览器偶发打不开 | 对代理端口用了 `ufw limit`：浏览器一开就是十几条并发，超过每 30 秒 6 条会被**静默 DROP**；`dmesg` 里有 `[UFW LIMIT BLOCK] SRC=<家宽> DPT=<端口>` | 改成 `ufw allow`；限速只用于 SSH 这类单连接场景 |
| 明文 SOCKS5 直连：`ERR_CONNECTION_RESET` / 8 秒超时 | 跨境线路对非标端口的明文代理做间歇重置 | 换 **SSH 加密隧道**（或其它加密传输）；不要反复调参数 |
| 中转→美国用了明文 SOCKS5 | 这一段不加密，SOCKS5 凭据/目标域名可见，可被篡改 | 把 `-F` 改成 `ss://method:password@美国:34567`；SOCKS5 只留在本机回环 |
| 云服务器放行后，美国侧能连、家宽仍超时 | 云厂商安全组/防火墙与 UFW 是两层；境外到中转通 ≠ 家宽到中转通 | 控制台放行 + 家宽实测；不通就换端口/换线路 |
| IP 美国、DNS 却是韩国/日本/中国 | DNS 在中转服务器本地解析，没有走美国 | unbound + `tcp-upstream` + 按 UID 劫持 DNS 进 gost |
| WebRTC 检测出本地/中转 IP | 选了「代理 UDP / 真实」；SSH 带不了 UDP，浏览器回退直连 | WebRTC 选**禁用**；启动参数加 `--disable-quic` |
| 配好后美国服务器仍能看到家宽 IP | 之前做过直连测试，日志/连接表有旧记录，或 SSH 直接连了美国 | 新流量走中转后美国只见中转；旧记录按需清理（dmesg/journal/conntrack） |
| 配了按 UID 劫持却完全不生效 | 用 root 登录的会话；`--uid-owner` 无法区分 root 的流量 | 用普通专用账号登录；sshd 动态转发以该用户身份建连 |
| 中转机是生产机，怕影响站点 | 全局代理/改默认路由会波及 80/443 | 只加专用账号、独立服务、按 UID 的规则；不动现有服务 |
| 换密码/换端口后 AdsPower 连不上 | AdsPower 里存的是旧凭据 | 改密码后在 AdsPower 同步更新；凭据文件权限 600 |

## 六、和「本机 Clash 链式」怎么选

| | 本机 Clash 链式 | 双服务器 SSH 链式 |
|---|---|---|
| 本机要开 Clash | 要（托盘常驻） | **不用** |
| 网站看到 | 美国 IP | 美国 IP |
| 出口服务器看到 | 日本/中转 IP | 中转 IP |
| 家宽 IP 落在哪 | 本机（不落服务器） | **中转服务器**（SSH 日志） |
| 本机依赖 | Clash + 订阅 | 一个 SSH 客户端（AdsPower 内置） |
| 适合 | 已有稳定机场、接受托盘常驻 | 不想开 Clash、手里有中转服务器 |

## 七、回退

```bash
sudo systemctl disable --now <redirect服务> <rules服务>
sudo rm /etc/ssh/sshd_config.d/50-relayuser.conf && sudo systemctl reload ssh
sudo userdel -r relayuser
# 删除对应的 iptables 规则 / 关闭 22 放行
```

AdsPower 里改回 `127.0.0.1:7897`（本机 Clash）或其它代理即可。美国出口的 SS（或 SOCKS5）可以保留，不影响。
