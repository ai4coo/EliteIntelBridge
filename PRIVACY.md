# Privacy

Elite Intel Bridge is a small program that runs on your own computer. It has no account, no server of its own, no analytics and no crash reporting. **It does not send any information about you or your computer to the author or to anyone else.**

## What it does with requests

EliteIntel sends each request to the bridge on your own PC (at `127.0.0.1`, which only your PC can reach). The bridge passes the prompt to the AI command-line tool you chose (Claude Code, Codex CLI, Antigravity CLI or Grok CLI) and returns its answer to EliteIntel. That tool talks to its vendor (Anthropic, OpenAI, Google or xAI) under your own account and subscription, as it does when you use it yourself. What the vendor does with the prompt is covered by the vendor's own terms and privacy policy. The bridge adds no other network traffic.

## What it stores on your computer

Its settings and its log, in `%APPDATA%\EliteIntelBridge` (on Linux `~/.config/EliteIntelBridge`, on macOS `~/Library/Application Support/EliteIntelBridge`). The log (`bridge.log`) stays on your PC. "Detailed log" is on when the app is first installed. While it is on, the log holds the prompts EliteIntel sent and the replies it received, which can include what you said to EliteIntel in the game. Untick "Detailed log" in the window to stop that, and delete the folder to remove the settings and the log. The bridge never stores your sign-in for any AI tool; each tool keeps its own.

## What the AI tools store

The bridge asks each tool not to keep the conversation. Claude Code and Codex are run so that they save nothing. Antigravity and Grok have no such switch: each keeps its own copy of every conversation in its own folder on your PC, which includes what you said to EliteIntel. Use each tool's own commands to delete those (for example `grok sessions delete`).

## Updates and contact

Elite Intel Bridge does not check for updates by itself.

The window has links that open a page in your own browser, and only when you click them: "Get it" on an AI row opens that tool's download page, and the heart (Donate) opens a PayPal donate page. The bridge itself sends nothing to those pages.

Questions or problems: https://github.com/ai4coo/EliteIntelBridge/issues
