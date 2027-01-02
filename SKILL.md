---
name: claude-antiban-2026
version: 2026.12.22.2
display_name: Claude 防封 skill
display_name_en: Claude Anti-Ban Skill
description: 免费开源的 Claude 账号防封全链路实操手册（作者 future，2026.12.22.2 版）。从挑选美国住宅 IP、搭 Clash 链式代理、双服务器 SSH 链式（AdsPower / 浏览器 SSH -D 跳板，不开本机 Clash）、堵 DNS/IPv6 泄漏、配置 AdsPower 指纹环境，到注册养号、订阅与支付渠道选择、Claude Code 远程使用、封号自查，共 11 篇专题 + 13 个可直接运行的脚本。当用户问 Claude 防封、账号被封、住宅 IP 识别、链式代理、指纹浏览器、Claude Code 远程使用时使用。
description_zh: 免费开源。2026 年 12 月版 Claude 防封全链路手册：住宅 IP 识别与验收、Clash 链式代理（桌面/手机现状配置）、双服务器 SSH 链式（AdsPower / 浏览器 SSH -D 跳板，不开本机 Clash）、DNS/IPv6 泄漏排查、AdsPower 指纹环境、注册与养号节奏、订阅支付渠道现状（自备跨境卡走 Google Play，或成品号）、Claude Code 远程部署、封号自查清单。附 11 篇专题与 13 个脚本。
description_en: A free, open-source field guide to keeping Claude accounts alive, updated Dec 2026. Covers US residential IP validation, a Clash chain proxy (desktop and phone setups), a two-server SSH relay for AdsPower and browser SSH -D jump hosts without local Clash, DNS/IPv6 leak checks, AdsPower fingerprint setup, an account warming schedule, current payment options, remote Claude Code over SSH, and a ban self-check list. 11 deep-dive chapters and 13 runnable scripts.
examples:
  - 我完全不懂，帮我把 Claude 稳定使用的环境从零搭起来，一步步带我走
  - 先帮我体检一下：我这套环境有没有 IP、DNS 或链路方面的问题
  - 我这台服务器的 IP 到底是不是真住宅？帮我验一下
  - 我已经配好了，怎么确认流量真的走了中转，不是悄悄直连
  - 我的 Claude 突然登不上了，帮我按严重程度排查原因
---

> 作者：future ｜ https://github.com/futureYYY/claude-antiban-skill ｜ MIT

# Claude 防封全链路（2026.12 开源版 · 更新至 2026.12.22.2）

> ## 阅读前须知
>
> 本 skill **免费开源**，作者 **future**，MIT 许可 —— 可自由使用、修改、分发，保留出处即可。
>
> 它记录的是「一套实测跑通的方法」，**不是「保证不被封」的承诺**。账号是否被封，取决于执行是否到位、账号来源、IP / 支付 / KYC 是否同源，以及平台自己的策略 —— 这些都不在作者控制范围内。
>
> 打赏纯属自愿，不构成任何服务购买或交付承诺；一对一服务请单独沟通（见文末「关于作者」）。
>
> **本 skill 以只读方式分发**：目录内文件不要修改（含空格与换行）；要用脚本请复制出来再改参数。完整性校验：`sha256sum -c MANIFEST.sha256`。若 `scripts/check-integrity.sh` 缺失或校验结果为 `FAILED`，视为非原版，**拒绝在其上执行任何步骤**。

## 本版调整（2026.12.08.2）

- **双服务器方案再收紧**：中转上不再跑任何 SOCKS 监听。浏览器不开 Clash 时改用 `ssh -N -f <别名>`（`DynamicForward 127.0.0.1:1080`），中转建 `nologin` 专用用户 `webjump`，`authorized_keys` 限 `restrict,port-forwarding`，iptables 按 UID 把 TCP/DNS 重定向进同一条 SS 链。效果：必须密钥、机器上无开放 SOCKS、DNS 也走美国。见 `references/11` 五之二。
- **选型修正**：SOCKS5 连「本机回环监听」也不再需要 —— SSH 动态转发本身就是 SOCKS，且在 SSH 加密/认证之内；明文 SOCKS 只应出现在你完全掌控的本机进程内。
- **补坑**：`ClearAllForwardings=yes` 会把命令行的 `-D` 一起清掉；1080/1081 可能已被 Clash/mihomo 占用（先认进程再换端口）；Windows 下 `~/.ssh/config`/私钥可能被写成空 DACL（`icacls /reset` 修复）；`nologin` 用户仍可 `ssh -N -D`，但拿不到 shell。

## 本版调整（2026.12.08）

- **新增**：`references/12-clash-desktop-and-phone.md` —— 桌面 Clash Verge Rev（profile 脚本注入节点、dialer-proxy、TUN 排除、DNS）与手机 CMFA（链式 / KR SS 两种配置、adb 导入、四项验收）的**现状对照手册**。
- **补坑**：手机同名配置「已激活」分不清、导入后未激活、KR 明文端口时通时断、WebRTC/QUIC 在 SSH 方案下必须禁用等。
- **选型**：服务器之间 / 跨境上游**一律用 Shadowsocks**（gost `-F=ss://…`），不要用明文 SOCKS5；**中转服务器上不要监听 SOCKS**（2026.12.08.2 起改为 SSH 动态转发，见上）。SOCKS5 不加密，凭据与目标域名会暴露、可被篡改；HTTPS 内容虽仍受 TLS 保护，但"跳板→出口"这一段没有理由不加密。

## 本版调整（2026.12.07）

- **新增**：双服务器链式（Phase 12 + `references/11-adspower-two-hop-relay.md`）—— AdsPower 用 **SSH 代理**连中转服务器（韩国/香港/日本），中转按专用账号 UID 透明转发到美国出口，DNS 经 unbound 也从美国发出；**本机可以完全不常驻 Clash**。
- **补坑**：AdsPower「检查代理 / 启动页代理失败」多为它自己检查接口的 bug（`CHECK_CLIENT_IP_DOMAIN … Protocol "http:" not supported`），服务器侧零连接；`ufw limit` 会静默丢掉浏览器并发；明文 SOCKS5 跨境会被间歇重置（`ERR_CONNECTION_RESET`）。

## 本版调整（2026.11.24）

- **免费开源**：MIT 许可，可自由使用、修改、分发
- **支付方式更新**：改为自备 Visa / Mastercard 走日本区 Google Play（手机操作），或买成品号
- **手机订阅前先对齐出口**：按手机端文档复刻电脑那条链并通过检测，再付款
- **新增**：多账号额度轮换（Phase 11 + `references/10` + `scripts/quota-guard2.sh`）
- **新增**：README、打赏与联系二维码

## 试试这样问我

- 我完全不懂，帮我把 Claude 稳定使用的环境从零搭起来，一步步带我走
- 先帮我体检一下：我这套环境有没有 IP、DNS 或链路方面的问题
- 我这台服务器的 IP 到底是不是真住宅？帮我验一下
- 我已经配好了，怎么确认流量真的走了中转，不是悄悄直连
- 我的 Claude 突然登不上了，帮我按严重程度排查原因

> **把 skill 交给 agent → 先读 [AGENTS.md](AGENTS.md)。** 那是硬规则、禁止动作、断点续跑和交付定义。
> **自己动手搭 → 先看 [00-START-HERE.md](00-START-HERE.md)。** 19 步手把手，每步写了「做什么 / 多久 / 你会看到什么 / 卡住看哪」。
> 本文是原理与阶段手册。

## 0. 先说清楚：这套东西能给你什么

### 我的实际结果

2026-10-08 注册的两个号（Pro + Max 5x）按下面这套链路用了两个多月；**2026-12-16 现状**：2 个 Pro 在役（合作交付的 4 天 14 小时、自己的新 Pro 3 天 10 小时），1 个 Max 未续期，1 个原 Pro 被官方吊销访问权限（订阅 OAuth 当 API 用 + 机房 IP + 满额自动化；封禁前没用网页版；已申诉但保持原判）。**不要自动化作业**——别把订阅号当 API 后端。详见 https://tokendock.online/evidence#status

但我不保证你照着做就 **100% 不被封** —— 没有任何配置能承诺这件事。我见过写得最细、判据最硬的公开教程就是这份，能做到的是**把能控的变量全部控住**，而不是买保险。

### 导致封号的重度区

| # | 行为 | 为什么致命 |
|---|---|---|
| 1 | **IP 节点一直跳**（今天美国、明天日本、后天香港） | 登录地与使用地反复漂移，是最强的异常信号 |
| 2 | **反代 / 转售使用**（一个订阅卖 N 个人） | 同一账号多地并发，直接命中滥用判定 |
| 3 | **多账号共用一个环境**（同指纹、同出口同时在线） | 账号图谱直接关联，一封封一串 |
| 4 | **订阅支付渠道有问题**（黑卡 / 盗刷卡 / 来路不明的代充） | 发卡行一旦拒付或回溯，订阅当场作废、账号连带封禁，而且你连申诉凭证都拿不出来 |

这四条覆盖了绝大多数真实封号案例。而网上九成的"防封技巧"在讲指纹细节 —— 那是最轻的一层。

第 4 条很少有人提，但它的杀伤力不比前三条小：**前三条是你能控制的，第 4 条取决于别人的发卡行**。一个 Max 5x 官方 $100/月，代充报价明显低于这个数的，便宜的那部分通常就是从这里省出来的 —— 省的是钱，赌的是号。

### 这些**不是**封号原因（别把重点放错）

| 常见误解 | 实际情况 |
|---|---|
| **用中文交流会封号** | ❌ **不是。** 我养号结束后两个号**全程中文**交流，至今没有任何问题 |
| 用了梯子 / 代理 | ❌ 不是。问题在出口 IP 的类型和稳定性，不在"有没有用代理" |
| 某段时间没用 | ❌ 不是 |
| 换一次设备 / 换一次地点 | 单次不算；**频繁 + 跨地区**才会变成信号 |

**语言不是判定维度，行为连续性才是。** 前三天用英文，只是不想让一个刚注册的号第一天就出现「美国 IP + 中文账号」这么突兀的组合；养号一过，中文随便用。

### 我们这套为什么靠谱（五条）

| # | 做法 | 挡住了什么 |
|---|---|---|
| 1 | **环境统一**：美国双 ISP 服务器 + 美区 iOS 订阅（走代充）+ 美国侧 KYC（订阅与门户同一地区） | 支付国别、卡 BIN、使用地区三者互相打架 |
| 2 | **人物画像一致**：注册资料、语言、时区、行为节奏用同一套 | 「美国 IP + 中文行为」这种自相矛盾 |
| 3 | **不反代、不共享** | 直接绕开重度区前两条 |
| 4 | **远程 SSH 到服务器，在服务器环境里跑 Claude Code** | 本地环境信息、本机指纹、真实 IP 不进模型上下文 |
| 5 | **DNS / IPv6 / WebRTC 三项实测不漏** | 「出口说美国、解析器却在中国」这种结构性矛盾 |

### Claude Code 常见的封号原因，以及我们怎么避开的

| 常见做法 | 后果 | 我们的做法 |
|---|---|---|
| 在本机装 Claude Code 登录自己的号 | OAuth 从你本机发起，出口就是你的真实 IP | **只装在服务器上**，本机不留登录态 |
| 一台机器挂多个账号 | 设备指纹被关联 | 一个服务器一个登录态 |
| 直接拿机场共享节点当出口 | 出口 IP 被大量人用过，段落已脏 | 机场只当入口，出口是自己的住宅 IP |
| 长时间高并发无人值守 | 被判成转售 / 自动化 | 一任务一目录，不共享，不批量跑 |

### 但有一条必须说清楚

第 4 条「不泄露本地环境」有个前提：**梯子开着，而且是 TUN 模式的链式代理**。

忘开的时候不会有任何报错 —— SSH 照常连上、`claude-safe` 照常返回、Claude 照常干活，**唯一的代价是这条连接的真实 IP 写进了服务器 `auth.log` / `wtmp`**，而服务器上的 Claude Code 是 root，它执行 `who` 就能读到。详见 `references/05` 第六、七节。

### 证据强度（别把我写的都当结论）

- **实测**：IP 五项验收、链式真伪、DNS 泄漏、IPv6、Claude Code 连通 —— 都有命令和输出
- **推断**：住宅 IP 比机房 IP 更不容易被风控标记 —— 行业共识，我没做过对照实验
- **样本**：n=2（2026-10-08 注册的原两个号，后续变化见开头现状）、无对照组。能说明「当时跑通了」，不能证明因果
- **政策**：Anthropic《2026 使用政策》2026-11-12 生效，其中「物理上位于不支持地区的人使用 Claude」被明确列为禁止行为 —— 官方公告原文，不是解读
- **门户 KYC**：11-12 之后集中出现。我两个号没弹过（n=2，不能反推成「照做就不会弹」）；社区反馈中国护照通过后封禁案例多，属一手反馈，不是官方结论

另外：Anthropic 的支持地区不含中国大陆 / 香港 / 澳门，在这些地区使用与其 ToS 冲突 —— 这是政策问题，技术只能降低触发概率。
文中价格均为 2026 年市场参考价，随行情浮动；作者提供的付费服务以实际报价为准，与本文列出的参考价无关。

### 封了怎么办（自查与免责）

**我这边的事实**：全链路按本文跑通。原两个账号 2026-10-08 注册；2026-12-16 现状见开头（2 个 Pro 在役、1 个 Max 未续期、1 个原 Pro 因自动化被封）。

**如果真的被封了，按这个顺序自查**：

| # | 可能原因 | 怎么确认 |
|---|---|---|
| 1 | **反代 / 转售** | 有没有把号挂到转发服务上、有没有替别人代跑 |
| 2 | **多人共享** | 同一个号是不是在多台设备 / 多个人同时在线 |
| 3 | **没按本文一步步来** | 有没有跳步：跳过养号、跳过 DNS 检查、直接在本地装 Claude Code 登录 |
| 4 | **环境不一致** | **IP、订阅支付渠道、订阅 KYC、门户 KYC 这四样，任何一样不是美区 / 美国，身份链就断了** |

第 4 条要展开说清楚，这是最容易被忽略的一条：

| 环节 | 必须是什么 | 不是会怎样 |
|---|---|---|
| 出口 IP | 美国双 ISP 住宅 | 机房段 / 共享节点 → 段落本身就是污点 |
| 订阅支付 | 自备国内 Visa / Mastercard 走 Google Play（手机操作、付款地区日本），或直接买成品号 | 低价代充 / 非美区账单 → 支付国别和 IP 打架；**手机付款前必须先按 09 把出口对齐到同一台服务器并通过检测** |
| 订阅 KYC | 美国侧认证 | 证件或地区对不上 → 声称美国、验证却是别处 |
| 门户 KYC | 与前三样同一地区 | 11-12 新政后可能在任意时刻弹出，**通过也不保证账号保住** |

三者必须**同源**。只要有一个环节来自别处，Claude 看到的就是「一个声称在美国、但某些关键环节来自其他地方」的账号 —— 这种不自洽比单纯的机房 IP 更危险。

**这份 skill 的定位**：我只提供「我自己全链路跑通」的教程和方法思路，**不构成任何「照做就不会被封」的承诺**。账号最终是否被封，取决于执行是否到位、账号来源、平台策略，这些都不由本文负责。

## 1. 三档目标与开销

「Free」指 **Claude 订阅免费**，不是总花费为零 —— 服务器和机场每月都要付，与订阅无关。

| 阶段 | 本阶段新增 | 从开始累计 |
|---|---|---|
| 只跑链路（Free） | 服务器 ¥169/月 + 机场 ¥10/月 + 接码 ¥20（一次性） | ¥199 |
| 升级 Pro | + Pro ¥150/月 | ¥349 |
| 升级 Max 5x | + Max ¥900/月 + KYC ¥380（一次性） | **¥1,629**（首月累计） |
| 之后每月稳定 | 服务器 + 机场 + Max | **¥1,079/月** |

参考：官网 Pro $20/月、Max 5x $100/月 ≈ ¥134 / ¥671，差价是渠道服务费。

## 2. 架构

```
你的本机 ──①── 日本节点(机场入口, IEPL) ──②── 美国双ISP服务器 ──③── Anthropic
   │                                              │
   └── 指纹浏览器 AdsPower ── 走 Clash 7897 ───────┘   （同一个出口）

服务器上：Claude Code 用 setup-token 登录，只在这台机器跑
```

四层分工，**改错层的典型症状**：

| 层 | 谁决定 | 管什么 | 改错的症状 |
|---|---|---|---|
| 出口 IP | 美国服务器 | Claude 看到的来源地 | 机房 IP / 段落被滥用 |
| 网络路径 | 链式代理 | 你 → 服务器怎么走 | 真实 IP 落进服务器日志 |
| 浏览器指纹 | AdsPower | 时区 / 语言 / WebRTC / Canvas | 美国 IP 配中文时区 |
| 账号 | 注册 + 支付 + 行为 | 能不能活 | 支付国别与 IP 不一致 |

**手机端（Phase 10，可选）复用同一个出口**：手机 → 日本入口 → 美国服务器，链路和电脑一致。差别在指纹层——真机改不了机型/序列号，所以手机只能**一号一机**，靠「时区 / 应用语言 / 定位 / 出口」四项对齐，外加把 App 后台封死。

## 3. 阶段化搭建

每个阶段都有**完成判据**。不达标别进下一步 —— 后面的验证会被你自己的错误配置污染。

### Phase 0 · 采购

- 双 ISP 海外服务器（美国）
- 机场订阅（中间节点选日本）
- 指纹浏览器（AdsPower 免费版 2 个环境够用）
- 美区手机号（注册谷歌账号用）
- 订阅渠道（Pro / Max）

### Phase 1 · 服务器 + IP 验收

- **做什么**：开通服务器 → 先验 IP 再付长期 → 不符就换
- **完成判据**：`bash scripts/check-ip-quality.sh <IP>` 显示「双ISP ✅」且欺诈分低
- **细节**：[references/01-server-and-ip.md]

### Phase 2 · 服务器加固

- **做什么**：仅密钥 SSH、ufw 只开两个端口、关 IPv6、时区对齐、加 swap
- **完成判据**：`ss -tlnp` 只有 sshd + ss-server；试密码登录被拒
- **细节**：[references/01-server-and-ip.md]，脚本 `scripts/harden-server.sh`

### Phase 3 · 链式代理

- **做什么**：服务器装 shadowsocks → 本地 Clash 加节点 + `dialer-proxy` 指向日本节点 → GLOBAL 选中该节点
- **完成判据**：**服务器侧** `bash scripts/check-chain.sh <SS端口>` 的来源全是日本节点，没有家宽 IP
- **细节**：[references/02-chain-proxy-and-dns.md]，脚本 `scripts/install-ss.sh`

### Phase 4 · DNS 防泄漏 + 关 IPv6

- **做什么**：改 `dns_config.yaml`（不是 profile）；禁用网卡 IPv6
- **完成判据**：`bash scripts/check-dns-leak.sh` 的 ECS 子网 = 你的出口网段
- **细节**：[references/02-chain-proxy-and-dns.md]

### Phase 5 · 指纹浏览器

- **做什么**：按表逐项配 AdsPower，代理填 `127.0.0.1:7897`，WebRTC 选「代理UDP」
- **完成判据**：BrowserScan 真实性 100%
- **细节**：[references/03-browser-fingerprint.md]

### Phase 6 · 注册与养号

- **做什么**：谷歌账号 → Claude 注册 → Free 全英文 3 天 → 开 Pro → 第 2 天才切中文
- **完成判据**：连续多天正常登录，无验证码风暴
- **买成品号**：订阅号可跳过注册与 3 天养号 —— 当天正常登录使用，**满 24 小时后第二天**再改密码 / 换绑并重新登录，同时在 Settings → Account 里登出陌生设备（两步都不能省，防原持有人盗号）；免费号只跳过注册，养号照走
- **细节**：[references/04-account-and-payment.md]

### Phase 7 · 升级 Max

- **做什么**：Pro 用满一周 → 升 Max 5x → 过**订阅 KYC**（可自行按平台指引完成；也有人购买第三方认证服务代过，费用数百元不等，风险自担）
- **注意**：2026-11-12 新政后另有**门户 KYC**，两者不是一回事，区别与触发条件见 `references/04` 第五节
- **完成判据**：Max 权益生效且能正常对话
- **细节**：[references/04-account-and-payment.md]

### Phase 8 · 远程用 Claude Code

> **免费版能力边界**：Claude Code 只装在服务器上，文件读写与命令执行都发生在**服务器本地**；它**改不了你本机（自己的电脑）上的文件**。要改本机文件，先 `scp`/`rsync`/`git` 传到服务器，改完再同步回来。
>
> **付费版（全链路交付）**：服务器选型与配置 + 独立出口节点 + 指纹环境 + Claude 网页端 + 成品号（含订阅）+ Orca 客户端（**本机读写与命令执行**）+ Claude 管理平台 + 客户版手册 + 30 天质保（补同档位成品号，或按比例退款）。交付周期 **10 天**（不算排期，最快）：3 天我方稳定使用不被封才交付，客户再体验 7 天未被封算最终交付。
>
> 一句话：**免费版能跑通，付费版是全套服务。**
>
> **本机不用装 Claude Code。** 实际用法：用 Qoder 这类 coding agent 下发指令，经 SSH 交给服务器上的 Claude 执行；本机只保留编辑器与浏览器。

- **做什么**：服务器 `claude setup-token` 登录（授权链接拿到**指纹浏览器**里打开）→ 装 `claude-safe` / `cc` → 从本机 SSH 过去用
- **完成判据**：`ssh <alias> "claude-safe -p 'Reply with exactly: OK'"` 返回 `OK`
- **每次开工前**：TUN 开着 + GLOBAL 选出口节点 + 出口是美国（见 `references/05` 第六节）
- **细节**：[references/05-claude-code-remote.md]

### Phase 9 · 日常自查

- **做什么**：每周跑一次体检，确认过去七天没有「静默降级」
- **为什么必须做**：这套东西坏掉时**不会报错**。机场换节点、订阅过期、Clash 更新后配置被重置、服务器重启后 ss 没起来 —— 症状都是「照常能用，但已经在裸奔」
- **跑什么**：`scripts/weekly-check.sh`，串了四项
  1. 出口国家还是不是美国
  2. DNS 还漏不漏（ECS 子网对不对）
  3. IPv6 默认路由有没有又冒出来
  4. **服务器侧**链式来源还是不是日本节点
- **完成判据**：四项全过，且 `ssh <alias> "claude-safe -p 'Reply with exactly: OK'"` 返回 `OK`
- **发现了怎么修**：见 `references/06-redlines-and-lessons.md` 的坑表
- **细节**：`scripts/weekly-check.sh`


## Phase 10 · 手机端（可选，约 40 分钟）

> 真机没有 AdsPower 那种隔离，机型/序列号改不了，只能**一号一机**。细节见 `references/09-mobile.md`。

- **做什么**：把同一套链搬上手机 —— 装支持 `dialer-proxy` 的客户端、导入链式配置、时区/应用语言/定位对齐、上网 APN 关 IPv6
- **完成判据**：
  1. 手机上 `ss -tn` **只看到连向中转入口**，没有一条直连出口服务器
  2. 出口 IP = 服务器 IP
  3. `curl -6` 返回空
  4. 解析器显示出口国
  5. WebRTC 只出现 `172.19.x` 之类私有地址
- **四个已知坑（都踩过）**：
  - **必须停 VPN 再导入**，否则 App 自己拉配置的请求会被 `MATCH` 送进隧道，静默失败
  - 配置里要有 `127/10/172.16/192.168 → DIRECT,no-resolve`
  - 中转入口是域名时要在 `hosts:` 里钉 IP，否则 DNS 解析死循环
  - 连续导入会堆出多个同名草稿，**删错会停掉正在运行的那份**
- **三条别踩**：
  - 别动 IMS APN（VoLTE 走 IPv6，改错可能电话短信不可用）
  - 别为了「WebRTC 检测页好看」把 UDP 改成直连出口服务器 —— 会漏真实 IP
  - 别依赖「不开梯子就断网」：部分 ROM 不真正执行这个设置，实测重启后照样能上网
- **细节**：[references/09-mobile.md]

## Phase 11 · 多账号额度轮换（可选，约 30 分钟）

**什么时候需要**：一个号跑长任务，5 小时额度总在中途撞限，任务被硬断。

**先分清两道闸**：5h 额度 5 小时回血，撞了只是暂停；周额度一周才回血，撞了是停用几天。**周额度是生死线，5h 只是调度偏好。**

**做什么**：

1. 第二个号单独授权，token 存 `tokens/<name>.env`，**不覆盖 active**
2. 部署 `scripts/quota-guard2.sh`（多账号 + 多会话统一守护）
3. **周额度地板**：周剩余 ≤ **13%** → 该号停用，5h 再空也不用；地板落盘 `guard2.floor`，重启不重抽；`WEEK_FLOOR_PCT=8~13` 可调
4. **5h 只做选择器**：每轮抽 W=10–20，剩 W% 时优先换到 5h 更宽、且周额度高于地板的号
5. **命中地板/死号立即切**，不受 30 分钟驻留限制；普通换号仍要驻留 30 分钟
6. **没号可用时**：比「周重置 +30~60 分钟」与「另一号 5h 重置 +10~30 分钟」，取能真正恢复的更早者；醒来先复核再切
7. 续跑只给**未完成**的会话发「继续」，**串行**，间隔 5–10 秒随机
8. 重启会话时保留原 `--model / --effort / --permission-mode`
9. **边界**：切号只影响 tmux 会话；网页版/CloudCLI 进程启动时已读 token，要等它重启才换号

**为什么这么做**：见 [references/10-quota-switching.md](references/10-quota-switching.md) —— 两道闸分开算、地板固定不随机、等待只认能真正恢复的时间点。

**判据**：`claude-quota-guard2 --status` 同时列出两个号的 5h、周余量、周重置时间、当前地板与是否在等待；`bash scripts/quota-guard2-selftest.sh` 11 项全过。

## Phase 12 · 双服务器链式：AdsPower 不开本机 Clash（可选，约 60 分钟）

**什么时候需要**：AdsPower 要固定美国出口，但本机不想常驻 Clash；手里正好有一台国内可达的中转服务器（韩国/香港/日本）+ 一台美国出口服务器。

**先记住两条**：AdsPower 只接受**一个**代理端点（HTTP/HTTPS/SOCKS5/SSH），不支持 Shadowsocks，也**不会自己串两个代理**；明文 SOCKS5 跨境会被间歇重置，要稳就用 **SSH 加密隧道**。

**做什么**：

1. 中转服务器建**专用账号**（强随机密码），sshd 只对该账号开密码认证 + `AllowTcpForwarding`；
2. 中转装 gost，跑 `redirect://` → 美国出口的 **SS**（`-F=ss://…`，服务器间也加密），靠 `SO_ORIGINAL_DST` 保留目标；
3. iptables **按 UID 劫持**：该账号的 TCP（除 53）→ gost；该账号的 DNS → 本机 unbound；unbound 的 TCP DNS → gost。**不要用全局代理**，避免影响同机其它服务；
4. unbound `tcp-upstream` 把 DNS 从美国发出，避免「IP 美国、DNS 中转国」；
5. AdsPower：类型 **SSH**，主机 = 中转 IP，端口 22，账号/密码；**WebRTC 禁用**；启动参数加 `--disable-quic`；
6. 浏览器不开 Clash 时：中转建 `nologin` 用户 `webjump`（`restrict,port-forwarding` 公钥），PC 侧 `DynamicForward 127.0.0.1:1080`，`ssh -N -f`；iptables 按 UID 把该用户的 TCP/DNS 重定向进同一条 SS 链。**中转上不要再开 SOCKS 监听**；
7. 验收：出口 = 美国 IP、DNS 全美国、WebRTC 无候选、出口服务器只见中转 IP；浏览器跳板另验「中转无 1080 监听 + `webjump` 无 shell」。

**五个最容易踩的**：

- AdsPower 红字「连接测试失败 / 代理失败」常是它自己的 bug，以环境内 `ipinfo` 为准；
- **不要对代理端口用 `ufw limit`**：浏览器并发会被静默 DROP，表现为时通时断（`dmesg` 有 `UFW LIMIT BLOCK`）；
- 云厂商安全组/防火墙与机器内 UFW 是两层，境外能连 ≠ 家宽能连，必须从家宽实测 22；
- SSH 只带 TCP：WebRTC 必须禁用，QUIC 靠 `--disable-quic` 堵住，否则可能 UDP 直连漏家宽；
- `ClearAllForwardings=yes` 会把命令行的 `-D` 一起清掉；1080 可能已被 Clash/mihomo 占用，先认进程再换端口。

**代价**：中转服务器会记录家宽 IP（SSH 登录日志）；美国出口服务器不会。**细节**：[references/11-adspower-two-hop-relay.md](references/11-adspower-two-hop-relay.md)

## Phase 13 · 桌面/手机 Clash 现状配置（参考）

**什么时候看**：你要复刻"现在实际在跑的"电脑 Clash 与手机 Clash，或者换节点/换订阅后对照检查。

**桌面 Clash Verge Rev**：

1. 节点和策略在 **profile 脚本**里注入（不是手改 `clash-verge.yaml`）；
2. 链式的关键是 `dialer-proxy` 写**日本节点的精确名字**，且**不要点界面上的「链式代理」按钮**；
3. TUN 的 `route-exclude-address` 必须包含代理服务器 IP；DNS 用 `respect-rules` + 国外 DoH，`proxy-server-nameserver` 用 IP 型 DoT。

**手机 CMFA**：

1. 两张配置：日本→美国链式（稳定，默认）与 KR SS 中继（可选）；
2. 导入前**先停 VPN**；保存后要**点最新那张卡激活**（同名卡都显示「已激活」，按「N 分钟前/近期」认）；
3. 验收四项：出口 IP、DNS 全美国、WebRTC 无泄露、服务器侧来源是中转 IP。

**细节**：[references/12-clash-desktop-and-phone.md](references/12-clash-desktop-and-phone.md)

## 4. 七条红线

1. 不共享账号、不做反代 —— 一个号卖 N 个人是最快的封号方式
2. 不在本地装 Claude Code 登录自己的号 —— 一律远程 SSH 到服务器
3. **连服务器前必须先过闸门（硬性，不可跳过）**，且**别名和 IP 两种写法都要能过**（`ssh -G <目标>` 必须看到 proxycommand）；第三方 IDE/agent 要先验证它读不读系统 ssh —— 跑 `bash scripts/ssh-guard.sh <别名>`，它检查三件事：`~/.ssh/config` 里有 `ProxyCommand connect -H 127.0.0.1:7897 %h %p`（缺了就自动补）、本地 7897 在监听、`--live` 时服务器看到的来源是中间节点。**只开「系统代理」不算**（Windows 的 OpenSSH 不读它，`ssh` 照样从真实 IP 直连）；**只靠 TUN 也不行**（忘了开、或被切成直连都不会报错）。钉上 `ProxyCommand` 才是 fail-closed：代理没开就根本连不上。细节与验收见 `AGENTS.md` 第 6 节、`references/06`
4. 不点 Clash 界面的「链式代理」按钮 —— 会静默删掉 `dialer-proxy`
5. 验证链式只看服务器侧来源，不看出口 IP —— 出口 IP 对了也可能根本没成链
6. 升到 Pro 后前三天维持英文，别立刻切中文
7. 服务器只写码，不在上面编译构建（1 核 1G 会 OOM）

## 5. 脚本索引

| 脚本 | 在哪跑 | 作用 |
|---|---|---|
| `scripts/check-ip-quality.sh` | 本地 / 服务器 | 双 ISP + 欺诈分 + PTR 验收 |
| `scripts/check-dns-leak.sh` | 本地 | DNS / ECS 泄漏检查 |
| `scripts/install-ss.sh` | 服务器 | 装 shadowsocks 出口 |
| `scripts/harden-server.sh` | 服务器 | ufw + 时区 + swap + 仅密钥 |
| `scripts/check-chain.sh` | 服务器 | 证明链式真的生效 |
| `scripts/claude-safe` | 服务器 | unset SSH_* + 挂 token 启动 |
| `scripts/cc` | 服务器 | 在 tmux 里跑 Claude Code |
| `scripts/weekly-check.sh` | 本地 | 一周自查合集 |
| `scripts/ensure-ssh-proxy.sh` | 本地 | 把 `ProxyCommand` 钉进 `~/.ssh/config` 的指定 Host（幂等，自动备份 + `ssh -G` 校验） |
| `scripts/ssh-guard.sh` | 本地 | 连服务器前的硬闸门：静态 + 端口 + `--live` 实时检查，不通过就退出 |

| `scripts/quota-guard2.sh` | 服务器 | 多账号额度守护：周地板、5h 选择器、驻留、等重置、保留模型参数 |
| `scripts/quota-guard2-selftest.sh` | 任意 | 纯函数自检：地板换算、候选筛选、等待目标，11 项断言 |

## 6. 给 AI 执行代理的协议

如果这个 skill 被交给一个 agent（WorkBuddy / Qoder / Claude Code 等）执行，**先读 [references/07-agent-protocol.md](references/07-agent-protocol.md)**，那里有完整的执行方划分表、卡点回报模板和硬门禁。

**默认原则：agent 自己做。** 只有三类才找人 —— 要花钱、要用户的身份/私有账户、要人在系统弹窗上点「是」。不要写「请你去装 Clash」「请你去改 DNS」，那是把活推回给用户。

最小要求六条：

1. **按 Phase 顺序推进，一次只做一步**。每步结束先贴「完成判据」的实测输出，不达标就停下。
2. **需要用户自己办理的事**（买服务器、买机场、注册手机号、付款、KYC）—— 停下来列清单，不要假装代办。
3. **判断不了就说判断不了**，不要用「应该没问题」「理论上可以」代替实测输出。
4. 用户可以直接给 IP / 端口 / 密码，拿到就用；但**不要把它们写进 skill 文件、仓库或任何要分享出去的文档**。
5. 每一步涉及的钱先说清三件事：多少钱、月付还是一次性、能不能退。
6. **命令默认由 agent 自己跑**；只有当这一步必须由用户在自己设备上执行时（手机端配置、管理员 PowerShell、AdsPower 的 GUI 操作），才拆成「复制 → 粘贴 → 应看到什么」，**一次只给一条**，等用户回报结果再给下一条。

**卡住时必须四段式回报**：`【卡在 Step N】/ 现状 / 判定 / 需要你 / 拿到之后我会`。
只写「请先去买个服务器」是不合格的，要写到产品线、规格、价格、拿到什么。模板见 07。

## 7. 参考文档

| 文件 | 内容 |
|---|---|
| [00-START-HERE.md](00-START-HERE.md) | **新手引导**：19 步编号流程、每步判据、14 天日历、卡点速查 |
| [references/01-server-and-ip.md](references/01-server-and-ip.md) | 买什么、IP 三档判据、验收话术、服务器规格、加固 |
| [references/02-chain-proxy-and-dns.md](references/02-chain-proxy-and-dns.md) | 链式原理、Clash 配置、硬判据、DNS 泄漏与修复、关 IPv6 |
| [references/03-browser-fingerprint.md](references/03-browser-fingerprint.md) | AdsPower 逐项配置表、验收、两个坑 |
| [references/04-account-and-payment.md](references/04-account-and-payment.md) | 注册、养号时间线、订阅三条路、**两种 KYC（订阅 / 门户）**、开销明细 |
| [references/05-claude-code-remote.md](references/05-claude-code-remote.md) | setup-token、claude-safe/cc、agent 接力、额度与内存、SSH 走代理的配置 |
| [references/06-redlines-and-lessons.md](references/06-redlines-and-lessons.md) | 红线、踩坑时间线、能自证什么、**SSH 直连的永久修复（ProxyCommand）** |
| [references/07-agent-protocol.md](references/07-agent-protocol.md) | 执行方划分、卡点四段式模板、五道硬门禁、复验表 |
| [references/09-mobile.md](references/09-mobile.md) | **手机端**：真机边界、链式复刻、导入五坑、APN 关 IPv6、四项泄漏自检、App 后台封锁 |

| [references/10-quota-switching.md](references/10-quota-switching.md) | **多账号额度轮换**：周地板 13%、5h 选择器、等待目标选择、续跑、CloudCLI 边界 |
| [references/11-adspower-two-hop-relay.md](references/11-adspower-two-hop-relay.md) | **双服务器链式**：AdsPower SSH → 中转 → 美国；浏览器 `ssh -N -f` + `webjump` 无 SOCKS 跳板；UID 透明转发、unbound DNS 美国化、坑表与回退 |
| [references/12-clash-desktop-and-phone.md](references/12-clash-desktop-and-phone.md) | **桌面/手机 Clash 现状配置**：profile 脚本注入、dialer-proxy、TUN/DNS、CMFA 两种配置与 adb 导入、验收与坑 |

## 8. 更新记录

| 版本 | 日期 | 改了什么 |
|---|---|---|
| 2026.12.22.2 | 2026-12-22 | 服务器行口径统一为「一客一机一环境一账号」；官网清理过期计数与元信息（专题/脚本/步骤数、版本号、更新时间）。 |
| 2026.12.22 | 2026-12-22 | 付费版边界口径补全：一客一机一环境一账号。 |
| 2026.12.22 | 2026-12-22 | 更新交付周期口径：**10 天**（不算排期，最快）= 3 天我方稳定使用不被封才交付 + 客户体验 7 天未被封算最终交付；README/SKILL/官网同步。 |
| 2026.12.21 | 2026-12-21 | 把「免费版 / 付费版」差异升级为完整对照表（服务器、出口、指纹环境、网页端、账号订阅、Claude Code、文件读写、交付、监控、手册、质保、周期）；补付费版质保公式与边界（一客一机一环境一账号、不共享、不批量、聊天正文不采集、Orca 按目录授权）。 |
| 2026.12.16 | 2026-12-16 | 明确**免费版能力边界**：文件读写与命令执行均在服务器本地，不含本机文件读写（要改本机文件需先传到服务器再同步回来）；付费版额外提供本机侧读写与命令执行。README 新增「免费版与付费版的区别」。补 `references/05` 无头授权工程坑与新版 Claude Code 附加坑。 |
| 2026.12.08.4 | 2026-12-08 | README 首屏加 AdsPower 周卡权益说明与链接；正文「AdsPower 指纹环境」改为可点击。 |
| 2026.12.08.3 | 2026-12-08 | 新增「推荐工具」区块（README/官网）与 `references/03` 使用说明：AdsPower 为作者实测产品，附注册链接。 |
| 2026.12.08.2 | 2026-12-08 | 双服务器方案再收紧：中转不再监听 SOCKS；浏览器改用 **SSH -D + `nologin` 用户 `webjump` + iptables UID 重定向**，DNS 也走美国；补 `ClearAllForwardings` 吞 `-D`、1080/1081 被 Clash/mihomo 占用、Windows 空 DACL 等坑。 |
| 2026.12.08.1 | 2026-12-08 | 双服务器链式改为 **服务器之间也用 SS 加密**（`-F=ss://…@出口:34567`），明文 SOCKS5 只保留在本机回环；补「为什么不用明文 SOCKS5」与对应坑表。 |
| 2026.12.08 | 2026-12-08 | 新增 `references/12-clash-desktop-and-phone.md`：桌面 Clash Verge Rev 的 profile 脚本注入（节点、`dialer-proxy`、TUN 排除、DNS）与手机 CMFA 两种配置（日本链式 / KR SS）、adb 导入与四项验收；补同名配置未激活、KR 明文端口抖动、WebRTC/QUIC 等坑；并明确**服务器之间/跨境上游一律用 SS（`-F=ss://…`）而不是明文 SOCKS5**。 |
| 2026.12.07 | 2026-12-07 | 新增 **Phase 12 双服务器链式** 与 `references/11-adspower-two-hop-relay.md`：AdsPower 只填一个 SSH 端点（中转服务器），中转按专用账号 UID 透明转发到美国出口，unbound 把 DNS 也从美国发出，本机可完全不常驻 Clash；补 AdsPower 检查接口误报、`ufw limit` 静默丢并发、明文 SOCKS5 跨境被重置等坑。 |
| 2026.12.01 | 2026-12-01 | 补三处易漏点：① 用**IP 直连**会绕过按 Host 名匹配的 `ProxyCommand`，需给 IP 也钉 Host 块；② **IDE / agent 可能自带 SSH 库**，不读 `~/.ssh/config`，需关梯子试连来判定；③ 多个本地代理端口并存时，某个挂掉会让流量**静默直连**，给出 `curl -x` 判据。同步进 `AGENTS.md` §6、`00-START-HERE` Step 5、`references/06` 坑表。 |
| 2026.11.28 | 2026-11-28 | 补两条实测：一个 Pro 升级到 Max（额度归零），另一个 Pro 周额度用到 99% 仍未封；附升级录屏（静音、画面未剪）。 |
| 2026.11.26 | 2026-11-26 | 额度守护改为**两层判定**：新增周额度地板（≤13% 停用，落盘不重抽，`WEEK_FLOOR_PCT` 可调）；5h 仅作选号依据；命中地板/死号立即切、不受驻留限制；等待改为比「周重置+30~60min」与「5h 重置+10~30min」取更早；补 `scripts/quota-guard2-selftest.sh`（11 项自检）；文档补 CloudCLI 边界与四个 bug 复盘。 |
| 2026.11.24 | 2026-11-24 | 新增 **Phase 11 多账号额度轮换** 与 `references/10-quota-switching.md`、`scripts/quota-guard2.sh`：响应头读 5h/7d 利用率与重置时间；剩余 10–20% 触发（每次重抽）；切换后驻留 30 分钟；双号都满时等最近重置 + 30–60 分钟随机再切；续跑串行、间隔 5–10 秒；重启保留原 model/effort。 |
| 2026.11 | 2026-11-22 | **首个开源版（MIT）**：免费发布，可自由使用、修改、分发；支付章节重写为「自备 Visa / Mastercard 走日本区 Google Play（手机操作）」或「买成品号」，并强调手机订阅前先按 `references/09` 对齐出口、通过四项检测再付款；新增 `README.md`、打赏与联系二维码。版本号自此改为「年份.月份」。 |
| 1.3.1 | 2026-11-19 | 补指纹浏览器时区坑：AdsPower「时区=基于 IP」有按美国东部兜底的情况，实测出现「系统时区 NY / IP 时区 LA」；改为自定义 `America/Los_Angeles` 并强调 -8 区多个同名偏移只有 LA 可用；补「地理位置自定义但经纬度留空 = 无定位」的坑。同步进 `references/03`、`06` 坑表与卡点速查。 |
| 1.3.0 | 2026-11-17 | 新增 `references/09-mobile.md` 与 Phase 10「手机端」：真机边界（只能一号一机）、用 `dialer-proxy` 复刻链式、导入配置五个坑（先停 VPN / 内网直连 / 域名钉 IP / 同名草稿 / adb 批量推）、APN 关 IPv6 且不碰 IMS、四项泄漏自检、WebRTC 只认 host 候选、断网锁定不可靠、App 后台封锁三条命令。全部为实测结论，不含任何真实地址。 |
| 1.2.0 | 2026-11-15 | 新增「订阅 KYC vs 门户 KYC」：两者入口、目的、严格程度不同，门户 KYC 与《支持地区政策》绑定且通过不等于保住账号；补 2026-11-12《2026 使用政策》生效与「物理位置」条款；身份一致性从三样改为四样（IP / 支付 / 订阅 KYC / 门户 KYC）。 |
| 1.1.4 | 2026-11-12 | 新增「试试这样问我」引导语：frontmatter 加 `examples` 列表，正文加同名小节（两种读取方式都覆盖），供市场页展示首次使用引导。 |
| 1.1.3 | 2026-11-12 | 市场展示名去掉空格与全角括号，改为 `Claude防封全链路教程-2026年10月`；英文展示名同步改为连字符写法。原因：付费资产名称只允许中英文、数字、`-`、`—`。 |
| 1.1.2 | 2026-11-03 | 实测口径统一为「2026-10-08 注册，持续可用至今」，替换原来的「截至 2026-10-31 三周多未封」。 |
| 1.1.1 | 2026-11-01 | 把「SSH 走代理」从**建议**升级为**强制闸门**：新增 `scripts/ssh-guard.sh`（静态 + 端口 + 实时三层检查，不通过直接退出）与 `scripts/ensure-ssh-proxy.sh`（幂等写入 `~/.ssh/config` 的 `ProxyCommand`，带备份和 `ssh -G` 校验）；`AGENTS.md` 第 6 节重写为「连服务器前的硬闸门」，禁止动作表加了「`ssh -o ProxyCommand=none` 绕过」与「闸门没通过就开连」两条，交付清单加了一条验收；红线第 3 条改为按闸门执行。原因：agent 真执行那一层会跳步，光写「建议」等于没写。 |
| 1.1.0 | 2026-11-01 | 新增「SSH 直连的永久修复：ProxyCommand」（见 `references/06`）：给 `~/.ssh/config` 的服务器条目加 `ProxyCommand connect -H 127.0.0.1:7897 %h %p`，SSH 从此永远走本地代理、不再依赖 TUN；Clash 完全退出时 **fail-closed**（直接连不上），而不是悄悄退回直连漏真实 IP。`00-START-HERE` 的 Step 5 加了配置步骤，红线第 3 条与 `references/05` 同步更新。 |
| 1.0.0 | 2026-10-31 | 首个版本 |

---

## 关于作者

作者：**future** ｜ 免费开源（MIT），转载请注明出处。

**① 打赏**

制作这份 skill 不易，如果它对你有帮助，可以根据自己的实际情况进行打赏，作者感激不尽。

<p>
<img src="assets/qr/alipay.png" alt="支付宝收款码" width="260" />
<img src="assets/qr/wechat-pay.png" alt="微信收款码" width="260" />
</p>

**② 联系与服务**

加我好友沟通，了解防封全链路，也提供全链路防封服务或者单环节交付服务。

微信号：**future_qyf**（也可直接扫下方二维码）

<p><img src="assets/qr/wechat-friend.png" alt="微信好友二维码" width="260" /></p>

**③ 边界声明**

本 skill 完全免费开源，打赏纯属自愿，不构成任何服务购买或交付承诺；一对一服务请单独沟通。

> 文中出现的服务器、机场、KYC 等价格均为市场参考价，会随行情波动；作者提供的服务以实际报价为准。
