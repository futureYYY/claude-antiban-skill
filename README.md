[![TokenDock · Claude 使用手册](assets/tokendock.svg)](https://tokendock.online/)

# Claude 防封 Skill

简体中文 · [English](README.en.md)　|　作者 [future](https://github.com/futureYYY/claude-antiban-skill)

[![版本 v2026.12.22.2 · 最近实测 2026.12.30 · MIT · Linux / macOS / Windows](assets/status.svg)](https://github.com/futureYYY/claude-antiban-skill/releases)

> **合作推荐 · [AdsPower 指纹浏览器](https://www.adspower.net/share/IlXV6l)　｜　10 环境 · 周卡**
>
> [通过合作链接注册，领取会员周卡 →](https://www.adspower.net/share/IlXV6l)　注册后在客户端左下角点「免费试用」手动激活。
>
> 作者实际使用的工具。通过链接注册可支持项目更新，权益以 AdsPower 活动规则为准，使用本仓库无需注册。

[快速开始](#start) · [免费与付费](#compare) · [文档中心](#docs) · [实测记录](#evidence) · [常见问题](#faq) · [官网](https://tokendock.online/) · [福利中心](https://tokendock.online/benefits/)

## 这份手册适合你吗？

如果你在用 Claude 网页版或 Claude Code，想弄清自己的运行环境、读懂额度变化、排查账号异常，可以从这里开始。手册包含 **19 步指南、11 篇专题和 13 个脚本**，需要基本的终端与 SSH 使用经验。

**这不是“不被封”的保证。** 我们把仍在用、未续期和被停用的账号一起记录，便于你判断哪些结论值得参考。仓库提供免费文档和工具，不包含服务器、账号或订阅。

## 效果展示 · Claude 管理平台

[![运营总览，点击查看完整时间线](assets/orbit/orbit-overview.webp)](https://tokendock.online/ops#ops-overview)

**2026-12-30 19:04–19:05（北京时间）** · 这是配套服务的管理界面，并非安装免费 Skill 后自带的功能。

<details>
<summary>展开同一时段的账号管理和额度管理截图</summary>

[![账号管理](assets/orbit/orbit-accounts.webp)](https://tokendock.online/ops#ops-accounts)

[![额度管理](assets/orbit/orbit-quota.webp)](https://tokendock.online/ops#ops-quota)

</details>

[工作台演示](https://tokendock.online/claude-full-chain#sec-usage) · [仓库内的后台时间线](docs/claude-admin.md) · [完整实测记录](https://tokendock.online/evidence)

## 核心能力

| 想解决的问题 | 先看哪里 | 能对照什么 |
| --- | --- | --- |
| 不清楚运行环境是否符合要求 | [环境检查](references/01-server-and-ip.md) | 各项检查结果与局限性 |
| 远程连接或浏览器表现异常 | [网络诊断](references/02-chain-proxy-and-dns.md) · [浏览器](references/03-browser-fingerprint.md) | 网络、DNS 与客户端设置 |
| 订阅、用量或账号状态有疑问 | [账号与支付](references/04-account-and-payment.md) · [失败复盘](references/06-redlines-and-lessons.md) | 账单、额度与官方通知 |
| 不确定文件在哪里执行 | [Claude Code](references/05-claude-code-remote.md) | 服务器与本机的权限边界 |

<a id="start"></a>
## 快速开始

1. [下载最新 ZIP](https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/claude-antiban-skill-latest.zip)，或浏览 [全部发行版本](https://github.com/futureYYY/claude-antiban-skill/releases)。
2. 在独立目录解压并核对文件清单，阅读 [起步指南](00-START-HERE.md) 和 [使用规则](AGENTS.md)。
3. 先确定要解决的问题，再对照每步的预期结果。若校验失败，先暂停，不要用自己的清单覆盖原版。

**给本机 Agent 的一句话**（适用于 Qoder、Cursor、Codex、WorkBuddy）

```text
请阅读 https://github.com/futureYYY/claude-antiban-skill 的起步指南，先核实版本和前置条件，列出适合我当前环境的检查项。涉及系统设置、付款、验证或凭据时先让我确认。
```

<details>
<summary>安装目录、完整性校验与故障反馈</summary>

- Claude Code：`~/.claude/skills/claude-antiban-2026/`
- Qoder：`~/.qoder/skills/claude-antiban-2026/`
- 在解压后的发行包根目录运行 `sha256sum -c MANIFEST.sha256`。结果只表示文件是否与该清单一致，不能替代下载来源验证。仓库主分支的文档更新可能早于下一次发行。
- 按 [故障反馈说明](references/07-agent-protocol.md) 写清步骤、现象、已尝试的操作和需要的帮助。不要粘贴账号、密钥或个人资料。

</details>

<a id="compare"></a>
## 免费版与付费版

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
| 监控 | 脚本自查 | **Claude 管理平台**：存活率、额度、节点、链路 |
| 使用手册 | `SKILL.md` / `references/` | 客户版手册（不讲技术细节） |
| 质保 | 无 | **30 天**：补同档位成品号，或按比例退款 |
| 周期 | 自己安排 | **10 天**（不算排期，最快）：3 天我方稳定使用不被封才交付 + 客户体验 7 天未被封算最终交付 |

<details>
<summary>展开查看权限、质保条件与退款计算方式</summary>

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

</details>

> **社区福利是单独的体验计划。** 通过[福利中心](https://tokendock.online/benefits/)查看邀请、有效期与权限；不要把普通交付的项目目录授权与福利包的本机全盘授权混为一谈。

<a id="evidence"></a>
## 实测记录

**截至 2026-12-30，共观察 4 个账号。** 其中 2 个 Pro 在用，1 个 Max 未续期，1 个 Pro 被停用。Claude 管理平台显示的 100% 只对应当时在管的 2 个账号，不是所有历史样本的成功率，也不能预测其他账号的结果。

- **在役**：us9929 测试专用号（Pro）存活 **19 天**（2026-12-11 18:43:32 首次授权）；us4837 自己号（Pro）存活 **17 天 20 时**（2026-12-12 22:23:37 首次授权）。两个账号均正常存活，异常次数 0。
- **已停**：原来的 Max 号到期没续期；原来的 Pro 号 2026-12-09 被 Anthropic 吊销访问权限（订阅 OAuth 当 API 用 + 机房 IP + 满额自动化；封禁前没用网页版：Claude Code 100% / Chats 0%；已申诉但保持原判）
- **⚠ 不要自动化作业**：不要把订阅号当 API 后端——不要 `claude -p` 无人值守批量跑、不要撞满额度、不要在网页 / 本机 / 服务器之间来回换环境

封禁邮件原文 + 中文翻译 + 细节：<https://tokendock.online/evidence#status>

<details>
<summary>展开 12 月的快照、用量与时间线</summary>

- **2026-12-30 19:04–19:05 · 一次后台快照**：2 个在管账号，当前存活率 100%（存活 19 天 / 17 天 20 时）；5 小时触线 0、周额度触线 0（us4837 周额度 24%，us9929 周额度 98%）；Claude 存活率 100%（2/2），Token 消耗 622.93M（环比 ↑117.3%）。
- **2026-12-25 20:12–20:14**：2 个在管账号，存活率 100%，Token 消耗 121.45M。
- **2026-12-21**：第一次公开 Claude 管理平台截图，3 个节点在线。
- **2026-12-16**：实测记录更新，2 个 Pro 在役。
- **2026-12-11 → 12-12**：两个账号首次授权。

完整时间线与截图：[docs/claude-admin.md](docs/claude-admin.md)

</details>

<details>
<summary>历史档案 · 11 月订阅实录、升级录屏与当时的用量（非当前状态）</summary>

### 订阅实录（2026-11-23）

**2026-11-23 晚上 10 点左右，通过 Google Play 给过期的 Max 账号续订了 Pro。**

> 手机截图上的时间请忽略：系统时区已改为与美国一致。

<p>
  <a href="assets/proof/renewal-2026-11-23.png" target="_blank"><img src="assets/proof/renewal-2026-11-23.png" alt="Google Play 续订 Pro 后的用量页" width="620" /></a>
</p>

订阅全程录屏（1 分钟，沉浸式走一遍 Google Play 付款到 Pro 到账）：

<https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/immersive-subscribe.mp4>

### 账号现状（2026-12-30 更新）

- **在役**：us9929 测试专用号（Pro）存活 **19 天**（2026-12-11 18:43:32 首次授权）；us4837 自己号（Pro）存活 **17 天 20 时**（2026-12-12 22:23:37 首次授权）。两个账号均正常存活，异常次数 0。
- **已停**：原来的 Max 号到期没续期；原来的 Pro 号 2026-12-09 被 Anthropic 吊销访问权限（订阅 OAuth 当 API 用 + 机房 IP + 满额自动化；封禁前没用网页版：Claude Code 100% / Chats 0%；已申诉但保持原判）
- **⚠ 不要自动化作业**：不要把订阅号当 API 后端——不要 `claude -p` 无人值守批量跑、不要撞满额度、不要在网页 / 本机 / 服务器之间来回换环境

封禁邮件原文 + 中文翻译 + 细节：<https://tokendock.online/evidence#status>

### 实测记录（2026-11-28 · 已过时）

截至 2026-11-28，两个号都正常，没有一个被封：

- **一个 Pro 已升级到 Max**，升级后额度归零（周 0%）
- **另一个 Pro 正常使用**，周额度已用 **99%**，账号仍然正常
- 两条链路（pc 端 / 服务器端）都没有触发风控

<p>
  <a href="assets/proof/max-upgraded.png" target="_blank"><img src="assets/proof/max-upgraded.png" alt="升级到 Max 后的用量页" width="520" /></a>
  <a href="assets/proof/pro-week-99.png" target="_blank"><img src="assets/proof/pro-week-99.png" alt="另一个 Pro 周额度 99%" width="520" /></a>
</p>

升级过程录屏（已静音，画面未剪）：随 Release 资产 [upgrade-to-max-silent.mp4](https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/upgrade-to-max-silent.mp4) 提供。

<details><summary>更早的记录（2026-11-23）</summary>

- 一个 **Pro** 号经历了续期（本周用量 31%，Claude Code 44%）
- 另一个原本 **Max** 的账号没有续期，显示为 **Free**

</details>

<p>
  <a href="assets/proof/pro-usage-v4.png" target="_blank"><img src="assets/proof/pro-usage-v4.png" alt="Pro 账号用量" width="520" /></a>
  <a href="assets/proof/max-to-free-v4.png" target="_blank"><img src="assets/proof/max-to-free-v4.png" alt="Max 未续期变为 Free" width="400" /></a>
</p>

> 截图已隐去姓名与组织 ID，日期和套餐状态未做改动。

</details>

<a id="docs"></a>
## 文档中心

[主手册](SKILL.md) · [19 步起步指南](00-START-HERE.md) · [Agent 规则](AGENTS.md) · [专题目录](references/) · [相关工具：Claude 环境检查](https://github.com/futureYYY/claude-env-check)

| 分类 | 原始文档 |
| --- | --- |
| 服务器与网络 | [01 · 服务器与 IP](references/01-server-and-ip.md) · [02 · 链路与 DNS](references/02-chain-proxy-and-dns.md) |
| 客户端与订阅 | [03 · 浏览器环境](references/03-browser-fingerprint.md) · [04 · 账号与支付](references/04-account-and-payment.md) |
| 工作台与排障 | [05 · 远程工作台](references/05-claude-code-remote.md) · [06 · 使用红线](references/06-redlines-and-lessons.md) · [07 · Agent 反馈协议](references/07-agent-protocol.md) |
| 可选专题 | [09 · 手机端](references/09-mobile.md) · [10 · 额度](references/10-quota-switching.md) · [11 · 网络拓扑](references/11-adspower-two-hop-relay.md) · [12 · 桌面与手机](references/12-clash-desktop-and-phone.md) |

<details>
<summary>原有文件与脚本索引</summary>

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
│   ├── check-integrity.sh          完整性检查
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

</details>

## 更新日志

最近三次正式发行均在 2026-12-22。12 月 30 日的后台截图属于文档更新，并非新的安装包。

- [v2026.12.22.2](https://github.com/futureYYY/claude-antiban-skill/releases/tag/v2026.12.22.2) · 统一服务器说明和官网元数据。
- [v2026.12.22.1](https://github.com/futureYYY/claude-antiban-skill/releases/tag/v2026.12.22.1) · 明确一客一机、一环境、一账号的交付范围。
- [v2026.12.22](https://github.com/futureYYY/claude-antiban-skill/releases/tag/v2026.12.22) · 明确最快 10 天的交付周期，排队时间另计。

[全部发行版本](https://github.com/futureYYY/claude-antiban-skill/releases) · [历次文档改动](https://github.com/futureYYY/claude-antiban-skill/commits/main/)

<a id="faq"></a>
## 常见问题

<details><summary>环境检查都通过，就能保证账号不被封吗？</summary>

不能。检查结果只描述当时的配置。平台规则可能变化，记录中也包含实际的封禁和申诉结果。

</details>

<details><summary>需要购买 AdsPower 或付费服务吗？</summary>

不需要。开源手册可以独立阅读。AdsPower 周卡是合作权益，不是使用手册的前置条件，也不是 Claude Pro 订阅。

</details>

<details><summary>免费版可以直接修改本机文件吗？</summary>

免费方案中的 Claude Code 在服务器执行。涉及本机读写的工作台须单独授权，使用前请先核对授权范围和停用方式。

</details>

<details><summary>5 小时额度与周额度怎么看？</summary>

两个时间窗口分别计算。先核对采样时间，再看各自的剩余比例和重置提示。上方截图是历史快照，不提供实时查询。

</details>

## 项目支持

欢迎在 [GitHub](https://github.com/futureYYY/claude-antiban-skill) 点 Star，或[提交 Issue](https://github.com/futureYYY/claude-antiban-skill/issues)。贡献修订时请写清文档位置、现有问题、建议改法与复核依据，勿附真实凭据。

[官网](https://tokendock.online/) · [联系与服务](https://tokendock.online/contact) · 微信 `future_qyf` · [MIT 许可证](LICENSE)

<details>
<summary>合作推荐 · AdsPower 原始海报</summary>

[![AdsPower 合作推广：10 环境周卡](assets/partner/adspower-reward.jpg)](https://www.adspower.net/share/IlXV6l)

</details>

<details>
<summary>联系作者和自愿打赏</summary>

### 打赏

制作这份 skill 不易，如果它对你有帮助，可以根据自己的实际情况进行打赏，作者感激不尽。

<p>
  <img src="assets/qr/alipay.png" alt="支付宝收款码" width="300" />
  <img src="assets/qr/wechat-pay.png" alt="微信收款码" width="300" />
</p>

---

### 联系与服务

加我好友沟通，了解防封全链路，也提供全链路防封服务或者单环节交付服务。

微信号：**future_qyf**（也可直接扫下方二维码）

更多实测记录与说明：https://tokendock.online/

<p><img src="assets/qr/wechat-friend.png" alt="微信好友二维码" width="300" /></p>

</details>

## 使用边界与许可

- 本 skill **完全免费开源**，打赏纯属自愿，不构成任何服务购买或交付承诺；一对一服务请单独沟通。
- 文中出现的服务器、机场、KYC 等价格均为**市场参考价**，随行情波动；作者提供的服务以实际报价为准。
- 使用者需自行确认所在地区的法律法规与平台条款，因使用产生的后果由使用者自行承担。

---

### 许可

MIT License，详见 [LICENSE](LICENSE)。转载请注明出处。
