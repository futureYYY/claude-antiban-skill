# Claude Anti-Ban Skill

[简体中文](README.md) ｜ English

**Free & open source ｜ Author: future ｜ Version: 2026.12.22.2 ｜ License: MIT**

A field-tested playbook for keeping Claude accounts alive: picking a genuine US residential IP, building a Clash chain proxy, plugging DNS/IPv6 leaks, configuring the [AdsPower fingerprint browser](https://www.adspower.net/share/IlXV6l), warming up an account, choosing a payment route, running Claude Code remotely, and self-checking after a ban.

> This is **a method**, not a guarantee. Whether an account survives depends on execution, account origin, whether IP / payment / KYC are consistent, and the platform's own policy.

> 🎁 Register through the link below to claim an AdsPower 10-environment weekly pass (activate it manually under "Free trial" in the client): https://www.adspower.net/share/IlXV6l

---

## Download

- **Latest (always points to the newest build)**: https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/claude-antiban-skill-latest.zip
- All versions: https://github.com/futureYYY/claude-antiban-skill/releases

## One line for your AI agent (copy this)

> Using https://github.com/futureYYY/claude-antiban-skill, set up a stable Claude environment from scratch and walk me through it step by step.

Send it to your agent (WorkBuddy / Qoder / Cursor / Codex …). It will clone the repo and follow it.

---

## Free vs. paid (important)

| Item | Free (this repo) | Paid (full-chain delivery) |
|---|---|---|
| Server | You pick, buy and configure it (docs + scripts) | We select, purchase and configure it — **one machine, one environment, one account per client, dedicated node** |
| Egress & chain | You build it (docs + scripts) | Built for you, dedicated exit node |
| Fingerprint environment | You configure it (`references/03`) | Configured for you: AdsPower, timezone and locale aligned |
| Claude web | You configure it | Configured for you, works on open |
| Account & subscription | You register and pay | **Ready-made account with subscription** |
| Claude Code | You install it on the server | Installed on the server + **Orca client** |
| File I/O and commands | **Server side only** | Server + **local machine** (Orca, scoped to a chosen directory) |
| Delivery | Follow the docs yourself | ZIP bundle + the client's local agent configures it |
| Monitoring | Self-check scripts | **Orbit dashboard**: survival, quota, nodes, link latency |
| Manual | `SKILL.md` / `references/` | Client manual (no technical detail) |
| Warranty | None | **30 days**: replacement account, or pro-rata refund |
| Timeline | Your own pace | **10 days** (fastest, excluding queue): 3 days of stable use on our side before delivery + 7 days of client trial; final acceptance if still unbanned |

> In short: **the free edition gets you working; the paid edition is the full service.**
> The free edition covers the whole server side; the paid edition adds a ready-made account, done-for-you configuration, local file I/O, monitoring and warranty.

**Free edition limits**

Claude Code runs **only on the server**. All file reads/writes and command execution happen on the server.

- Can read/write: files on the server, run commands on the server
- Cannot read/write: **files on your own computer**
- To edit local files: upload them to the server (`scp` / `rsync` / `git`), edit there, then sync back

**Paid edition warranty**

A 30-day service window, counted from delivery acceptance to the day the account is banned:

- a replacement ready-made account at the same tier (a replacement that is banned again is not covered), or
- a pro-rata refund: `amount paid × (1 − 20%) × (30 − days survived) ÷ 30`

**Paid edition boundaries**

No shared accounts, no multi-user sharing, no bulk account creation; one machine, one environment, one account per client.
Chat content is not collected by default; troubleshooting requires client authorization. Orca file access is scoped to a nominated project directory, not the whole machine.
The warranty covers policy-driven bans only; bans caused by the client changing credentials, switching environments, sharing, or violating automation rules are not covered.

## What the paid edition looks like: Orbit dashboard timeline

Dashboard: <https://www.tokendock.online/orbit/> (admin login). The four screenshots from 2026-12-25 20:12–20:14 belong to one point in time:

| Accounts | Quota |
|---|---|
| ![Accounts](assets/orbit/orbit-accounts.webp) | ![Quota](assets/orbit/orbit-quota.webp) |
| **Customers** | **Overview** |
| ![Customers](assets/orbit/orbit-customers.webp) | ![Overview](assets/orbit/orbit-overview.webp) |

- **2026-12-25 20:12–20:14 · one snapshot**: 2 managed accounts, 100% survival (14 d 1 h / 12 d 21 h); 0 five-hour alarms, 1 weekly alarm (client B 15% weekly, own account 95%); 4 customers, 1 online; Claude survival 100% (2/2), token usage 121.45M.
- **2026-12-21**: first public Orbit dashboard screenshots, 3 nodes online.
- **2026-12-16**: evidence page updated, two Pro accounts active.
- **2026-12-11 → 12-12**: first authorization of both accounts.

Full timeline and all four screenshots: [docs/orbit-ops.md](docs/orbit-ops.md)

---

## What's inside

```
claude-antiban-2026/
├── SKILL.md                        Main manual: principles, phases, acceptance criteria
├── 00-START-HERE.md                19-step script, follow in order
├── AGENTS.md                       Hard rules for AI agents
├── references/
│   ├── 01-server-and-ip.md         Server selection & 5-point residential IP check
│   ├── 02-chain-proxy-and-dns.md   Chain proxy and DNS leaks
│   ├── 03-browser-fingerprint.md   AdsPower setup, item by item
│   ├── 04-account-and-payment.md   Registration, warming, payment (updated 2026-11)
│   ├── 05-claude-code-remote.md    Claude Code on the server, used remotely
│   ├── 06-redlines-and-lessons.md  What actually gets accounts banned
│   ├── 07-agent-protocol.md        Four-part format for reporting blockers
│   ├── 09-mobile.md                Mobile device (optional)
│   ├── 10-quota-switching.md       Multi-account quota rotation (optional)
│   ├── 11-adspower-two-hop-relay.md  Two-server SSH relay: AdsPower + browser SSH -D jump host
│   └── 12-clash-desktop-and-phone.md Desktop/phone Clash current setups (reference)
├── scripts/                        13 runnable scripts
├── assets/                         QR codes (qr/) and proof screenshots (proof/)
└── MANIFEST.sha256                 Integrity manifest (39 files)
```

---

## Recommended tool

<a href="https://www.adspower.net/share/IlXV6l" target="_blank"><img src="https://app-global.adspower.net/static/jpg/reward_post_1_CN.DotqRIAo.jpg" alt="AdsPower" width="100%" /></a>

> Used by the author in practice; registering through the link above helps keep this project updated.

## How to use

**Option 1 — hand it to an AI (recommended)**

Give the folder to WorkBuddy / Qoder / Cursor / Codex and say the one-liner above. The agent reads `AGENTS.md` first, then runs Steps 1→19 from `00-START-HERE.md`. You only show up for payments, SMS verification, ID documents, and UAC prompts.

**In practice**: nothing is installed locally — a coding agent such as Qoder sends commands over SSH to the Claude instance running on the server.

**Option 2 — do it yourself**

1. Read `00-START-HERE.md`, follow the steps in order
2. Each step tells you what to do, how long it takes, what you should see, and where to look when stuck
3. Principles and criteria live in `references/`

**Install location**

- Claude Code: `~/.claude/skills/claude-antiban-2026/`
- Qoder: `~/.qoder/skills/claude-antiban-2026/`

---

## Update 2026-12-08

- **2026.12.08.2 · tighter two-server setup**: no SOCKS listener on the relay; browsers use `ssh -N -f` with a `nologin` user `webjump` plus iptables UID redirects, and DNS also exits via the US. Key-only, no open SOCKS on the box; adds pitfalls for `ClearAllForwardings` swallowing `-D`, 1080/1081 being taken by Clash/mihomo, and empty Windows DACLs
- New **desktop/phone Clash setups**: Clash Verge Rev injects nodes via a profile script (`dialer-proxy`, TUN exclusions, DNS); CMFA has two profiles (Japan→US chain / KR SS) with adb import
- Phone acceptance: exit IP, all-US DNS, no WebRTC leaks, server-side source is the relay IP
- Pitfalls: same-named profiles both show "active", imports that are never activated, editing generated `clash-verge.yaml`
- **Choice**: use Shadowsocks (`-F=ss://…`) for all server-to-server / cross-border upstreams, never plaintext SOCKS5; do not run a SOCKS listener on the relay
- See `references/12-clash-desktop-and-phone.md` and `references/11-adspower-two-hop-relay.md` §5b

## Update 2026-12-07

- New **two-server chain (Phase 12)**: AdsPower connects to a relay server (Korea/Hong Kong/Japan) via **SSH**; the relay transparently forwards the dedicated account's traffic to the US exit, so **no local Clash is needed**
- DNS is also sent from the US via unbound `tcp-upstream`, avoiding "US IP but relay-country DNS"
- Acceptance: US exit IP, all-US DNS, no WebRTC candidates (disabled + `--disable-quic`), and the US server only sees the relay IP
- Pitfalls: AdsPower's own checker false failures, `ufw limit` silently dropping browser concurrency, plain SOCKS5 resets across borders, cloud firewall vs UFW being two layers
- See `references/11-adspower-two-hop-relay.md`

## Update 2026-11-24

- Multi-account quota rotation: two Pro accounts hand off automatically at 10–20% remaining
- **Weekly floor 13%**: an account with <=13% weekly quota left is unusable regardless of 5h; floor persisted
- 5h only selects which account to use (X=10–20 random)
- Floor hit switches immediately (dwell bypassed); waiting compares weekly reset +30–60 min against the other account's 5h reset +10–30 min
- New `scripts/quota-guard2-selftest.sh` (11 assertions)
- Resume sends "继续" only to unfinished sessions, sequentially, 5–10 s apart
- Restarts preserve the original `--model / --effort`
- See `references/10-quota-switching.md` and `scripts/quota-guard2.sh`

## Subscription log (2026-11-23)

**Around 10 PM on 2026-11-23, the expired Max account was renewed to Pro through Google Play.**

> Ignore the clock in the phone screenshot: the system time zone was switched to match the US.

<p>
  <a href="assets/proof/renewal-2026-11-23.png" target="_blank"><img src="assets/proof/renewal-2026-11-23.png" alt="Usage page after renewing to Pro via Google Play" width="620" /></a>
</p>

Screen recording of the whole flow (1 minute, Google Play payment through to Pro activation):

https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/immersive-subscribe.mp4

## Account status (updated 2026-12-16)

- **Active**: the delivered Pro account — alive **4 days 14 h** (first authorized 2026-12-11 18:43 → checked 12-16 09:26); my new Pro account — alive **3 days 10 h** (authorized 2026-12-12 22:42:31 → checked 12-16 09:37)
- **Stopped**: the old Max lapsed (not renewed); the old Pro was revoked on 2026-12-09 (subscription OAuth used as an API backend + datacenter IP + quota-maxing automation; no web chat before the ban — Claude Code 100% / Chats 0%; appeal filed)
- **Do not run automation**: don't use a subscription account as an API backend — no unattended `claude -p` loops, no maxing out quotas, no hopping between web / local / server environments

Full ban email + Chinese translation + details: <https://tokendock.online/evidence#status>

## Field evidence (2026-11-28 · outdated)

As of 2026-11-28, both accounts are healthy — neither was banned:

- **One Pro was upgraded to Max**; usage reset to 0%
- **The other Pro is still in use**, weekly quota at **99%**, account fine
- Neither the desktop nor the server path triggered enforcement

<p>
  <a href="assets/proof/max-upgraded.png" target="_blank"><img src="assets/proof/max-upgraded.png" alt="Usage after upgrading to Max" width="520" /></a>
  <a href="assets/proof/pro-week-99.png" target="_blank"><img src="assets/proof/pro-week-99.png" alt="The other Pro at 99% weekly" width="520" /></a>
</p>

Upgrade screen recording (audio removed, video untouched): release asset `upgrade-to-max-silent.mp4`.

<details><summary>Earlier record (2026-11-23)</summary>

- One **Pro** account went through a renewal (31% weekly; Claude Code 44%)
- The other account, originally **Max**, was not renewed and showed as **Free**

</details>

<p>
  <a href="assets/proof/pro-usage-v4.png" target="_blank"><img src="assets/proof/pro-usage-v4.png" alt="Pro account usage" width="520" /></a>
  <a href="assets/proof/max-to-free-v4.png" target="_blank"><img src="assets/proof/max-to-free-v4.png" alt="Max lapsed to Free" width="400" /></a>
</p>

> Name and organization ID are blurred; dates and plan status are untouched.

## Important update (2026-11)

Anthropic tightened risk control. Accounts topped up via **third-party resellers + iOS in-app purchase** now fail to credit noticeably more often; even when it works, the subscription is tied to someone else's payment chain, and a chargeback can kill both the subscription and the account.

Two relatively safe routes:

1. **Your own Visa / Mastercard + Google Play** — on a phone, set the Play payment region to Japan, bind your own card, install Claude from Google Play, then subscribe in-app
2. **Buy a ready-made account** — only ones whose email can be changed and rebound; change password and recovery email the next day after a full 24 hours

See `references/04-account-and-payment.md`.

---

## Integrity check

```bash
cd claude-antiban-2026
sha256sum -c MANIFEST.sha256
```

All `OK` means untouched. Any `FAILED` means the files were modified — re-download from [GitHub Releases](https://github.com/futureYYY/claude-antiban-skill/releases).

---

## Support the work

Making this skill took real effort. If it helps you, you're welcome to leave a tip — any amount, entirely voluntary.

<p>
  <img src="assets/qr/alipay.png" alt="Alipay" width="300" />
  <img src="assets/qr/wechat-pay.png" alt="WeChat Pay" width="300" />
</p>

---

## Contact & services

Add me on WeChat to talk about the full anti-ban chain. I also provide **paid** end-to-end setup and single-step delivery services.

WeChat ID: **future_qyf** (or scan below)

More notes and field records: https://tokendock.online/

<p><img src="assets/qr/wechat-friend.png" alt="WeChat QR" width="300" /></p>

---

## Boundaries

- This skill is **completely free and open source**. Tips are voluntary and do not constitute purchase of any service; one-on-one services are discussed separately.
- Prices mentioned in the docs are **market references** and fluctuate; services quoted separately.
- Users are responsible for complying with local laws and platform terms.

---

## License

MIT, see [LICENSE](LICENSE). Please credit the author when redistributing.
