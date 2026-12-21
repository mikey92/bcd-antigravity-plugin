# BCD for Google Antigravity

**One Computer Layer for Every AI.** BCD bridges Google Antigravity (Desktop IDE, CLI, Remote Agents, and Antigravity Mobile on iOS and Android) directly to the Mac, Windows, and Linux computers, paired physical iPhones, and logged-in browsers you own.

## Why BCD with Antigravity

- **Reach every computer from Remote Agents & Mobile**: Cloud-hosted Remote Agents cannot reach `localhost` stdio servers, and sleeping laptops drop local IDE tunnels. BCD connects outbound over HTTPS from your Mac mini, Windows desktop, or Linux workstation—and queues tasks automatically when a laptop is asleep.
- **Zero-dependency Office & PDF with Undo**: Read and update Excel workbooks (`.xlsx`, `.xlsm`, `.xls` with formulas and charts preserved), Word `.docx` files, and PDFs (with Korean and English OCR), backed by `undo_file_change`.
- **Paired physical iPhone & logged-in browser control**: Inspect and tap real iPhones paired to your Mac, run Xcode Simulator builds, and automate tabs in your own logged-in Chrome, Edge, Brave, or Aside browser.
- **Starts Read-Only & 1-Tap Mobile Approvals**: Connect with OAuth 2.1 (including optional `bcd:read` Read-only mode right on the consent screen). When an agent needs write access or hits a blocked step, approve or reply in one tap from the **Needs you** card on `https://usebcd.com/dashboard`.
- **Cross-AI continuity**: Share isolated `create_work_session` git worktrees and an encrypted account-scoped agent inbox (`list_agents`, `send_message`, `check_inbox`) across Antigravity, ChatGPT, Gemini, Meta Muse, Cursor, and Codex.

## Setup

1. Create a free BCD account at [usebcd.com](https://usebcd.com) (1 computer free with 7,500 calls/month; new accounts include Personal for up to 3 computers free for 14 days).
2. Install the lightweight background agent on your Mac, Windows, or Linux computer from your dashboard (no inbound ports, no SSH, no admin password).
3. Install this plugin in Antigravity (`agy plugin install https://github.com/mikey92/bcd-antigravity-plugin` or `agy plugin install bcd@antigravity-plugins-partners`) and complete the OAuth 2.1 sign-in prompt when connecting `https://bcd.snack-wrap.com/mcp`.

## Links

- Setup guide: [usebcd.com/help/connect-antigravity](https://usebcd.com/help/connect-antigravity)
- Security & permissions: [usebcd.com/security](https://usebcd.com/security)
- Privacy policy: [usebcd.com/privacy](https://usebcd.com/privacy)
- Support: [usebcd.com/support](https://usebcd.com/support)
