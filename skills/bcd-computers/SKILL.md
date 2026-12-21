---
name: bcd-computers
description: Operate the user's paired Mac, Windows, and Linux computers, physical iPhones, logged-in browsers, and zero-dependency Office/PDF documents through BCD.
---

# BCD Computer Layer

BCD connects local sessions, cloud remote agents, and mobile sessions to every Mac, Windows, and Linux computer (plus paired physical iPhones and Android devices) authorized on the user's BCD account (`https://usebcd.com`).

## Core Workflow

1. **Discover online computers first**: Call `list_devices` to inspect online computers, their `platform` (`darwin`, `win32`, `linux`), enabled permissions (`read`, `write`, `process`, `ui`, `clipboard`, `screen`), and any tools unavailable on a specific machine (`notOnThisComputer`). When multiple computers are online, pass the target name or ID as `deviceId`.
2. **Isolate concurrent work**: When running alongside other agents or chats on the same computer, call `create_work_session` once (set `gitWorktree: true` inside a Git repo when editing code) and pass its `workSessionId` on subsequent calls so file history, undo receipts, and background processes stay isolated.
3. **Prefer built-in zero-dependency Office & PDF tools**:
   - `read_file` reads text, images, Excel sheet ranges, Word `.docx` outlines/XML, and PDFs (with built-in Korean and English OCR).
   - `edit_spreadsheet` updates `.xlsx`, `.xlsm`, and `.xls` cells into a new file while preserving formulas, styles, merged cells, and charts.
   - `edit_docx` replaces text across Word formatting runs without breaking layout.
   - `write_pdf` generates or edits PDFs cleanly.
   - All structured file edits are tracked in the session journal and reversible via `undo_file_change`.
4. **Minimize round trips**: Read multiple files at once with `read_multiple_files`, chain shell steps in one `run_command` (`a && b` on macOS/Linux; `a; if ($?) { b }` in Windows PowerShell 5.1), or batch multi-step tool sequences with `run_script`.
5. **Cross-device & cross-AI handoffs**:
   - On macOS hosts with Xcode, inspect and drive paired physical iPhones (`iphone_list`, `iphone_snapshot`, `iphone_screenshot`, `iphone_action`) and iOS Simulators (`sim_list`, `sim_screenshot`, `sim_action`).
   - Coordinate across AI apps connected to the same BCD account using `list_agents`, `send_message`, and `check_inbox`. If a step requires human sign-off on mobile, report `list_agents` with `status: "blocked"` and a concise `doing` summary so the owner can approve in one tap from the BCD dashboard's **Needs you** card.
