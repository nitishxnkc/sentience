# Sentience user guide

**Windows and Linux · Version 1.0.0 · Project revision `f919527`**

Sentience is a terminal assistant. You can ask questions, work with approved files, look up recent activity and use connected services. You choose which model answers, what the chat can access and which actions you allow.

![Sentience startup with the daemon active and the main prompt](screenshots/linux-welcome.png)

*Linux demo 00:06 - The green status indicator shows Daemon Active. Enter help at the prompt below the banner.*

**Screenshot source** - These are frames from the project’s Linux recording, `docs/assets/Demo video.mp4`. Each caption gives the playback time. The images show the relevant part of the terminal, with the original text, colors and data. Windows prompts and menus can differ. The written exercises use independent examples.

**Already at `sentience >`?** Start with [your first conversation](01_GETTING_STARTED.md#your-first-conversation). For a quick tour without an AI model, type `help`, then `settings` to inspect monitoring, then `home` and `window all` to see available activity.

## Find your task

| I want to… | Open |
|---|---|
| Install, launch, verify or update Sentience | [1 · Getting started](01_GETTING_STARTED.md) |
| Connect a local server or API, choose fallback models and control cloud use | [2 · Models, routing and Sentinel](02_MODELS_AND_PRIVACY.md) |
| Start or resume a chat, switch models, attach PDFs or manage history | [3 · Conversations and slash commands](03_CHAT_AND_FILES.md) |
| Approve files, review changes or search desktop activity | [4 · Archive, Argus and window history](04_ACTIVITY_AND_ACCESS.md) |
| Create reusable instructions, remember preferences or connect external services | [5 · Skills, Boss and connectors](05_SKILLS_AND_CONNECTORS.md) |
| Choose an editor, run a shell, manage stored data or fix a problem | [6 · Settings, terminal and troubleshooting](06_SETTINGS_AND_TROUBLESHOOTING.md) |

### Jump straight to a worked example

| Task | Instructions |
|---|---|
| Start without a workspace | [Create or resume a conversation](03_CHAT_AND_FILES.md#create-or-resume-a-conversation) |
| Choose a different assistant for programming | [Switch modes and check the active model](03_CHAT_AND_FILES.md#switch-modes-and-interpret-the-status-panel) |
| Paste a request over several lines | [Compose and cancel a draft](03_CHAT_AND_FILES.md#compose-a-longer-request) |
| Compare PDF and text attachments | [Inspect files](03_CHAT_AND_FILES.md#attach-a-short-document) · [Question a PDF](03_CHAT_AND_FILES.md#ask-questions-about-a-pdf) |
| Change models without deleting their provider | [Clear a route](02_MODELS_AND_PRIVACY.md#remove-a-route-without-deleting-a-provider) |
| Follow a saved edit | [Read an Argus timeline and diff](04_ACTIVITY_AND_ACCESS.md#follow-a-change-from-edit-to-diff) |
| Check how long a file was open | [Combine file and window history](04_ACTIVITY_AND_ACCESS.md#ask-about-editing-time-and-follow-up) |
| Turn a review process into a reusable instruction | [Build a skill](05_SKILLS_AND_CONNECTORS.md#build-and-test-a-skill) |
| Inspect an action before approving it | [Email preview](05_SKILLS_AND_CONNECTORS.md#gmail) · [Calendar preview](05_SKILLS_AND_CONNECTORS.md#google-calendar) |
| Clean up stored data | [Delete one conversation](03_CHAT_AND_FILES.md#manage-saved-conversations) · [Understand full reset](06_SETTINGS_AND_TROUBLESHOOTING.md#reset-and-removal) |

**How to read the examples** — A word like `routing` is a main command. A leading slash like `/files` is a chat control. Names like `read_file` or `search_local_history` describe tools the model can request. Use natural language for those tasks. The internal database also has operations for labels, pausing, resuming and timelines. There are no corresponding standalone `label`, `pause`, `resume` or `timeline` commands at `sentience >`. Use Archive permissions, Settings, Argus and Window for the exposed controls.

## Know which prompt you are using

| Where you are | What to enter | How to leave |
|---|---|---|
| PowerShell or a Linux shell | `sentience` to launch the installed program | Follow the instructions for your shell |
| `sentience >` | A command such as `model list` | `exit` or `quit` |
| A menu such as `model >` | A displayed number or supported action name | `back` for one level or `home` for the main prompt |
| `agent [chat name] >` | A message or a [slash command](03_CHAT_AND_FILES.md#slash-command-reference) | `/back` or `/home` |
| Native shell opened by `terminal` | Normal operating system commands | `exit` to end the child shell |

Type only the input, leaving out prompt labels. In instructions, **→** means submit each choice separately. For example, `model add` → `2` → `1` means type `model add` at the main prompt, press Enter, type `2`, press Enter, then type `1` and press Enter. Replace placeholders like `<number>` with a displayed value. IDs can change after deletion.

Use **Tab** for suggestions and **↑ / ↓** for previous commands. At most menus `clear` redraws the screen. A blank answer can accept a default or leave a menu. At permission prompts use the single letters **`y` and `n`**. Several prompts check only those letters, so typing `no` can accidentally grant access.

**Try the shortcuts** — Type `rou` and press Tab to find `routing`. Completion checks prefixes first, then text within a command. Try `help routing`, then `routing` → `back`. Nested menus suggest `back`, `clear` and `home`. Most main menu selection prompts also accept `b`, `q`, `quit`, `exit` or Enter to return. Many accept `:q` too. Use `back` at a menu when in doubt. Free-text prompts such as a chat name or a file path follow their own rules.

**One initial choice per command** — `agent new` still opens the agent menu. `routing add chat 1` passes the whole phrase as one choice and can fail. Use `routing add`, then answer the task, slot and model prompts separately. At the main prompt `reset`, `quit` and `setting` are recognized even if `help <name>` says unknown.

## Main command reference

![Command palette shown by help](screenshots/linux-help.png)

*Linux demo 00:33 - The help table lists command names and descriptions. Some aliases are accepted even when absent from the table.*

The commands below run at `sentience >`. Many accept one initial menu choice, such as `routing 2` or `routing add`. Complete later prompts interactively. Use `agent` and `sentinel` alone and make choices inside their menus.

| Command | Purpose and example |
|---|---|
| `help` | List commands. `help archive` displays a short description. Some aliases and reset are absent from the help list. |
| [`agent`](03_CHAT_AND_FILES.md) | Open the conversation menu. Choose `1` to continue or `2` to create. |
| [`chats`](03_CHAT_AND_FILES.md#manage-saved-conversations) | Inspect saved chats with `chats show` or permanently remove selected chats with `chats delete`. |
| [`archive`](04_ACTIVITY_AND_ACCESS.md#archive) | Manage ongoing permissions for files and folders. Start with `archive list`. |
| [`argus`](04_ACTIVITY_AND_ACCESS.md#argus) | Inspect a tracked item, file revisions and line changes. `argus 1` opens the first item. |
| [`window`](04_ACTIVITY_AND_ACCESS.md#window-history) | Browse, filter or delete foreground application sessions. Try `window filter`. |
| [`model`](02_MODELS_AND_PRIVACY.md#providers) | Register an AI service and discover models. Check `model list`. |
| [`routing`](02_MODELS_AND_PRIVACY.md#routing) | Assign models and policies per task. Check `routing list`. |
| [`sentinel`](02_MODELS_AND_PRIVACY.md#sentinel) | Inspect or change the global privacy mode. |
| [`connector`](05_SKILLS_AND_CONNECTORS.md#connectors) | Connect, test or disconnect Gmail, Calendar, flights and trains. |
| [`skills`](05_SKILLS_AND_CONNECTORS.md#skills) | Manage reusable instructions. `skills list` shows installed skills. |
| [`boss`](05_SKILLS_AND_CONNECTORS.md#boss) | Review or edit persistent preferences. Try `boss read`. |
| [`settings` or `setting`](06_SETTINGS_AND_TROUBLESHOOTING.md#settings) | Configure editing, retention, monitoring and shell preferences. |
| [`terminal`](06_SETTINGS_AND_TROUBLESHOOTING.md#terminal) | Open an interactive operating system shell. |
| `clear` | Redraw the main screen. Saved information remains. |
| `back` | Return one menu level. At the main prompt you are already at the top. |
| `home` | Return to the main prompt from a standard menu. |
| [`reset`](06_SETTINGS_AND_TROUBLESHOOTING.md#reset-and-removal) | Open the destructive reset confirmation, equivalent to `settings 6`. |
| `exit` or `quit` | Stop the session's collectors and close the database. Ctrl+C or end of input at the main prompt also exits. |

## Before using personal data

1. **Check monitoring.** On a default launch Sentience starts its background collectors, including foreground window tracking. Review `settings` before opening sensitive windows.
2. **Check model destinations.** The default Sentinel mode is Hybrid. For private work choose Local, configure genuinely local endpoints and set each relevant route to Strict Local, including embeddings.
3. **Check permissions.** Review `archive list` even when creating a chat without a workspace. An approved Archive entry can supply additional file access.
4. **Try sample data first.** Write access can replace or delete real files. Use a disposable folder. Connected accounts and API requests may involve external services and charges.
5. **Know what clears history.** Changing workspace permissions or detaching a file can erase a chat transcript. Review [chat data changes](03_CHAT_AND_FILES.md#what-changes-your-data) before experimenting.

[Next · Getting started](01_GETTING_STARTED.md)
