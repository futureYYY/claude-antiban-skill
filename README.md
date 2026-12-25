# Claude 防封 skill

简体中文 ｜ [English](README.en.md)

> 版本：2026.12.22.2 ｜ 许可：MIT ｜ 作者：future

一套实测跑通的 Claude 账号防封全链路手册：从挑选美国住宅 IP、搭 Clash 链式代理、堵 DNS / IPv6 泄漏、配置 [AdsPower 指纹环境](https://www.adspower.net/share/IlXV6l)，到注册养号、订阅支付、Claude Code 远程使用，以及被封之后的自查顺序。

> 它记录的是「一套方法」，**不是「保证不被封」的承诺**。账号是否被封取决于执行是否到位、账号来源、IP / 支付 / KYC 是否同源，以及平台策略。

> 🎁 通过下方链接注册，可领 AdsPower【10 环境 · 周卡】会员一张（客户端左下角「免费试用」手动激活）：https://www.adspower.net/share/IlXV6l

---

## 下载

- **最新版（推荐，永远指向最新）**：https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/claude-antiban-skill-latest.zip
- 历史版本：https://github.com/futureYYY/claude-antiban-skill/releases

## 给 AI agent 的一句话（直接复制）

> 从 github 上安装此 skill：https://github.com/futureYYY/claude-antiban-skill ，把 Claude 稳定使用的环境从零搭起来，一步步带我走。

发给你的 agent（WorkBuddy / Qoder / Cursor / Codex 都行）即可，它会自己把仓库拉下来照着跑。

<details>
<summary>agent 看到这句时该怎么做</summary>

1. `git clone https://github.com/futureYYY/claude-antiban-skill`（拉不下来就让用户给 zip，解压后同样处理）
2. 读 `AGENTS.md`（硬规则）和 `00-START-HERE.md`（Step 1→19 剧本）
3. 一步一步执行，每步都要跑出「你会看到什么」里的判据才算通过，不许跳步
4. 能自己做的全部自己做，只在付款、手机接码、证件自拍、UAC 弹窗这四类事情上找用户
5. 卡住时按 `references/07-agent-protocol.md` 的四段式回报：【卡在 Step N】/ 现状 / 判定 / 需要你 / 拿到之后我会

</details>

---

## 免费版与付费版的区别（重要）

| 项目 | 免费版（本仓库） | 付费版（全链路交付） |
|---|---|---|
| 服务器 | 自己选、自己买、自己配（文档 + 脚本） | 我们选型、购买、配置，**一客一机一环境一账号、独立节点** |
| 出口与链式 | 自己搭（文档 + 脚本） | 我们搭好，独立出口节点 |
| 指纹环境 | 自己配（`references/03`） | 我们配好：AdsPower、时区与语言对齐 |
| Claude 网页端 | 自己配 | 我们配好，打开即用 |
| 账号与订阅 | 自己注册、自己付款 | **成品号（含订阅）** |
| Claude Code | 自己装在服务器上 | 装在服务器 + **Orca 客户端** |
| 文件读写 / 命令 | **仅服务器本地** | 服务器 + **本机**（Orca，按指定目录授权） |
| 交付方式 | 按文档自己搭 | ZIP 包 + 客户本地 Agent 自动配置 |
| 监控 | 脚本自查 | **Orbit 后台**：存活率、额度、节点、链路 |
| 使用手册 | `SKILL.md` / `references/` | 客户版手册（不讲技术细节） |
| 质保 | 无 | **30 天**：补同档位成品号，或按比例退款 |
| 周期 | 自己安排 | **10 天**（不算排期，最快）：3 天我方稳定使用不被封才交付 + 客户体验 7 天未被封算最终交付 |

> 一句话：**免费版能跑通，付费版是全套服务。**
> 免费版覆盖服务器侧全部流程；付费版多出「成品号 + 代配置 + 本机读写 + 监控 + 质保」。

**免费版的能力边界**

Claude Code 只装在**服务器**上，所有文件读写与命令执行都发生在服务器本地。

- 能读写：服务器上的文件，在服务器上执行命令
- 不能读写：**你自己电脑（本机）上的文件**
- 要改本机文件：先把文件传到服务器（`scp` / `rsync` / `git`）→ 在服务器上改 → 再同步回本机

**付费版的质保**

30 天服务期，从交付签收算到封号那天：

- 补一个同档位订阅的成品号（补的号再次被封，不再售后），或
- 按比例退款：`支付金额 × (1 − 20%) × (30 − 存活天数) ÷ 30`

**付费版的边界**

不做共享号、不做多人共用、不批量开号；一客一机一环境一账号。
聊天正文默认不采集，排障需客户授权；Orca 文件权限按指定项目目录开，不开放整机。
质保只保平台策略性封号；客户自行改密、换环境、共享或自动化违规不保。

## 付费版长什么样：Orbit 后台时间线

后台入口：<https://www.tokendock.online/orbit/>（管理员登录）。2026-12-25 20:12–20:14 的四张截图属于同一个时间点：

| 账号管理 | 额度管理 |
|---|---|
| ![账号管理](assets/orbit/orbit-accounts.webp) | ![额度管理](assets/orbit/orbit-quota.webp) |
| **客户管理** | **运营总览** |
| ![客户管理](assets/orbit/orbit-customers.webp) | ![运营总览](assets/orbit/orbit-overview.webp) |

- **2026-12-25 20:12–20:14 · 一次后台快照**：2 个在管账号，存活率 100%（存活 14 天 1 时 / 12 天 21 时）；5 小时触线 0、周额度触线 1（客户B 周额度 15%、独立账号 95%）；客户 4 条，在线 1；Claude 存活率 100%（2/2），Token 消耗 121.45M。
- **2026-12-21**：第一次公开 Orbit 后台截图，3 个节点在线。
- **2026-12-16**：实测记录更新，2 个 Pro 在役。
- **2026-12-11 → 12-12**：两个账号首次授权。

完整时间线与四张截图：[docs/orbit-ops.md](docs/orbit-ops.md)

---

## 包含什么

```
claude-antiban-2026/
├── SKILL.md                        主手册：原理、阶段划分、判据
├── 00-START-HERE.md                19 步剧本，照着做即可
├── AGENTS.md                       交给 AI agent 的硬规则与完成定义
├── references/
│   ├── 01-server-and-ip.md         服务器选型与住宅 IP 五项验收
│   ├── 02-chain-proxy-and-dns.md   链式代理与 DNS 泄漏
│   ├── 03-browser-fingerprint.md   AdsPower 指纹逐项配置
│   ├── 04-account-and-payment.md   注册、养号、订阅与支付（2026-11 更新）
│   ├── 05-claude-code-remote.md    Claude Code 只装服务器、本机远程用
│   ├── 06-redlines-and-lessons.md  真正会封号的行为
│   ├── 07-agent-protocol.md        卡住时怎么向你回报（四段式）
│   ├── 09-mobile.md                手机端（可选）
│   ├── 10-quota-switching.md       多账号额度轮换（可选）
│   ├── 11-adspower-two-hop-relay.md  双服务器链式：AdsPower + 浏览器 SSH -D 跳板（可选）
│   └── 12-clash-desktop-and-phone.md 桌面/手机 Clash 现状对照（参考）
├── scripts/                        13 个可直接运行的脚本
│   ├── check-ip-quality.sh         IP 质量五项检测
│   ├── check-chain.sh              验证流量真的走了中转
│   ├── check-dns-leak.sh           DNS 泄漏检测
│   ├── harden-server.sh            服务器加固
│   ├── install-ss.sh               装 shadowsocks
│   ├── ssh-guard.sh                连服务器前的硬闸门
│   ├── ensure-ssh-proxy.sh         给 SSH 钉上代理
│   ├── weekly-check.sh             每周自查
│   ├── quota-guard2.sh             多账号额度守护
│   ├── quota-guard2-selftest.sh    额度守护自检
│   ├── claude-safe                 远程跑 Claude Code
│   └── cc
└── assets/                         二维码（qr/）与实拍证据（proof/）
```

---

## 推荐工具

<a href="https://www.adspower.net/share/IlXV6l" target="_blank"><img src="https://app-global.adspower.net/static/jpg/reward_post_1_CN.DotqRIAo.jpg" alt="AdsPower" width="100%" /></a>

> 作者实测使用；通过上方链接注册可支持本项目持续更新。

## 怎么用

**方式一：交给 AI（推荐）**

把整个目录丢给 WorkBuddy / Qoder / Cursor / Codex 等能跑命令的 agent，说一句：

> 从 github 上安装此 skill：https://github.com/futureYYY/claude-antiban-skill ，把 Claude 稳定使用的环境从零搭起来，一步步带我走。

agent 会先读 `AGENTS.md`，再按 `00-START-HERE.md` 的 Step 1 → 19 执行；你只在付款、收验证码、出证件的时候出现。

**实际用法**：本机不装 Claude Code，用 Qoder 这类 agent 下发指令，通过 SSH 让服务器上的 Claude 执行任务。

**方式二：自己动手**

1. 读 `00-START-HERE.md`，按 Step 顺序做
2. 每步都有「做什么 / 多久 / 你会看到什么 / 卡住看哪」
3. 原理和判据查 `references/`

**安装位置**

- Claude Code：`~/.claude/skills/claude-antiban-2026/`
- Qoder：`~/.qoder/skills/claude-antiban-2026/`

---

## 2026-12-08 更新

- **2026.12.08.2 · 双服务器方案再收紧**：中转不再监听 SOCKS；浏览器改用 `ssh -N -f` + `nologin` 用户 `webjump` + iptables UID 重定向，DNS 也走美国。效果：必须密钥、机器上无开放 SOCKS；补 `ClearAllForwardings` 吞 `-D`、1080/1081 被 Clash/mihomo 占用、Windows 空 DACL 等坑
- 新增 **桌面/手机 Clash 现状对照**：桌面 Clash Verge Rev 用 profile 脚本注入节点（`dialer-proxy`、TUN 排除、DNS）；手机 CMFA 两种配置（日本→美国链式 / KR SS）与 adb 导入
- 手机验收四项：出口 IP、DNS 全美国、WebRTC 无泄露、服务器侧来源是中转 IP
- 坑：同名配置都显示「已激活」、导入后未激活、桌面改生成物被覆盖
- **选型**：服务器之间 / 跨境上游一律用 Shadowsocks（`-F=ss://…`），不要用明文 SOCKS5；中转服务器上不要监听 SOCKS
- 详见 `references/12-clash-desktop-and-phone.md`、`references/11-adspower-two-hop-relay.md` 五之二

## 2026-12-07 更新

- 新增 **双服务器链式（Phase 12）**：AdsPower 用 **SSH 代理**连中转服务器（韩国/香港/日本），中转按专用账号 UID 透明转发到美国出口，**本机可以完全不常驻 Clash**
- 中转上的 DNS 用 unbound `tcp-upstream` 也走美国，避免「IP 美国、DNS 中转国」
- 验收：出口美国、DNS 全美国、WebRTC 无候选（禁用 + `--disable-quic`）、出口服务器只见中转 IP
- 踩坑记录：AdsPower 检查接口误报、`ufw limit` 静默丢并发、明文 SOCKS5 跨境被重置、云安全组与 UFW 两层
- 详见 `references/11-adspower-two-hop-relay.md`

## 2026-11-24 更新

- 新增 **多账号额度轮换**：两个 Pro 号自动顶班，剩 X%（10–20）就切、X 分钟一检
- **周额度地板 13%**：周剩余 ≤13% 停用该号，5h 再空也不用；地板落盘不重抽
- 5h 只做选号依据：每轮抽 X=10–20，剩 X% 时换到 5h 更宽的号
- 命中地板立即切、不受 30 分钟驻留限制；等待比「周重置+30~60 分」与「5h 重置+10~30 分」取更早
- 新增 `scripts/quota-guard2-selftest.sh`（11 项断言）
- 续跑只发「继续」给未完成的会话，串行、间隔 5–10 秒
- 重启保留原 `--model / --effort`
- 详见 `references/10-quota-switching.md`、`scripts/quota-guard2.sh` 与 `scripts/quota-guard2-selftest.sh`

## 订阅实录（2026-11-23）

**2026-11-23 晚上 10 点左右，通过 Google Play 给过期的 Max 账号续订了 Pro。**

> 手机截图上的时间请忽略：系统时区已改为与美国一致。

<p>
  <a href="assets/proof/renewal-2026-11-23.png" target="_blank"><img src="assets/proof/renewal-2026-11-23.png" alt="Google Play 续订 Pro 后的用量页" width="620" /></a>
</p>

订阅全程录屏（1 分钟，沉浸式走一遍 Google Play 付款到 Pro 到账）：

https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/immersive-subscribe.mp4

## 账号现状（2026-12-16 更新）

- **在役**：合作交付的 Pro 号存活 **4 天 14 小时**（2026-12-11 18:43 首次授权 → 12-16 09:26 实测）；自己的新 Pro 号存活 **3 天 10 小时**（2026-12-12 22:42:31 → 12-16 09:37 实测）
- **已停**：原来的 Max 号到期没续期；原来的 Pro 号 2026-12-09 被 Anthropic 吊销访问权限（订阅 OAuth 当 API 用 + 机房 IP + 满额自动化；封禁前没用网页版：Claude Code 100% / Chats 0%；已申诉）
- **⚠ 不要自动化作业**：不要把订阅号当 API 后端——不要 `claude -p` 无人值守批量跑、不要撞满额度、不要在网页 / 本机 / 服务器之间来回换环境

封禁邮件原文 + 中文翻译 + 细节：<https://tokendock.online/evidence#status>

## 实测记录（2026-11-28 · 已过时）

截至 2026-11-28，两个号都正常，没有一个被封：

- **一个 Pro 已升级到 Max**，升级后额度归零（周 0%）
- **另一个 Pro 正常使用**，周额度已用 **99%**，账号仍然正常
- 两条链路（pc 端 / 服务器端）都没有触发风控

<p>
  <a href="assets/proof/max-upgraded.png" target="_blank"><img src="assets/proof/max-upgraded.png" alt="升级到 Max 后的用量页" width="520" /></a>
  <a href="assets/proof/pro-week-99.png" target="_blank"><img src="assets/proof/pro-week-99.png" alt="另一个 Pro 周额度 99%" width="520" /></a>
</p>

升级过程录屏（已静音，画面未剪）：随 Release 资产 `upgrade-to-max-silent.mp4` 提供。

<details><summary>更早的记录（2026-11-23）</summary>

- 一个 **Pro** 号经历了续期（本周用量 31%，Claude Code 44%）
- 另一个原本 **Max** 的账号没有续期，显示为 **Free**

</details>

<p>
  <a href="assets/proof/pro-usage-v4.png" target="_blank"><img src="assets/proof/pro-usage-v4.png" alt="Pro 账号用量" width="520" /></a>
  <a href="assets/proof/max-to-free-v4.png" target="_blank"><img src="assets/proof/max-to-free-v4.png" alt="Max 未续期变为 Free" width="400" /></a>
</p>

> 截图已隐去姓名与组织 ID，日期和套餐状态未做改动。

## 2026-11 重要更新

官方风控进一步收紧，通过**第三方代充 + iOS 渠道**充值的账号，**订阅不到账**的概率明显上升；即便到账，代充绑的是别人的支付链，一旦拒付或回溯，订阅作废、账号连带封禁。

当前相对稳妥的两条路：

1. **自备国内 Visa / Mastercard + Google Play 订阅** —— 手机端操作，付款地区选日本，绑定自己的卡即可；作者本人的 Pro 续费就是这条路径，详见 `references/04-account-and-payment.md`
2. **买成品号** —— 只买能改邮箱、能换绑的；到手当天先正常用，满 24 小时后第二天再改密码与恢复邮箱

详见 `references/04-account-and-payment.md`。

---

## 完整性校验

下载后先验一遍，确认没被第三方改过：

```bash
cd claude-antiban-2026
sha256sum -c MANIFEST.sha256
```

全部 `OK` 即原版。出现 `FAILED` 说明文件被改过，请从 [GitHub Releases](https://github.com/futureYYY/claude-antiban-skill/releases) 重新下载。


## 打赏

制作这份 skill 不易，如果它对你有帮助，可以根据自己的实际情况进行打赏，作者感激不尽。

<p>
  <img src="assets/qr/alipay.png" alt="支付宝收款码" width="300" />
  <img src="assets/qr/wechat-pay.png" alt="微信收款码" width="300" />
</p>

---

## 联系与服务

加我好友沟通，了解防封全链路，也提供全链路防封服务或者单环节交付服务。

微信号：**future_qyf**（也可直接扫下方二维码）

更多实测记录与说明：https://tokendock.online/

<p><img src="assets/qr/wechat-friend.png" alt="微信好友二维码" width="300" /></p>

---

## 边界声明

- 本 skill **完全免费开源**，打赏纯属自愿，不构成任何服务购买或交付承诺；一对一服务请单独沟通。
- 文中出现的服务器、机场、KYC 等价格均为**市场参考价**，随行情波动；作者提供的服务以实际报价为准。
- 使用者需自行确认所在地区的法律法规与平台条款，因使用产生的后果由使用者自行承担。

---

## 许可

MIT License，详见 [LICENSE](LICENSE)。转载请注明出处。
