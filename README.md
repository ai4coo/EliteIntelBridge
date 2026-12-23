# Elite Intel Bridge

Elite Intel Bridge lets the game companion [EliteIntel](https://github.com/SudoKrondor/EliteIntel) use the AI subscription you already have. It is a small app that runs next to EliteIntel on your computer. EliteIntel sends it each question, and the bridge has it answered by an AI command-line tool that is installed and signed in on the same computer: Claude Code, Codex CLI, Antigravity CLI (Gemini) or Grok CLI. No API key is needed: the requests count against your subscription, like your own use of the tool.

![The Connect tab of Elite Intel Bridge](docs/images/connect-tab.png)

## Before you use it

- **Check your subscription's terms.** Elite Intel Bridge drives a consumer AI subscription from another app. Each provider (Anthropic, OpenAI, Google, xAI) has its own terms on that, and some do not allow it. The account at risk is yours, so read the terms of the subscription you plan to use first.
- **Problems with the bridge come to us, not to the EliteIntel team.** When EliteIntel misbehaves while it is connected to the bridge, report it at https://github.com/ai4coo/EliteIntelBridge/issues and say that the bridge was the AI. The EliteIntel developers support EliteIntel, and cannot find faults in the bridge.

## Quick start

You need three things:

- A computer with Windows 10 or 11 (64-bit), or Linux (64-bit Intel or AMD, Ubuntu 24.04 or a system as new). There is a Mac build too, but EliteIntel itself has no Mac version, so it is of use only once there is something on the Mac to talk to it.
- [EliteIntel](https://github.com/SudoKrondor/EliteIntel), installed and working.
- One AI subscription from the list in step 1. One is enough.

The five steps below take about ten minutes.

### Step 1: Install one AI tool and sign in

The bridge does not talk to the AI itself. It uses the AI's command-line tool, a small program without a window that the AI's maker gives to subscribers. The desktop app or the web page of the same AI is not enough: you need the command-line tool, signed in once.

To type the commands below you need a command window:

- **Windows:** press the Start button, type `PowerShell` and press Enter.
- **Linux:** open the Terminal app.
- **macOS:** open Terminal (in Applications, Utilities).

Pick the tool for the subscription you have, copy its install command into the command window and press Enter. When it is done, **close the command window and open a new one**, so the new tool is found. Then type the tool's name and press Enter. The first start opens your browser: sign in there with the account that has your subscription. Back in the command window the tool may ask a few first-start questions (colors, whether to trust the folder); answer them. When it waits for your input, you are signed in and can close the window.

The commands are the tool makers' own, current when this was written. If one fails, use the tool's page, which always has the current way.

**Claude Code** (Claude Pro, Max, Team or Enterprise). This is the one we suggest: it answers fastest, and it is the tool the bridge can strip down the most. Page: https://claude.com/product/claude-code

Windows:

```
irm https://claude.ai/install.ps1 | iex
```

Linux or macOS:

```
curl -fsSL https://claude.ai/install.sh | bash
```

Then start it once and choose the sign-in with your Claude subscription (not the Console or API one):

```
claude
```

**Codex CLI** (ChatGPT Plus, Pro, Business, Edu or Enterprise). Page: https://developers.openai.com/codex/cli

Windows:

```
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

Linux or macOS:

```
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

Then start it once and choose **Sign in with ChatGPT** (not an API key: the bridge refuses to use a key):

```
codex
```

**Antigravity CLI** for Gemini (a Google account; your Google AI plan sets how much you can use it). Page: https://antigravity.google/download

Windows:

```
irm https://antigravity.google/cli/install.ps1 | iex
```

Linux or macOS:

```
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Then start it once and choose **Continue with Google**:

```
agy
```

**Grok CLI** (a Grok subscription that includes Grok Build; xAI's page says which ones do). Page: https://docs.x.ai/build/overview

Windows:

```
irm https://x.ai/cli/unified/install.ps1 | iex
```

Linux or macOS:

```
curl -fsSL https://x.ai/cli/unified/install.sh | bash
```

Then start it once to sign in:

```
grok
```

### Step 2: Install Elite Intel Bridge

Open the [Releases page](https://github.com/ai4coo/EliteIntelBridge/releases) and take the newest one. `SHA256SUMS` on that page lists the checksum of each file; [CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md) says how to check a download with it.

**Windows**

1. Download `EliteIntelBridge-Setup-<version>-win-x64-msi.zip` and unzip it (right-click, **Extract All**).
2. Double-click the `.msi` inside. Windows may warn about an unknown publisher: in the blue "Windows protected your PC" box choose **More info**, then **Run anyway**, and answer **Yes** when Windows asks whether the app may make changes.
3. Click through Setup. It installs for all users in `C:\Program Files\Elite Intel Bridge` and adds Start menu and desktop shortcuts. Keep "Run after install?" ticked to open the app right away.

To remove it later, use Settings > Apps > Installed apps > Elite Intel Bridge > Uninstall.

**Linux (Ubuntu 24.04 or newer, or a Debian-based system as new)**

Download `eliteintelbridge_<version>_amd64.deb`, open a terminal in the folder it was saved to and run (with the real file name):

```
sudo apt install ./eliteintelbridge_<version>_amd64.deb
```

apt also installs the few system libraries the window needs. Start "Elite Intel Bridge" from the applications menu, or type `eliteintelbridge` in a terminal. Remove it with `sudo apt remove eliteintelbridge`.

**macOS (Apple Silicon, macOS 11 or newer)**

Download `EliteIntelBridge-<version>-macos-arm64.dmg`, open it and drag "Elite Intel Bridge" to Applications. A release is signed with an Apple Developer ID and notarized by Apple, so it opens like any other downloaded app. A prerelease can be without that, and macOS then refuses it on the first start: try to open it once, then allow it under System Settings > Privacy & Security > **Open Anyway**. See [CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md).

### Step 3: Start the bridge and pick your AI

Start Elite Intel Bridge. Under its name a green dot and "Listening on 127.0.0.1:18434" say that it is ready for EliteIntel.

1. Click the **AI** tab. Each of the four tools has a row. The tool you set up in step 1 should say **Ready** in green (Antigravity's row is named Gemini). "Found, sign-in not checked" is fine too: once you choose the tool it says "Found, press Test to check sign-in", and the test in point 4 checks the sign-in.
2. Click the round button in front of that tool's name to choose it.
3. Leave **Model** and **Effort** as they are. The starting choices are the light, fast ones, which suit the short questions of a game companion (Grok has no small model, so it starts with its standard one).
4. Press **Test**. After a moment a green line says that the AI answered "OK 7421". The whole chain works.

![The AI tab of Elite Intel Bridge](docs/images/ai-tab.png)

In this picture only Claude Code is set up (Grok is installed but not signed in, and its model was typed in by hand, which you do not need to do). The rows of the other tools say what is missing, and "Get it" opens the page to get that tool from.

If the row says "Not found" or "Not signed in", or the test fails, see Troubleshooting below.

### Step 4: Connect EliteIntel

1. In the bridge, click the **Connect** tab. It shows two lines, each with a **Copy** button: the address and the model name.
2. In EliteIntel, open the **AI Services** tab and find the **LM Studio Setup** column.
3. Press **Copy** beside "Address for EliteIntel" in the bridge and paste it into the **Address** box in EliteIntel. It reads `http://127.0.0.1:18434/v1/chat/completions` unless you changed the port.
4. Press **Copy** beside "Model name for EliteIntel" and paste it into the **Model** box in EliteIntel. It looks like `eibridge/claude-haiku`.
5. Save in EliteIntel.

The first time EliteIntel starts with the bridge, it says once that you are connected through a bridge to another AI model. That is expected. An older EliteIntel version warns at every start that the model is unsupported instead; it still uses the bridge.

### Step 5: Play

Leave the bridge running while you play; you can minimize it. Every request EliteIntel sends shows up in the **Activity** list on the Connect tab, with the time the answer took.

Two things to remember:

- **The bridge must be running whenever EliteIntel asks the AI.** Start it before you play.
- **When you pick another AI or model in the bridge, the model name changes.** Copy the new name into EliteIntel again, as in step 4.

## Troubleshooting

**The row of my tool says "Not found".**
The bridge could not find the command-line tool. Check that step 1 really finished: open a new command window, type the tool's name with `--version` (for example `claude --version`) and press Enter. If that gives an error, install the tool again. If it prints a version, press **Refresh** on the AI tab (the bridge also looks again by itself every 30 seconds: at the chosen AI always, at the other three while the AI tab is open). The desktop app of an AI does not count. If it still says "Not found", open `bridge.log` (Settings, **Open log folder**): it lists every folder that was searched.

**The row says "Not signed in", or the test says the sign-in has expired or is missing.**
A sign-in does not last forever, so this can also happen to a tool that worked before. Open a command window, run the tool's sign-in command and finish the sign-in in the browser:

| Tool | Sign-in command |
|---|---|
| Claude Code | `claude auth login` |
| Codex CLI | `codex login` |
| Antigravity CLI (Gemini) | `agy login` |
| Grok CLI | `grok login` |

Then press **Test** in the bridge. The bridge can stay open while you sign in. (One exception: if you gave Claude Code its sign-in as a token in the variable `CLAUDE_CODE_OAUTH_TOKEN`, the test tells you to renew that token with `claude setup-token`, and the bridge must be closed and opened again to see the new one.) When the test finds the problem, it shows the command with a **Copy** button beside it. Hover over the status in the bridge to read what it found. For Codex, only a sign-in with ChatGPT counts, not one with an API key or an Amazon Bedrock key: type `codex logout`, then `codex login`, and choose the ChatGPT sign-in.

**The Codex test, or the text when you hover over the status of the Codex row, says that the sign-in is in the system keyring.**
Codex can keep its sign-in in a document in its own folder or in the password store of your system (the keyring). The bridge can use only the first. Open `config.toml` in Codex's folder (`.codex` in your home folder), change the line that starts with `cli_auth_credentials_store` to `cli_auth_credentials_store = "file"`, save it, and run `codex login` again. Then press **Test**. The bridge never changes Codex's settings itself.

**The row says "Found, sign-in not checked" or "Found, press Test to check sign-in".**
The sign-in of this tool is kept where the bridge cannot read it. Choose the tool and press **Test**: when the test passes, you are signed in.

**Test fails, or takes until the time limit.**
Start the tool yourself in a command window and ask it something short. If it does not answer there either, the fault is with the tool or the subscription (signed out, a usage limit reached, no internet). If it answers there but not through the bridge, raise the **Time limit** under Settings (it goes up to 45 seconds) and try again, then look at `bridge.log`.

**Red text "Not listening" under the app's name.**
Another program uses the port. Open **Settings** (the button with the sliders, top right), type another port, for example `18435`, and press Enter. The address on the Connect tab changes with it, so paste the new address into EliteIntel.

**EliteIntel says the AI did not answer, and the Activity list stays empty.**
EliteIntel is not reaching the bridge. Check that the bridge is open and shows "Listening", and that the address in EliteIntel is exactly the one on the Connect tab. It must start with `http://127.0.0.1` or `http://localhost`.

**The Activity list shows requests, but they are counted as Problems.**
The bridge got the request and the AI tool did not give a usable answer. Press **Test** to see whether the tool works at all. A common cause is the usage limit of the subscription: requests then fail until the limit resets. Another is a sign-in that has expired: the test then shows the command that renews it. Hover over a line in the Activity list to read all of it. With "Detailed log" ticked under Settings (it is from the start), `bridge.log` has the tool's own message for each failed request.

**EliteIntel warns that the model is unsupported.**
That comes from an older EliteIntel version, and it still uses the bridge. A current EliteIntel knows model names that start with `eibridge/` and only says once that you are connected through a bridge, so updating EliteIntel ends the warning.

**EliteIntel stopped answering after I changed the AI or the model in the bridge.**
The model name changed. Copy it from the Connect tab into EliteIntel again.

**Answers take several seconds.**
Claude Code is the fastest, because the bridge keeps a copy of it waiting. The other tools are started for each request. Keep Effort on `low` and the model on the small one the bridge starts with.

**Orange text about an API key.**
The bridge found a setting on your computer that would switch the tool from your subscription to an API key. The text names it. In most cases it also says that the bridge removes the setting for the tool it starts, so your subscription is used and nothing needs doing. The one case that needs you is not orange: when Claude Code's own settings name an API key helper, the text that appears when you hover over the status of the Claude row says so. The bridge cannot switch that off, so take it out of Claude Code's settings.

**On a Mac: the app "cannot be opened" or "could not be verified".**
That is normal for a prerelease, which can be without an Apple Developer ID signature (see step 2): allow the app under System Settings > Privacy & Security > **Open Anyway**. A release is signed and should open without that. If macOS refuses a release, do not allow it: download the file again and compare its SHA256 with the one in `SHA256SUMS` on the release page.

**On Linux: apt says a dependency on libc6 cannot be met.**
The package needs Ubuntu 24.04 or a system as new.

**Reporting a problem.**
Say which AI tool and version of the bridge you use (Settings shows the version), and add the lines of `bridge.log` from the time it happened. With "Detailed log" ticked the log holds the game prompts and the replies, so look through it before you share it.

## Updating

Install the newer version over the old one in the same way as in step 2. Your settings are kept. The AI tools update themselves or have their own update command; the bridge picks up the new version of a tool by itself.

The rest of this page is reference: how the app works in detail and its limits.

## How the bridge finds the AI tools

When a tool is missing, its row in the window says "Not found", and for the chosen AI the row also shows the page to get it from; "Get it" on any row opens that page. The window checks the chosen AI again every 30 seconds, and the other three while the AI tab is open, and a row turns to "Ready" once its tool is installed and signed in. **Refresh** checks all four at once.

The bridge looks for each tool on the PATH it was started with, then on the saved user PATH of the Windows account it runs as (an app opened by Setup does not get that one by itself), then in the folders the tools' installers use. Where an installer leaves a linked folder (Codex does), the bridge follows the links itself at every start of the tool, so an update of the tool is picked up. When a tool that is on your PC still shows "Not found", `bridge.log` lists every folder that was searched and what was seen there.

On Linux and macOS an app started from the desktop or the Finder does not get the PATH a terminal has. So besides its own PATH the bridge looks in the folders tools are usually installed to: `~/.local/bin`, `~/.npm-global/bin`, `~/bin`, the tools' own folders (`~/.codex`, `~/.grok`), Homebrew (`/opt/homebrew/bin`, `/usr/local/bin`, `/home/linuxbrew/.linuxbrew/bin`), MacPorts (`/opt/local/bin`), `/snap/bin`, and the Node version managers (nvm and fnm, newest Node version first; Volta and mise; not asdf, whose stand-ins need `asdf` itself on the PATH). A tool installed with npm starts `node` by name, so the bridge puts the tool's own folder on the PATH it starts the tool with: first when `node` sits in that folder (as a terminal set up by nvm or Homebrew has it), else last. A tool somewhere else can be named with its full path as `a_program` in `settings.json` (the log says where).

## The window

At the top are the app's name, its version, build number and commit, and under them the server's state. Below is a row of tabs: **Connect** and **AI** at the left, and at the right end two square buttons, a heart (**Donate**, opens the donate page in your browser) and **Settings**. Press **Settings** again to go back to the tab you were on.

- **AI** tab: choose which tool answers (Claude Code, Codex, Gemini or Grok) and see whether each one is installed and signed in. Each tool has a **Model** and an **Effort** list. The bridge starts with the light, fast choices, because the game companion's questions are simple and you wait on every answer: effort `low` for every AI, model `haiku` for Claude, `gpt-6-luna` for Codex and `gemini-4-hydrogen-low` for Gemini. Grok has no small model, so it starts with its standard `grok-4.7` (its fast variant is the same model counted at twice the rate). **Default** leaves the choice to the tool. When the bridge opens, it asks each installed tool that can list its models (Codex, Antigravity, Grok) for them, all at the same time and in the background, and fills the lists with what the tool says; for Codex the Effort list then shows the efforts of the chosen model. The model the bridge starts an AI with stays on its list also when the installed tool does not name it: it is then marked "(not on the tool's list)", and a line under the row says what to do: update the tool and press **Refresh** (which asks the tools for their lists again), or pick another model. `bridge.log` has the names each tool listed. The bridge answers requests right away meanwhile. A tool that gives no list within 10 seconds keeps the lists that were current when this version was made, and is asked again every half minute while the bridge is open; `bridge.log` says so. Claude Code has no command that lists models, so its list is always the built-in one (`haiku`, `sonnet`, `opus`: each is its newest model of that kind). For anything that is not on a list pick **Custom...** and type the name. What you pick is passed to the tool as it is, and Test shows whether the tool takes it. Antigravity's model names end with their effort (`gemini-4-neon-low`), so with such a model there is no separate Effort choice.
- **Connect** tab (the one the window opens with): the address to copy into EliteIntel and the model name to enter there, the **Test** button and the **Activity** list.
- **Settings**: the port, the time limit for one answer, the detailed-log switch, **Open log folder**, and **Quit when EliteIntel quits**. With that box ticked, the bridge closes by itself about 15 seconds after EliteIntel is closed (long enough for EliteIntel to start itself again after an update), but only if EliteIntel was running while the bridge was open. It looks for the program `elite-intel.exe` (on Linux for a process named `elite-intel`); another name can be set as `a_eliteintel_process` in `settings.json`. On macOS the box is grayed out.
- The window opens where you last had it, at the size it had, also on a second or third monitor. The place is written down a moment after you move or resize the window, so it is kept when the bridge is ended without its window being closed (an installer does that). Once the window is shown, the bridge watches it for a second and a half: when it is not at the saved place, or Windows moves it away while showing it, the bridge sends it there again, up to four times. It stops doing so the moment you move the window yourself or make it fill the screen. `bridge.log` has lines starting with `window:` that say where the window was first shown and how it went. If the window cannot be put back, it stays where it is and the saved place is kept until you move the window yourself. The same holds when the saved spot is no longer on any screen (a monitor was unplugged): the window opens where Windows puts a new window, and the old place is used again once the monitor is back, unless you have moved the window in between. A shortcut set to "Run: Minimized" or "Run: Maximized" is honored, and so is any other program that starts the bridge and asks for one of the two: the window starts that way and goes to its saved place when you restore it. The place is not saved while `settings.json` could not be read.
- **Test** (on the Connect and AI tabs): send a short test question to the chosen AI to check that the whole chain works. The reply the test expects (`OK 7421`) is passed the way EliteIntel's instructions are passed, as system text, and the question asks for it. So a test that passes also shows that the instructions reach the AI; when the AI answers something else, the test fails and says so.
- **Activity** (on the Connect tab): a live list of recent requests and how long each took.

## Settings and log

Settings are saved when you change them, in `%APPDATA%\EliteIntelBridge`. The log is `%APPDATA%\EliteIntelBridge\bridge.log`. On Linux the folder is `~/.config/EliteIntelBridge` (or `$XDG_CONFIG_HOME/EliteIntelBridge`), on macOS `~/Library/Application Support/EliteIntelBridge`; "Open log folder" under Settings opens it. It rolls over at 1 MB, and one older copy is kept. The size is `a_log_max_mb` in `settings.json`. "Detailed log" is on when the app is first installed: the log then also holds the prompts and replies, which helps when something goes wrong. Untick it in the window to keep prompts and replies out of the log. On Linux and macOS the folder and its files can be read only by your own user account.

When `settings.json` cannot be read (for example after an edit by hand that left it invalid), the bridge starts with its starting choices and says so in orange at the bottom of the window and in the log. The next change you make in the window then replaces that document.

## How fast it answers

Claude Code is kept ready. When the bridge opens with Claude chosen, it starts one copy of Claude Code that waits for the next request. That copy gets EliteIntel's system text and the question when they arrive, answers that one request and is ended, and the next copy is started while it answers. So while the bridge is open with Claude chosen, one copy of Claude Code is running, also when EliteIntel is closed. Nothing is carried from one request to the next, exactly as with a fresh start, and a waiting copy has not asked the AI anything yet. A copy that has waited 10 minutes is replaced by a new one. An answer from `haiku` takes about 0.5 seconds this way and about 1.0 seconds with a fresh start. To switch it off set `a_claude_stands_by` to `false` in `settings.json`. Codex, Antigravity and Grok take their instructions only when they are started, so for them the tool is started for each request.

For every request `bridge.log` has a line that says where the time went, and one with the token counts the tool reported:

```
request 12: lag: 498 ms in all; waited 0 ms for its turn; ask 1 took 498 ms (waiting copy, first output after 440 ms); the bridge's own part 0 ms
request 12: tokens: ask 1: input 2, cache creation input 1184, cache read input 4138, output 12, cache creation ephemeral 5m input 1184
```

"in all" runs from the moment the request was read to the moment the answer was ready to send. "waited for its turn" is the time spent behind another request. Each ask is one run of the AI tool, a "waiting copy" or a "fresh start", with the time until the tool's first output. A waiting copy writes as the answer comes, so its first output is the start of the answer. A freshly started Claude Code writes everything at its end, so there the first output is the whole answer, and what is left of the ask is the tool closing. When a fresh start answers although a copy should have waited, the line says why ("no copy was waiting", or "the waiting copy was of no use after ... ms"). A second ask is there when the first reply could not be used and the bridge asked again. "the bridge's own part" is everything else.

Once in a long while a waiting copy gets no word from the AI for many seconds (about one request in a thousand, and then for as long as 26 seconds). So when a waiting copy has given nothing for 5 seconds, the bridge starts a second, fresh run of Claude Code with the same question beside it and uses whichever answers first; the other one is ended. That request counts twice against your plan, and the `tokens:` part shows only the run whose answer was used. The timing line says each time it happens:

- `the waiting copy gave nothing for 5003 ms; a second run answered first (fresh start, ...)`: the second run was used.
- `waiting copy, first output after ... ms; a second run, started after 5003 ms of silence, was not needed`: the copy answered after all.
- `...; a second run, started after 5003 ms of silence, failed`: the second run failed and the copy answered.
- `the waiting copy gave nothing for 5003 ms and then was of no use; a second run answered (...)`: the copy ended without an answer and the second run stood in.

The number of seconds is `a_claude_backup_secs` in `settings.json`; 0 switches the second run off. To see the second run at work, `a_test_silent_copy` set to `true` leaves the waiting copy unasked, so a request that goes to a waiting copy is answered by the second run after that many seconds (it does nothing with `a_claude_backup_secs` at 0, and should the second run fail, the request ends at its time limit).

A tool that is started for a request takes some tenths of a second to close after it has printed its answer. The bridge does not wait for that: it takes the answer as soon as it is whole, and the ask then says `answer taken before the tool closed`. When the tool has closed, a line of its own says how long that took, for example `grok.exe closed 412 ms after its answer was taken`. A tool that ends with an error after a whole answer is noted in that line, and the answer stands. An answer that is not whole and good (an error the tool reports, or output the bridge does not know) is never taken early: the bridge then waits for the tool to end, as it always did.

The first request after the bridge opens also ends its ask with `started as:` and the whole command line the tool was started with, so you can see the model, the effort and every switch that was passed. It is written again when that line changes; a fresh start and a waiting copy have a line each. The part of the temporary documents' names that changes with every run is shown as `<run>`, and text from the request is never part of it (on Windows Grok takes the system text as an argument; what stands in that place is always shown as `<text>`). The line holds the paths of the program and of the work folder, so on Windows also your account's folder name. For Claude Code it ends with the prompt cache choice, for example `(prompt cache 5m)`. For Codex each ask also says what Codex itself printed about the run and when its parts came:

```
ask 1 took 4391 ms (fresh start, first output after 4340 ms; Codex says model gpt-6-luna, effort low; first sign of life 310 ms, its settings shown 2104 ms, answer began 4310 ms, token count 4350 ms)
```

"its settings shown" is the moment Codex was up and signed in, so the time before it is Codex starting and the time after it is the model answering. A part Codex did not print in the form the bridge knows is left out. With the detailed log on, `bridge.log` also gets the lines Codex wrote before the conversation (its version and settings) as they are.

The token counts are the tool's own, under its own names: for Claude Code `input`, `cache creation input` (text stored for a later request), `cache read input` (text taken from that store) and `output`. Antigravity and Grok report theirs in the same way. Codex prints one total at the end of a run, shown as `used`. "the tool gave no counts" means the tool reported none. A group of counts inside the tool's report is shown behind the group's name when it is not 0: for Claude Code `cache creation ephemeral 5m input` and `cache creation ephemeral 1h input` say how long what was stored is kept.

Claude Code's prompt cache is on, with what it stores kept for five minutes (`FORCE_PROMPT_CACHING_5M`). Claude Code marks two places in each request for the cache: the end of the system text and the end of the request, behind the question. The system text EliteIntel sends stays the same from one request to the next, so the next request inside five minutes reads that part back (`cache read input`). The rest of each request is stored and never read again, because every request is a conversation of its own. At Anthropic's published API rates reading counts for about a tenth of plain input, storing for five minutes for a quarter more and storing for an hour for double; how a subscription counts them is not published, so the bridge goes by those rates. With EliteIntel's requests to `haiku`, about 1,400 tokens of a 3,550 token request are read back each time. Left as Claude Code has it by itself, what is stored is kept for an hour, which by those rates came out worse than no cache at all; with the cache off the whole prompt counts once, as `input`. When your requests come more than five minutes apart most of the time, off is the better choice. The setting is `a_claude_cache` in `settings.json`: `"5m"` (the start), `"1h"` or `"off"`; anything else counts as `"5m"`. Version 0.1.9 had the cache off and its own switch for it, which is gone: settings saved by 0.1.9 get the five-minute cache.

Claude Code adds text of its own to every request, also when its system text is replaced as the bridge does: about the PC (system, work folder, date, model) and, on some setups, about the signed-in account. That is between about 900 and 1,400 tokens, depending on the PC. The bridge has found no way to leave it out that works with a subscription sign-in.

Both lines hold times, numbers, the command line and the model and effort Codex printed, and nothing of a prompt or a reply, so they are written with the detailed log off too. The same two are also written, as one line for a request, to `timing.log` next to `bridge.log`. That log holds nothing else, so the times of a long session are still there when `bridge.log` has rolled over. It rolls over at the same size, with one older copy.

## Limits

- An answer takes about half a second with Claude, whose tool waits ready, and a second or more with Codex, Antigravity and Grok, whose tool is started for each request. EliteIntel answers exact command phrases by itself without asking the AI, so those stay instant.
- One request is answered at a time. When EliteIntel sends two together, the second waits until the first is done, and that wait counts toward its time limit. The Test button in the window waits in the same line.
- A request that gets no usable answer within the time limit (30 seconds unless you change it) ends with an error, which EliteIntel reports as a failed turn.
- The bridge listens on this PC only (`127.0.0.1`). Other computers cannot connect to it. The address in EliteIntel must start with `http://127.0.0.1` or `http://localhost`.
- Any program that runs on this PC can send requests to the bridge, not only EliteIntel: there is no password, as with LM Studio's local server. Such a program gets its answers from your AI subscription, and they count toward its usage limit.
- Web pages cannot use the bridge. A request that comes from a browser (it carries an `Origin` header, or names another host) is refused.
- A request may be up to 8 MB and must arrive within 15 seconds. At most 16 connections are served at once; one more is told to try again.
- At most two function calls are returned for one request, which is the most EliteIntel takes.
- Before it starts the tool, the bridge removes the environment variables that would switch that tool to an API key or to another provider (for example `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` and `CLAUDE_CODE_USE_BEDROCK`), so your subscription is used and not a key. Codex is told to accept a ChatGPT sign-in only, and the bridge refuses to run it when its saved sign-in is an API key or another kind that is not ChatGPT, or when Codex is set to keep its sign-in in the system keyring and has no ChatGPT sign-in in its own folder. On Windows the window names such a variable in orange only when it is saved for your account or for the PC; one the bridge merely got from the program that started it is removed without a note. The window warns when Claude Code's own settings name an API key helper, because the bridge cannot switch that off.
- When EliteIntel gives up on a request and closes the connection, the bridge ends the tool that was working on it, so the next request does not wait.
- When the bridge stops, it ends the AI tool it is running. On Windows that holds however the bridge ends. On Linux and macOS it holds when the window is closed and when the bridge is stopped with Ctrl+C, with `kill` or by its terminal being closed, and not when it is ended with `kill -9`.
- Only one copy of the bridge runs at a time. On Linux and macOS a second copy is not refused: it starts and shows "Not listening", because the first copy has the port.

## What each AI tool can still do

The AI is meant to get EliteIntel's instructions and tools and nothing of its own. How far that goes depends on the tool. In the window, hover over an AI's status to see what remains for that tool.

- **Claude Code**: its tools, MCP servers, skills, memory and CLAUDE.md files are switched off and its system prompt is replaced by EliteIntel's. Nothing is left to trust. It saves no conversation.
- **Codex**: its shell, web search, sub-agents, MCP servers, apps, skills, plugins, computer and browser use, memory and your Codex config are switched off, it runs read-only, and EliteIntel's system prompt replaces its own. Codex's own `exec` tool (with `wait` and a tool for asking the user) stays in every request, some 2,600 tokens, because no switch for it is known; Codex is only told not to use it. It saves no conversation. Codex refuses a switch it does not know, and the bridge's switches are those of Codex 0.177.1: with a much older or newer Codex a request can fail with Codex's message about an unknown configuration field, which the bridge passes on.
- **Antigravity (Gemini)**: it has no switch that takes its tools away, so the bridge runs it as an agent of its own that has no tools and none of Antigravity's own system text. The agent is one small document in the bridge's work folder (`.agents/agents/eibridge-plain.md`), and the work folder is named as trusted for that one run so that Antigravity finds it; nothing in your own Antigravity settings is changed. This takes a request from about 12,300 tokens to between 500 and 750. Behind that, every way a tool could act stays closed as before: it must ask before every tool action (a run like this cannot be asked, so the action is refused), every command, file, web and MCP action is denied, and it runs in its sandbox in a folder of the bridge's own. To run Antigravity's standard agent instead, set `a_agy_own_agent` to `false` in `settings.json`; the model is then told that Antigravity's tools exist, and it keeps Antigravity's agent prompt. Antigravity keeps its own copy of each conversation, and has no switch to stop that.
- **Grok**: its known shell, file and web tools, subagents, plan mode and memory are switched off, what it would load from your Claude Code and Cursor setup (skills, rules, agents, MCP servers and hooks) is left out, it runs in the permission mode that refuses every tool call no rule allows (the bridge gives no such rule, and denies each kind of tool as well), it stops after one turn, and its own system prompt is replaced: on Windows by EliteIntel's, on Linux and macOS by a short note of the bridge's, with EliteIntel's at the start of the question. That is as far as its settings reach. What remains: the model may still be told that some tools exist, and a rule in your own Grok settings that allows a tool still counts. Grok saves every conversation to disk, and has no switch to stop that.

Text from the game reaches the AI in every request. Where a tool keeps tools of its own, text that asks the AI to use them is a risk the bridge cannot fully remove. Claude Code is the safest choice.

## Credits

Elite Intel Bridge works with EliteIntel, which is made by SudoKrondor. Elite Intel Bridge is not affiliated with EliteIntel, Anthropic, OpenAI, Google, xAI or Frontier Developments.

## Downloads

Builds are on the [Releases page](https://github.com/ai4coo/EliteIntelBridge/releases):

| System | File |
|---|---|
| Windows 10 or 11 (64-bit) | `EliteIntelBridge-Setup-<version>-win-x64-msi.zip`, holds the `.msi` installer |
| Linux (64-bit Intel or AMD, Ubuntu 24.04 or as new) | `eliteintelbridge_<version>_amd64.deb` |
| macOS 11 or newer (Apple Silicon) | `EliteIntelBridge-<version>-macos-arm64.dmg` |

`SHA256SUMS` lists the checksum of each file.

## Libraries Used

Elite Intel Bridge is written in Rust and built from open-source libraries. The ones it uses directly:

| Library | License | What it does here |
|---|---|---|
| serde, serde_json | MIT or Apache-2.0 | reads and writes the settings and the requests (JSON) |
| eframe with egui | MIT or Apache-2.0 | the window |
| windows-sys | MIT or Apache-2.0 | Windows only: ends the AI tool together with the app, the message box, the list of running programs |
| embed-resource | MIT | puts the icon and the version into the Windows program when it is made |
| WiX Toolset | MS-RL | builds the Windows installer; its setup dialogs are inside the `.msi`, not inside the app |

Those libraries bring others with them. Nearly all of them offer the MIT or the Apache-2.0 license. These do not, and are named here for that reason:

| Library | License | What it does here | Comes in through |
|---|---|---|---|
| icu_collections, icu_locale_core, icu_normalizer, icu_normalizer_data, icu_properties, icu_properties_data, icu_provider | Unicode-3.0 | international characters in web addresses, when the app opens a link in your browser | eframe |
| litemap, potential_utf, tinystr, writeable, yoke, yoke-derive, zerofrom, zerofrom-derive, zerotrie, zerovec, zerovec-derive | Unicode-3.0 | helpers of the seven above | eframe |
| clipboard-win, error-code | BSL-1.0 (Boost) | copy and paste on Windows, for the Copy buttons | eframe |
| foldhash | Zlib | fast lookup of names inside JSON | serde_json |
| libloading | ISC | loads the system's graphics library when the window opens | eframe |
| the window's fonts (in epaint_default_fonts) | OFL-1.1 and Ubuntu Font License 1.0 | the text in the window | eframe |

[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists every library with its version and license.

## Documents

[PRIVACY.md](PRIVACY.md), [CODE-SIGNING-POLICY.md](CODE-SIGNING-POLICY.md), [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)

## License

MIT + Commons Clause. Copyright (c) 2026 Take Two Partners, LLC. See [LICENSE](LICENSE).
