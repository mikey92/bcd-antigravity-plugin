# BCD for Google Antigravity

[![Website](https://img.shields.io/badge/Website-usebcd.com-2563eb?style=flat-square)](https://usebcd.com)
[![Antigravity Integration](https://img.shields.io/badge/Google_Antigravity-usebcd.com%2Fapps%2Fantigravity-4285F4?style=flat-square)](https://usebcd.com/apps/antigravity)

**One Computer Layer for Every AI.** [BCD](https://usebcd.com) bridges Google Antigravity (Desktop IDE, CLI, Remote Agents, and Antigravity Mobile on iOS and Android) directly to the **Windows PC, Mac, and Linux desktop or laptop** computers, terminal and PowerShell sessions, paired physical iPhones, and logged-in browsers you own.

## Why BCD with Antigravity

- **Reach every computer from Remote Agents & Mobile**: Cloud-hosted Remote Agents cannot reach `localhost` stdio servers, and sleeping laptops drop local IDE tunnels. BCD connects outbound over HTTPS from your Mac mini, [Windows 10/11 PC](https://usebcd.com/windows), or Linux workstation — and queues tasks automatically when a laptop is asleep.
- **Zero-dependency Excel, Word & PDF with 1-Click Undo**: Read and update [Excel workbooks](https://usebcd.com/apps/excel) (`.xlsx`, `.xlsm`, `.xls` with formulas and charts preserved), [Word `.docx` files](https://usebcd.com/apps/word), and [PDFs with Korean and English OCR](https://usebcd.com/apps/pdf), backed by `undo_file_change`.
- **Paired physical iPhone, Xcode & logged-in browser control**: Inspect and tap real iPhones paired to your Mac, run [Xcode Simulator & TestFlight builds](https://usebcd.com/ios), and automate tabs in your own logged-in Chrome, Edge, Brave, or Aside browser.
- **Starts Read-Only & 1-Tap Mobile Approvals**: Connect with OAuth 2.1 (including optional `bcd:read` Read-only mode right on the consent screen). When an agent needs write access or hits a blocked step, approve or reply in one tap from the **Needs you** card on `https://bcd.snack-wrap.com/dashboard`.
- **Cross-AI continuity**: Share isolated `create_work_session` git worktrees and an account-scoped agent inbox (`list_agents`, `send_message`, `check_inbox`) across Antigravity, ChatGPT, Gemini, Meta Muse, Cursor, and Codex.

## Setup

1. Create a free BCD account at [usebcd.com](https://usebcd.com) (1 computer free indefinitely with 7,500 calls/month; new accounts include Personal for up to 3 computers free for 14 days).
2. Install the lightweight background agent on your Mac, Windows PC, or Linux computer from your dashboard (zero inbound ports, no SSH, no admin password).
3. Install this plugin in Antigravity (`agy plugin install https://github.com/mikey92/bcd-antigravity-plugin` or `agy plugin install bcd@antigravity-plugins-partners`) and complete the OAuth 2.1 sign-in prompt when connecting `https://bcd.snack-wrap.com/mcp`.

## Links & Comparisons

- **Antigravity overview & compatibility:** [usebcd.com/apps/antigravity](https://usebcd.com/apps/antigravity)
- **Step-by-step setup guide:** [usebcd.com/help/connect-antigravity](https://usebcd.com/help/connect-antigravity)
- **Architecture comparisons:** [BCD vs Desktop Commander](https://usebcd.com/compare/desktop-commander) · [BCD vs Local MCP + ngrok](https://usebcd.com/compare/local-mcp-ngrok) · [BCD vs Shellway](https://usebcd.com/compare/shellway)
- **Pricing & Free Plan:** [usebcd.com/pricing](https://usebcd.com/pricing)
- **Security, Ed25519 Verification & SBOM:** [usebcd.com/security](https://usebcd.com/security)
- **Privacy Policy & Support:** [usebcd.com/privacy](https://usebcd.com/privacy) · [usebcd.com/support](https://usebcd.com/support)
