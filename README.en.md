[![TokenDock · Claude Field Guide](assets/tokendock.svg)](https://tokendock.online/)

# Claude Anti-Ban Skill

[简体中文](README.md) · English　|　By [future](https://github.com/futureYYY/claude-antiban-skill)

[![Release v2026.12.22.2 · Field notes 2026.12.30 · MIT · Linux / macOS / Windows](assets/status.svg)](https://github.com/futureYYY/claude-antiban-skill/releases)

> **Partner offer · [AdsPower](https://www.adspower.net/share/IlXV6l)　|　10 browser environments for one week**
>
> [Register through the partner link →](https://www.adspower.net/share/IlXV6l) Then select **Free trial** in the lower-left corner of the desktop app to activate the weekly pass manually.
>
> The author uses AdsPower. Registrations through this link support the project. AdsPower sets the offer terms. You don't need to register to read the guide.

[Quick start](#start) · [Free vs. paid](#compare) · [Documentation](#docs) · [Field notes](#evidence) · [FAQ](#faq) · [Website](https://tokendock.online/) · [Community trial](https://tokendock.online/benefits/)

## Who is this for?

This guide is for Claude web and Claude Code users who want to understand where their tools run, read quota reports and troubleshoot account issues. It includes **19 steps, 11 reference guides and 13 scripts**. Basic terminal and SSH experience helps.

**No guide can guarantee that an account will stay active.** We document accounts that were left to expire or suspended alongside active ones. The free project provides documentation and tools, not a server, account or subscription.

## Claude management console preview

[![Operations overview — open the timeline](assets/orbit/orbit-overview.webp)](https://tokendock.online/ops#ops-overview)

**December 30, 2026 · 19:04–19:05 Beijing time**. The Claude management console is part of the managed service, not a feature installed by the free Skill.

<details>
<summary>See the account and quota views from the same session</summary>

[![Accounts](assets/orbit/orbit-accounts.webp)](https://tokendock.online/ops#ops-accounts)

[![Quota](assets/orbit/orbit-quota.webp)](https://tokendock.online/ops#ops-quota)

</details>

[Workspace demo](https://tokendock.online/claude-full-chain#sec-usage) · [Claude management console timeline](docs/claude-admin.md) · [All field notes](https://tokendock.online/evidence)

## What you can check

| Question | Where to start | What to compare |
| --- | --- | --- |
| Does my environment meet the requirements? | [Environment checks](references/01-server-and-ip.md) | Results and their limitations |
| Why is my connection behaving differently? | [Networking](references/02-chain-proxy-and-dns.md) · [Browser](references/03-browser-fingerprint.md) | DNS, network and client settings |
| What changed in my subscription? | [Billing](references/04-account-and-payment.md) · [Lessons learned](references/06-redlines-and-lessons.md) | Receipts, quotas and official notices |
| Where do commands run? | [Claude Code](references/05-claude-code-remote.md) | Local versus remote permissions |

<a id="start"></a>
## Quick start

1. [Download the latest ZIP](https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/claude-antiban-skill-latest.zip) or browse [all releases](https://github.com/futureYYY/claude-antiban-skill/releases).
2. Extract it into its own folder and verify the release manifest. Read [Getting started](00-START-HERE.md) and the [usage rules](AGENTS.md).
3. Pick a task and check each result against the guide. If the checksums don't match, stop and verify the source rather than replacing the manifest.

**Prompt for your local agent** (Qoder, Cursor, Codex or WorkBuddy)

```text
Read the guide at https://github.com/futureYYY/claude-antiban-skill. Verify the version and prerequisites, then list the checks relevant to my setup. Ask me before changing system settings or handling payments, verification or credentials.
```

<details>
<summary>Install paths, integrity checks and troubleshooting</summary>

- Claude Code: `~/.claude/skills/claude-antiban-2026/`
- Qoder: `~/.qoder/skills/claude-antiban-2026/`
- In the extracted release folder, run `sha256sum -c MANIFEST.sha256`. This checks consistency with the manifest, not the origin of the download. Documentation on the main branch may be newer than the release.
- Follow the [troubleshooting format](references/07-agent-protocol.md). Describe the step, the symptom, what you tried and the help you need. Remove credentials and personal details first.

</details>

<a id="compare"></a>
## Free vs. paid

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
| Monitoring | Self-check scripts | **Claude management console**: survival, quota, nodes, link latency |
| Manual | `SKILL.md` / `references/` | Client manual (no technical detail) |
| Warranty | None | **30 days**: replacement account, or pro-rata refund |
| Timeline | Your own pace | **10 days** (fastest, excluding queue): 3 days of stable use on our side before delivery + 7 days of client trial; final acceptance if still unbanned |

<details>
<summary>Permissions, warranty conditions and refund formula</summary>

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

</details>

> **The community trial is separate.** Check the [trial page](https://tokendock.online/benefits/) for invitation rules, expiration and permissions. The trial's all-drive access differs from project-scoped access in a standard delivery.

<a id="evidence"></a>
## Field notes

**Four accounts observed through December 30, 2026:** two active Pro accounts, one Max account that was not renewed, and one suspended Pro account. The dashboard's 100% refers only to the two accounts managed at that moment. It does not represent all four accounts or predict future outcomes.

- **Active**: us9929 test account (Pro) — alive **19 days** (first authorized 2026-12-11 18:43:32); us4837 own account (Pro) — alive **17 d 20 h** (first authorized 2026-12-12 22:23:37). Both accounts are reported healthy, anomalies 0.
- **Stopped**: the old Max lapsed (not renewed); the old Pro was revoked on 2026-12-09 (subscription OAuth used as an API backend + datacenter IP + quota-maxing automation; no web chat before the ban — Claude Code 100% / Chats 0%; appeal filed, decision upheld)
- **Do not run automation**: don't use a subscription account as an API backend — no unattended `claude -p` loops, no maxing out quotas, no hopping between web / local / server environments

Full ban email + Chinese translation + details: <https://tokendock.online/evidence#status>

<details>
<summary>December timeline and usage snapshots</summary>

- **2026-12-30 19:04–19:05 · one snapshot**: 2 managed accounts, 100% survival (19 d / 17 d 20 h); 0 five-hour alarms, 0 weekly alarms (us4837 weekly 24%, us9929 weekly 98%); Claude survival 100% (2/2), token usage 622.93M (+117.3%).
- **2026-12-25 20:12–20:14**: 2 managed accounts, 100% survival, token usage 121.45M.
- **2026-12-21**: first public Claude management console screenshots, 3 nodes online.
- **2026-12-16**: evidence page updated, two Pro accounts active.
- **2026-12-11 → 12-12**: first authorization of both accounts.

Full timeline and screenshots: [docs/claude-admin.md](docs/claude-admin.md)

</details>

<details>
<summary>Archive · November renewal, upgrade recordings and historical usage</summary>

### Subscription log (2026-11-23)

**Around 10 PM on 2026-11-23, the expired Max account was renewed to Pro through Google Play.**

> Ignore the clock in the phone screenshot: the system time zone was switched to match the US.

<p>
  <a href="assets/proof/renewal-2026-11-23.png" target="_blank"><img src="assets/proof/renewal-2026-11-23.png" alt="Usage page after renewing to Pro via Google Play" width="620" /></a>
</p>

Screen recording of the whole flow (1 minute, Google Play payment through to Pro activation):

<https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/immersive-subscribe.mp4>

### Account status (updated 2026-12-30)

- **Active**: us9929 test account (Pro) — alive **19 days** (first authorized 2026-12-11 18:43:32); us4837 own account (Pro) — alive **17 d 20 h** (first authorized 2026-12-12 22:23:37). Both accounts are reported healthy, anomalies 0.
- **Stopped**: the old Max lapsed (not renewed); the old Pro was revoked on 2026-12-09 (subscription OAuth used as an API backend + datacenter IP + quota-maxing automation; no web chat before the ban — Claude Code 100% / Chats 0%; appeal filed, decision upheld)
- **Do not run automation**: don't use a subscription account as an API backend — no unattended `claude -p` loops, no maxing out quotas, no hopping between web / local / server environments

Full ban email + Chinese translation + details: <https://tokendock.online/evidence#status>

### Field evidence (2026-11-28 · outdated)

As of 2026-11-28, both accounts are healthy — neither was banned:

- **One Pro was upgraded to Max**; usage reset to 0%
- **The other Pro is still in use**, weekly quota at **99%**, account fine
- Neither the desktop nor the server path triggered enforcement

<p>
  <a href="assets/proof/max-upgraded.png" target="_blank"><img src="assets/proof/max-upgraded.png" alt="Usage after upgrading to Max" width="520" /></a>
  <a href="assets/proof/pro-week-99.png" target="_blank"><img src="assets/proof/pro-week-99.png" alt="The other Pro at 99% weekly" width="520" /></a>
</p>

Upgrade screen recording (audio removed, video untouched): release asset [upgrade-to-max-silent.mp4](https://github.com/futureYYY/claude-antiban-skill/releases/latest/download/upgrade-to-max-silent.mp4).

<details><summary>Earlier record (2026-11-23)</summary>

- One **Pro** account went through a renewal (31% weekly; Claude Code 44%)
- The other account, originally **Max**, was not renewed and showed as **Free**

</details>

<p>
  <a href="assets/proof/pro-usage-v4.png" target="_blank"><img src="assets/proof/pro-usage-v4.png" alt="Pro account usage" width="520" /></a>
  <a href="assets/proof/max-to-free-v4.png" target="_blank"><img src="assets/proof/max-to-free-v4.png" alt="Max lapsed to Free" width="400" /></a>
</p>

> Name and organization ID are blurred; dates and plan status are untouched.

</details>

<a id="docs"></a>
## Documentation

[Main guide](SKILL.md) · [19-step walkthrough](00-START-HERE.md) · [Agent rules](AGENTS.md) · [All references](references/) · [Related project: Claude environment checks](https://github.com/futureYYY/claude-env-check)

| Topic | Original documents |
| --- | --- |
| Server and network | [01 · Server and IP](references/01-server-and-ip.md) · [02 · Network and DNS](references/02-chain-proxy-and-dns.md) |
| Client and billing | [03 · Browser environment](references/03-browser-fingerprint.md) · [04 · Accounts and payment](references/04-account-and-payment.md) |
| Workspace and support | [05 · Remote workspace](references/05-claude-code-remote.md) · [06 · Usage limits](references/06-redlines-and-lessons.md) · [07 · Agent reports](references/07-agent-protocol.md) |
| Optional reading | [09 · Mobile](references/09-mobile.md) · [10 · Quotas](references/10-quota-switching.md) · [11 · Network topology](references/11-adspower-two-hop-relay.md) · [12 · Desktop and mobile](references/12-clash-desktop-and-phone.md) |

<details>
<summary>Original file and script index</summary>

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
└── MANIFEST.sha256                 Integrity manifest
```

</details>

## Release notes

The three most recent releases were published on December 22, 2026. The December 30 dashboard snapshots are a documentation update, not a new bundle.

- [v2026.12.22.2](https://github.com/futureYYY/claude-antiban-skill/releases/tag/v2026.12.22.2) · Aligned server terminology and website metadata.
- [v2026.12.22.1](https://github.com/futureYYY/claude-antiban-skill/releases/tag/v2026.12.22.1) · Clarified the dedicated machine, environment and account per client.
- [v2026.12.22](https://github.com/futureYYY/claude-antiban-skill/releases/tag/v2026.12.22) · Documented a minimum ten-day delivery period, excluding the queue.

[All releases](https://github.com/futureYYY/claude-antiban-skill/releases) · [Documentation history](https://github.com/futureYYY/claude-antiban-skill/commits/main/)

<a id="faq"></a>
## FAQ

<details><summary>Does passing the checks guarantee continued access?</summary>

No. A check describes the environment at a particular time. Platform rules can change. The field notes include a suspension and its unsuccessful appeal.

</details>

<details><summary>Are AdsPower and paid services required?</summary>

No. The guide is free. The partner offer is optional and is not a Claude Pro subscription.

</details>

<details><summary>Can the free edition change files on my computer?</summary>

Claude Code runs on a server in the free setup. A workspace with local file access requires separate authorization. Check the scope and how to disable it before granting access.

</details>

<details><summary>How do I read the five-hour and weekly quotas?</summary>

They are independent windows. Check the sample time, remaining percentage and reset time for each. The screenshots are historical, not a live quota feed.

</details>

## Support the project

[Star the repository](https://github.com/futureYYY/claude-antiban-skill) or [open an issue](https://github.com/futureYYY/claude-antiban-skill/issues). For documentation changes, include the location, problem, suggested revision and how to verify it. Never include credentials.

[Website](https://tokendock.online/) · [Contact](https://tokendock.online/contact) · WeChat `future_qyf` · [MIT license](LICENSE)

<details>
<summary>Partner offer · Original AdsPower poster</summary>

[![AdsPower partner offer: 10 environments for one week](assets/partner/adspower-reward.jpg)](https://www.adspower.net/share/IlXV6l)

</details>

<details>
<summary>Contact the author and leave a voluntary tip</summary>

### Support the work

Making this skill took real effort. If it helps you, you're welcome to leave a tip — any amount, entirely voluntary.

<p>
  <img src="assets/qr/alipay.png" alt="Alipay" width="300" />
  <img src="assets/qr/wechat-pay.png" alt="WeChat Pay" width="300" />
</p>

---

### Contact & services

Add me on WeChat to talk about the full anti-ban chain. I also provide **paid** end-to-end setup and single-step delivery services.

WeChat ID: **future_qyf** (or scan below)

More notes and field records: https://tokendock.online/

<p><img src="assets/qr/wechat-friend.png" alt="WeChat QR" width="300" /></p>

</details>

## Boundaries and license

- This skill is **completely free and open source**. Tips are voluntary and do not constitute purchase of any service; one-on-one services are discussed separately.
- Prices mentioned in the docs are **market references** and fluctuate; services quoted separately.
- Users are responsible for complying with local laws and platform terms.

---

### License

MIT, see [LICENSE](LICENSE). Please credit the author when redistributing.
