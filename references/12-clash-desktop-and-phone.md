# 桌面与手机 Clash 现状配置（对照手册）

> 用途：把"现在实际在跑的"桌面 Clash Verge Rev 与手机 Clash Meta for Android（CMFA）配置写成可复刻的写法。
> 本文件所有地址、密码均为占位符；真实值放在你自己的私有笔记里，**不要写进开源 skill**。

## 一、桌面 Clash Verge Rev

### 1. 架构

```
Clash Verge（global 模式）
  ├─ 日本机场入口（SS，订阅自带，名字必须逐字精确）
  │     └─ 美国出口节点：type ss + dialer-proxy = "日本节点精确名"
  ├─ （可选）KR 中转节点：type ss → 韩国 gost（服务端 -F 转发到美国，见 references/11）
  └─ （可选）不开 Clash 的桌面浏览器：ssh -N -f relay-webjump
        └─ 本机 127.0.0.1:1080（SOCKS 在 SSH 内）→ 中转按 UID 重定向进同一条 SS 链（见 references/11 五之二）
```

### 2. 节点是在 profile 脚本里注入的（不是手改 clash-verge.yaml）

Clash Verge 的 profile 支持一个 JS 脚本，每次应用配置时执行，往 `config.proxies` / `proxy-groups` / `dns` 里注入节点与策略。典型写法：

```js
function main(config, profileName) {
  const US_NODE = {
    name: "us-exit",
    type: "ss",
    server: "<美国出口IP>",
    port: 34567,
    cipher: "chacha20-ietf-poly1305",
    password: "<美国SS密码>",
    "dialer-proxy": "<日本节点的精确名字>"   // 链式的关键
  };

  // 可选：韩国 SS 中继（服务端 gost -L=ss://... -F=ss://...@美国:34567，服务器间也加密）
  const KR_NODE = {
    name: "kr-relay",
    type: "ss",
    server: "<韩国中转IP>",
    port: 28443,
    cipher: "chacha20-ietf-poly1305",
    password: "<KR SS密码>",
    udp: true
  };

  const US_GROUP = { name: "US-CHAIN", type: "select", proxies: ["us-exit"] };
  const KR_GROUP = { name: "KR-US-CHAIN", type: "select", proxies: ["kr-relay"] };

  const list = Array.isArray(config.proxies) ? config.proxies : [];
  config.proxies = [KR_NODE, US_NODE].concat(list.filter(p => p && p.name !== US_NODE.name && p.name !== KR_NODE.name));

  const groups = Array.isArray(config["proxy-groups"]) ? config["proxy-groups"] : [];
  config["proxy-groups"] = [KR_GROUP, US_GROUP].concat(groups.filter(g => g && g.name !== KR_GROUP.name && g.name !== US_GROUP.name));

  // ⚠️ TUN 必须排除"代理服务器自己的 IP"，否则会自环
  config.tun = config.tun || {};
  var rex = Array.isArray(config.tun["route-exclude-address"]) ? config.tun["route-exclude-address"] : [];
  ["<韩国中转IP>/32", "<美国出口IP>/32"].forEach(function (c) { if (rex.indexOf(c) < 0) rex.push(c); });
  config.tun["route-exclude-address"] = rex;

  // DNS：解析遵守路由（=走代理），上游只留国外 DoH；
  // 解析"节点域名"的 proxy-server-nameserver 必须能直连，所以用 IP 型 DoT
  config.dns = config.dns || {};
  config.dns.enable = true;
  config.dns["respect-rules"] = true;
  config.dns["default-nameserver"] = ["223.5.5.5", "119.29.29.29"];
  config.dns.nameserver = ["https://1.1.1.1/dns-query", "https://8.8.8.8/dns-query"];
  config.dns["proxy-server-nameserver"] = ["tls://223.5.5.5", "tls://223.6.6.6"];
  config.dns.fallback = [];
  config.dns["nameserver-policy"] = {};

  // 需要直连的国内应用（示例：Unity 团结编辑器，走代理会 Failed to fetch）
  var LOCAL_RULES = [
    "PROCESS-NAME,<你的国内应用>.exe,DIRECT",
    "DOMAIN-SUFFIX,<你的国内域名>.cn,DIRECT"
  ];
  var rs = Array.isArray(config.rules) ? config.rules : [];
  config.rules = LOCAL_RULES.concat(rs.filter(r => LOCAL_RULES.indexOf(r) < 0));

  // UDP 也按进程识别（TUN 下游戏/UDP 才不会被误代理）
  config["find-process-mode"] = "always";
  return config;
}
```

要点：

- **`dialer-proxy` 的值 = 日本节点的精确名字**（带国旗/emoji/全角符号的，必须逐字复制）；
- **不要点 Clash Verge 界面上的「链式代理」按钮**——已知 bug，会静默删掉 `dialer-proxy`；
- TUN 的 `route-exclude-address` 必须包含代理服务器 IP，否则自己拨自己；
- 改的是 profile 脚本，不是 `clash-verge.yaml`（后者是生成物，会被覆盖）。

### 3. 应用与验收

1. 保存 profile 脚本 → 在订阅页点一下当前配置（或重启 Clash）让它重新生成；
2. 代理页选 `US-CHAIN`（日本→美国）或 `KR-US-CHAIN`（韩国→美国），模式保持 **全局**；
3. 验收看**服务器侧**，不要只看出口 IP：
   - 美国服务器 `ss -tn` 的来源应是日本/韩国中转 IP，不是家宽；
   - 桌面 Clash 的 DNS 检测（IPPure / ipleak）应全是出口国解析器。

### 4. 桌面侧已知坑

| 现象 | 原因 | 处理 |
|---|---|---|
| `dialer-proxy` 消失、链式变直连 | 点了界面「链式代理」按钮 / 编辑节点保存 | 回到 profile 脚本重写，别用 GUI 链式按钮 |
| 出口 IP 对了但服务器看到家宽 | 实际是直连 | 看服务器 `ss -tn` 来源，不看出口 IP |
| Clash 的 `kr-relay` 延迟时好时坏 | 明文/端口被跨境干扰（见 references/11） | 以 SSH 方案为主，KR SS 只作可选 |
| 中转→美国那段还是明文 SOCKS5 | 服务端 `-F` 没换 | 改成 `-F=ss://method:password@美国:34567`（见 references/11） |
| 某个本地端口挂了，浏览器静默直连 | 多代理端口并存 | `curl -x http://127.0.0.1:<端口> https://api.ipify.org` 验 |
| `ssh -o ClearAllForwardings=yes -D ...` 没监听 | 该选项会把命令行的 `-D` 一起清掉 | 去掉它；忽略配置用 `-F /dev/null` |
| 1080 已有监听，curl 却返回美国 IP | 端口上是 Clash/mihomo 等旧代理，不是新隧道 | 先 `Get-NetTCPConnection -LocalPort 1080` 认进程，再换空闲端口验证 |

## 二、手机 Clash Meta for Android（CMFA）

### 1. 两种配置

**A. 日本→美国链式（稳定，默认保留）**

```yaml
mixed-port: 7890
mode: rule
log-level: warning
hosts:
  '<日本入口域名>': <入口IP>     # 防止还没连上代理就解析域名 → DNS 死循环
proxies:
  - name: 'jp'
    type: ss
    server: '<日本入口域名>'
    port: <入口端口>
    cipher: <加密>
    password: '<机场密码>'
    udp: true
  - name: 'us-residential'
    type: ss
    server: '<美国出口IP>'
    port: 34567
    cipher: chacha20-ietf-poly1305
    password: '<美国SS密码>'
    udp: true
    dialer-proxy: 'jp'
proxy-groups:
  - name: 'US-CHAIN'
    type: select
    proxies: ['us-residential']
rules:
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - MATCH,US-CHAIN
```

**B. 韩国 SS 中继（可选，出口仍是美国；服务端见 references/11）**

```yaml
mixed-port: 7890
mode: rule
log-level: warning
ipv6: false
proxies:
  - name: 'kr-us'
    type: ss
    server: '<韩国中转IP>'
    port: 28443
    cipher: chacha20-ietf-poly1305
    password: '<KR SS密码>'
    udp: true
proxy-groups:
  - name: 'US-CHAIN'
    type: select
    proxies: ['kr-us']
rules:
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - MATCH,US-CHAIN
```

### 2. 导入（adb 方式，不需要 root）

```bash
# 1) 先停 VPN（否则 App 拉配置的请求会被 MATCH 送进隧道，静默失败）
# 2) 本机起临时 HTTP 服务，adb reverse 把手机端口映射到本机
adb reverse tcp:18082 tcp:18082
# 3) 触发导入
adb shell "am start -a android.intent.action.VIEW -d 'clash://install-config?url=http://127.0.0.1:18082/phone_kr_ss.yaml'"
# 4) 属性页点「保存」（下载完成后才算落盘；必要时再点一次）
# 5) 回配置列表，点最新那张卡激活（按「N 分钟前/近期」认，不按名字）
# 6) 回首页「点此启动」，开始验收
```

### 3. 手机验收（四项）

1. `curl -s https://api.ipify.org` → 美国出口 IP；
2. `https://ippure.com/DNS-Leak-Detect.html` → 全部美国解析器；
3. `https://ippure.com/Browser-WebRTC-Leak-Detect.html` → 全部「未检测到 WebRTC IP 泄露」；
4. 服务器侧 `ss -tn` / 日志 → 来源是中转 IP（不是手机本地/家宽）。

### 4. 手机侧已知坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 导入后列表没新增 | VPN 还开着 | **先停 VPN 再导入**；规则里要有内网 DIRECT |
| `dns resolve failed` | 入口是域名，解析请求被送进代理 | `hosts:` 钉 IP；另留备用订阅 |
| 导入的不是最新那张 | 同名卡都显示「已激活」 | 按「N 分钟前/近期」点最新；验活看代理页节点名/出口 IP |
| 删配置后突然断网 | 删到了正在运行的那份 | 从下往上删，先确认哪张在跑 |
| WebRTC 出现公网/本地 IP | 节点缺 `udp: true` 或线路不支持 UDP | 补 `udp: true`；仍不行就禁用 WebRTC |
| 出门蜂窝连不上 KR 节点 | 跨境端口被干扰（见 references/11） | 切回日本→美国那张配置做 fallback |
| 重启手机后「不开梯子也能上网」 | 部分 ROM 不执行断网锁定 | 别依赖，封 App 后台 + 行为纪律 |

## 三、桌面 vs 手机 vs AdsPower 的分工

| 场景 | 用它 | 说明 |
|---|---|---|
| 桌面日常浏览 / Claude 网页 | 桌面 Clash（日本→美国） | 最稳，DNS 全美国 |
| 桌面浏览器不开 Clash（临时环境） | `ssh -N -f relay-webjump` + 浏览器 SOCKS5 `127.0.0.1:1080` | 中转无 SOCKS 监听，密钥认证，DNS 走美国（见 references/11 五之二） |
| 手机日常 / Claude App | 手机 CMFA（日本→美国，或 KR SS） | 出门优先日本那张 |
| AdsPower 指纹环境 | SSH → 韩国 → 美国（见 references/11） | 不用 Clash，出口美国，美国服务器只见中转 IP |
| KR SS 节点 | 可选/测速 | 端口时通时断，不作为唯一链路 |
