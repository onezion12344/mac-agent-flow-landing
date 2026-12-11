<div align="center">

<img src="assets/app-icon.png" width="104" alt="Mac Agent Flow app icon">

# 🖥️ Mac Agent Flow

**Close the lid. Agents keep working.**

A native macOS menu-bar app that keeps your Mac awake with the lid closed —
and shows what every app and agent is doing to its memory, heat and cores.

`macOS 14+` · `Swift 6` · `SwiftUI + AppKit` · `Liquid Glass` · `Beta`

Current beta: **build 315**.

[🌐 Website](https://onezion12344.github.io/mac-agent-flow-landing/) ·
[⬇️ Download](https://github.com/onezion12344/mac-agent-flow-landing/releases/download/v3.0.0-beta/MacAgentFlow-3.0.0.dmg) ·
[🇨🇳 China mirror](https://dl.onezion.top/MacAgentFlow-3.0.0.dmg) ·
[📦 Releases](https://github.com/onezion12344/mac-agent-flow-landing/releases) ·
[💬 Issues](https://github.com/onezion12344/mac-agent-flow-landing/issues)

</div>

![Mac Agent Flow running on macOS](assets/app-screenshot.png)

## ✨ What it does

| | |
|---|---|
| 🌙 **Lid-closed keep-awake** | Sleep stays disabled with the lid shut. Timer, forever mode, or a 2% battery safety release. |
| 🤖 **Agent-aware workload** | Per-app and per-session **Eco / Full / Auto / Default** scheduling. A declaration, a wake lease and a decision log — built for Claude Code, Codex and other agents. |
| 🧠 **Status companion** | A cute Mac companion, a composite energy score, live heat and per-core load. Measured with libproc, not guessed. |
| 🎯 **Focus modes** | **Hide**, **Block** (with a challenge) and **Vault** — no Accessibility or Screen Recording permission needed. |
| 🧹 **Disk & sleep blockers** | Read-only cache scan; only rebuildable caches can be deleted. See which process holds a sleep assertion and stop the stoppable ones. |
| 🔌 **MCP control surface** | Agents can declare workload, inspect leases, freeze/thaw app trees, and ask for file paths from the clipboard or Finder. |
| 🎨 **Appearance & language** | Light, dark or system appearance for the whole app; Auto/Dark/Light app icon; English, Simplified and Traditional Chinese switch instantly; quick appearance/language controls in the sidebar; pin on every page. |
| 🪟 **Liquid Glass UI** | A SwiftUI glass titlebar strip with the standard macOS traffic lights on macOS 26+, and a material fallback for macOS 14–15. |

## 🚀 Install

1. Download the DMG: [GitHub](https://github.com/onezion12344/mac-agent-flow-landing/releases/download/v3.0.0-beta/MacAgentFlow-3.0.0.dmg) · [China mirror](https://dl.onezion.top/MacAgentFlow-3.0.0.dmg)
2. Open it and drag **Mac Agent Flow** into **Applications**.
3. The beta is **ad-hoc signed**; macOS will show a one-time Gatekeeper warning. Right-click the app → **Open**, or use **System Settings → Privacy & Security → Open Anyway**. A Developer ID/notarized build is planned.
4. Start the **3-month Pro trial** — no card, no account.

## 💳 Pricing

| Tier | USD | CNY |
|---|---|---|
| Lifetime | $9 | ¥58 |
| Updates Pack | $18 | ¥128 |
| Monthly (card only, auto-renew) | $1.29/mo | ¥9/mo |
| 30-day pass (one-time) | — | ¥12 |

CNY one-time licences support **WeChat Pay / Alipay / card**; the monthly subscription is card-only. Prices are also on the [website](https://onezion12344.github.io/mac-agent-flow-landing/#pricing).

## 🤖 Agents

The app exposes a local MCP server (`bun run mcp/server.ts`) and a same-uid control socket. A few of the tools:

- `mca_declare_workload` / `mca_declare_self` — declare a task, a wake lease and a state
- `mca_lease_status` / `mca_decisions_list` — why the Mac is awake, and the decision history
- `mca_freeze_app` / `mca_unfreeze_app` / `mca_kill_app` — whole process-tree control
- `mca_clipboard_files` / `mca_pick_files` / `mca_copy_file_paths` — file paths from the clipboard or the Finder picker
- `mca_capabilities` / `mca_control` — discover and call the rest of the surface

Manual per-app rules always win over an agent declaration. Orca/Magpie integration notes live in the private source.

## 🔒 Privacy

- No analytics, telemetry, crash reporting or advertising SDK.
- Settings, rules, licence and frozen-app recovery stay on the Mac.
- The app works offline; activation is verified with an embedded Ed25519 public key.
- The only network calls are optional feedback, optional licence metadata refresh and the Sparkle update check.

Read the [privacy policy](https://onezion12344.github.io/mac-agent-flow-landing/privacy.html).

## 🧩 Source & licence

The application source is **private**. This public repository contains the consumer site, the signed Sparkle `appcast.xml`, the releases and the public issue tracker — no source code.

The app is licensed under the **EULA** distributed with the release:
[read the EULA](https://github.com/onezion12344/mac-agent-flow-landing/releases/download/v3.0.0-beta/EULA.md).

## 💬 Feedback

- 🐞 **Bug reports** → [public issues](https://github.com/onezion12344/mac-agent-flow-landing/issues). The in-app report can open one for you; your email is never published.
- 💡 **Ideas / praise** → in-app feedback (private) or email.
- ☕ **Tip** → [tip page](https://onezion12344.github.io/mac-agent-flow-landing/tip.html).

<div align="center"><sub>Built by OneZion · Made for people who run agents overnight.</sub></div>
