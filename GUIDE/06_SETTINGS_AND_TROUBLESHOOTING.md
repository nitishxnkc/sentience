[User guide](../START_HERE.md) / 6

# Settings, terminal and troubleshooting

## Settings

At `sentience >` type `settings` or `setting` to inspect current preferences. Choose a number or start directly with one of the commands below. Use `back` to leave a repeating prompt and `home` to return to the top.

If the daemon shows Off, option `3` offers to turn it on.

| Command | Other choices | What to enter and verify |
|---|---|---|
| `settings editor` | `1`, `text editor`, current editor name | Enter an installed editor command. Reopen Settings to confirm and use `skills open 1` to check a skill before editing. |
| `settings retention` | `2`, `days` | Enter a positive whole number such as `30`. The default is 45 days. Read the retention limits below. |
| `settings daemon` | `3`, `daemon on`, `daemon off` | Read the proposed action, then confirm with `y` or decline with `n`. All aliases open the same toggle. |
| `settings terminal` | `4`, `shell`, `terminal shell` | Choose a shell, then accept the detected path or provide its executable path. Test it with `terminal`. |
| `settings window` | `5`, `tracker`, `wayland`, `lg` | View the platform-specific [window tracking guide](04_ACTIVITY_AND_ACCESS.md#platform-setup). |
| `settings reset` | `6`, `reset db`, `wipe` | Open the [full reset confirmation](#reset-and-removal). |

**Editor** — Sentience checks the saved command, then the `EDITOR` environment variable, then `notepad.exe` on Windows or `nano` on Linux. Verify the command in a normal shell if editing fails. Save and close the correct file before returning to Sentience. GUI editors may need a wait option.

**Retention** — Startup cleanup targets older file events, window sessions and shell commands. The menu stores a preference in `settings.json`. In this revision the startup cleanup reads a separate runtime field with a 45-day default. A changed menu value alone is not reliable evidence that a new cutoff was applied. The all-windows view also uses a fixed 45-day range. Check the actual records and use explicit deletion where required. This setting does not clear saved chats, preferences or Git repositories.

**Daemon** — The interactive application starts collectors by default. These watch registered paths, read shell logs, sample the active window and take periodic snapshots. Turning the daemon off stops the current collectors and saves the preference for launch. Turning it on initializes watchers, performs cleanup and starts collection. Verify the Active/Off label afterward. Adding or editing a tracked path can independently start a watcher. Shell hooks loaded in other processes can keep writing logs. Close Sentience with `exit` and unload any external hooks if you need collection stopped.

### Advanced runtime settings

These environment variables are read when the program starts. Use positive values. Lower intervals increase work and can increase storage use. Reducing retention can permanently remove older activity during startup cleanup.

| Variable | Default | Purpose |
|---|---|---|
| `SENTIENCE_SNAPSHOT_INTERVAL_SECONDS` | `300` | Seconds between periodic snapshot checks. |
| `SENTIENCE_FS_DEBOUNCE_SECONDS` | `2.0` | Time used to group rapid filesystem notifications. |
| `SENTIENCE_WINDOW_SAMPLE_INTERVAL_SECONDS` | `1.0` | Time between foreground window samples. |
| `SENTIENCE_MEMORY_RETENTION_DAYS` | `45` | Runtime age threshold for activity cleanup. |

For a temporary demonstration, close Sentience and open a new terminal. The following example requests a snapshot check every minute. Close that terminal after exiting Sentience to discard the temporary setting.

**PowerShell**

```powershell
$env:SENTIENCE_SNAPSHOT_INTERVAL_SECONDS = '60'
sentience
```

**Linux**

```bash
SENTIENCE_SNAPSHOT_INTERVAL_SECONDS=60 sentience
```

## Terminal

Enter `terminal` to open a real shell in Sentience's current working directory. The banner shows the directory and shell. Commands run with your operating system permissions. Chat workspace limits and Sentinel do not constrain these commands.

| Platform | Choices under `settings terminal` | Simple check inside `terminal` |
|---|---|---|
| Windows | `1` Windows PowerShell, `2` PowerShell 7+, `3` Command Prompt | `Get-Location` in PowerShell or `cd` in Command Prompt |
| Linux | `1` Bash, `2` Zsh, `3` Fish, `4` sh, `5` Dash | `pwd` |

Choose an installed executable. In Linux builds that accept a custom shell name, enter its name and verify the full path. For example, to use Zsh, enter `settings terminal` → `2`, check the detected executable, press Enter if correct, then `home` → `terminal`. Run `pwd` and check the displayed directory.

**Windows shell selection** - Use the three displayed presets, even if the prompt mentions 1-5. Linux offers five presets.

![Sentience launching an interactive Fish shell on Linux](screenshots/linux-terminal.png)

*Linux demo 01:46 - This example uses Fish. Check the working directory and active shell in the banner before running commands.*

Type `exit` to end the child shell and return to Sentience. Supported shells also provide `back` or `home`. Typing `exit` again at `sentience >` closes Sentience. A directory change in the child shell does not change a chat workspace.

The shell session itself can be recorded with its shell type, working directory, duration and exit code. The separate command hook below captures individual commands. Custom shell names are accepted at setup if the executable is valid. Linux also recognizes `zsh5`, `ash` and `ksh` in its startup handling. For a custom shell that does not provide the navigation helpers, use its own exit command.

### Optional shell command history

The daemon generates integration scripts in the configuration directory's `hooks` folder and reads a JSON-lines log. To capture commands from a separate shell, review the matching script first. Loading a hook can log command text, directory and execution details, including secrets passed as arguments. Skip this feature in sensitive sessions.

For a temporary test, run only the line for your shell in that shell, using the default configuration paths below. Use the appropriate XDG path if customized.

| Shell | Load in the current session | Startup file for optional persistent loading |
|---|---|---|
| PowerShell | `. "$env:APPDATA\Sentience\hooks\sentience.ps1"` | `$PROFILE` |
| Bash | `source ~/.config/sentience/hooks/sentience.bash` | `~/.bashrc` |
| Zsh | `source ~/.config/sentience/hooks/sentience.zsh` | `~/.zshrc` |
| Fish | `source ~/.config/sentience/hooks/sentience.fish` | `~/.config/fish/config.fish` |

Run a harmless command such as `echo sentience-demo`, wait for the next prompt and check the modification time of the shell log below. Avoid posting its contents. For persistent capture the matching load line must be present in the shell startup file. To stop, remove that line if you added it and close affected sessions. Shell logging has no dedicated browsing command in the main menu. The chat history selector supports Argus and window sources.

## Storage and backups

### Check monitoring and the optional health service

For day-to-day monitoring use `settings`. With the daemon active, switch between two harmless windows, wait a few seconds and inspect `window all`. For files, save a test file in an approved folder and inspect `argus`. These checks exercise the collectors themselves.

**Separate developer diagnostic** — The repository also contains an optional health API. The normal interactive shell starts its own collectors and does not launch this HTTP server. There is no `health` or `daemon start` shell command. Use the following read-only checks only if your deployment has separately started the server.

**Windows PowerShell** with the default listener

```powershell
Invoke-RestMethod 'http://127.0.0.1:8765/api/v1/health'
```

**Linux** using the default Unix socket

```bash
runtime="${XDG_RUNTIME_DIR:-}"
if [ -n "$runtime" ]; then
  socket="$runtime/sentience/sentience.sock"
else
  socket="/tmp/sentience-$(id -u)/sentience.sock"
fi
curl --unix-socket "$socket" http://localhost/api/v1/health
```

A running server returns a status of `ok` and the installed package version. A refused connection or missing socket is expected if only the interactive shell is running. A successful health check does not validate connected accounts or model availability.

**Testing window capture** — If every row shows a fixed title, check for the development variable `SENTIENCE_MOCK_WINDOW`. A value like `DemoApp|||Sample title` substitutes a synthetic foreground window. On PowerShell inspect it with `Get-Item Env:SENTIENCE_MOCK_WINDOW -ErrorAction SilentlyContinue`. On Linux use `printenv SENTIENCE_MOCK_WINDOW`. For a real tracking test launch from a session without that override. On Wayland a failed GNOME query can leave the tracker empty because the X11 fallback is skipped.

### Where to find the files

These are the normal profile locations. An installer directory override changes installation placement separately from profile storage.

| Content | Windows | Linux defaults |
|---|---|---|
| Preferences, providers, connectors, skills, hooks | `%APPDATA%\Sentience` | `~/.config/sentience` |
| Database, file history, memory, vector index | `%LOCALAPPDATA%\Sentience` | `~/.local/share/sentience` |
| Command history and logs | `%LOCALAPPDATA%\Sentience\state` | `~/.local/state/sentience` |
| Cache | `%LOCALAPPDATA%\Sentience\cache` | `~/.cache/sentience` |
| Runtime files | `%LOCALAPPDATA%\Sentience\runtime` | `$XDG_RUNTIME_DIR/sentience` or the per-user temporary fallback |

Linux respects the corresponding XDG configuration, data, state and cache variables. In PowerShell use `$env:APPDATA` or `$env:LOCALAPPDATA`. The percent notation above also works in File Explorer.

- `settings.json` stores preferences. `providers.json` includes provider configuration, model routes and sensitive keys. `connectors/connectors.json` stores connection metadata. Connector secrets use the OS vault.
- `skills/` contains skill files and `boss_skills.md`. Keep copies of custom instructions before editing.
- Look for `sentience.db` in the data directory or `memory/sentience.db` when present. Shadow repositories live under `file-history/repositories`.
- State includes `repl_history.txt` and `logs/shell_history.jsonl`. Logs and audit records, where present, can contain sensitive paths or activity.

**Before updating or resetting** — Exit Sentience, close hooked shells and copy the configuration, data and state directories to protected storage. Include any database sidecar files. Back up actual workspace files separately. Check that the backup can be read and retain the version information. A directory copy may omit OS vault entries, so expect to reconnect services. Never commit a profile backup or share it as a diagnostic attachment.

## Reset and removal

Use the smallest action that solves the problem.

| Goal | Action |
|---|---|
| Clean up the visible screen | `clear` or `/clear` |
| Stop chat access to activity | `/disable` |
| Stop monitoring | Inspect `settings daemon` and stop external hooks |
| Remove selected conversations | `chats delete` |
| Delete window sessions for a period | `window delete` → `2` |
| Remove a tracked path and its database history | `archive remove` |
| Remove a model assignment | `routing remove` |
| Remove a provider or connected service | `model remove` or `connector remove` |

**Full reset is destructive.** The commands `reset` and `settings 6` open the same confirmation. Press Enter or type `n` to cancel. Only if you intend to wipe the profile, back up first, stop monitoring, then confirm with `y`. The reset recreates database tables, clears provider and routing configuration, removes connector credentials and records, clears shell and prompt history files and attempts to remove shadow repositories.

Reset is neither an uninstaller nor a secure erase. Settings, skill files, external accounts, backups and original workspace documents can remain. If reset reports an error, assume some steps may already have completed. Restart and inspect `chats show`, `model list`, `archive list` and `connector list` before deciding how to recover.

**Removing the program** — Exit and back up first. Remove any hook lines you added to shell startup files. For an installer-managed copy, identify its launcher with `Get-Command sentience` or `command -v sentience`. Remove only the identified launcher and installer-owned `source` and `venv` directories after preserving any local source edits. On Windows remove the installer-added user PATH entry only if no longer needed. For a checkout install, the platform's `.venv` is the environment. The default install root also holds user data, so avoid deleting that entire folder. Review connector access separately with each provider.

## Troubleshooting

| Symptom | Checks in order |
|---|---|
| `sentience` is unknown | Open a fresh terminal. Try the [direct launcher](01_GETTING_STARTED.md#install-for-your-user-account). A source install uses the environment executable. |
| Installer rejects Python or pip cannot find a compatible wheel | Verify 64-bit CPython 3.13.x with the platform check. Confirm Git and venv availability. Run `python -m pip check` with the environment's own Python. |
| Startup works but no chat opens | Check `model list` for a model, `routing list` for its task and scope, then the modes selected in `agent`. |
| No models found or connection refused | Start the runtime, load a model, verify port and base URL. Re-register carefully because same-name providers are replaced. |
| All permitted models failed | Read each provider error. Check service health, key permissions, quotas, model ID, route and Sentinel mode. Try a short prompt before retrying a long file request. |
| Chat replies but cannot use files | Verify tool support, `/box`, `archive list`, the absolute path and the relevant Read or Edit grant. Check Argus requirements on Linux. |
| PDF cannot be indexed | Verify `routing list` → Embedding, endpoint support, document size, OCR and extractable text. Chat models can work while embeddings fail. |
| Earlier details seem missing | Check whether `/remove` or `/change` cleared messages. Inspect `/box` for context usage and `/files` for current attachments. |
| Argus shows no diff | Check Track, History, daemon state, Git availability and a prior baseline. Allow a snapshot interval and try two distinct saves. |
| Window table is empty | Check daemon status, graphical session, platform setup and filter dates. Time-only filters use today. |
| File picker or editor fails | Use manual absolute paths. Verify the editor is available in PATH and waits for saving. On Linux check graphical picker availability such as Zenity, KDialog or YAD. |
| No credential vault | Check that a supported keyring backend is installed and unlocked. On Linux check Secret Service. Then reconnect and test. |
| Google sign-in or test fails | Check Desktop OAuth JSON, enabled APIs, account consent, callback timeout and required scopes. Reconnect the affected service. |
| Travel query returns nothing | Verify station or airport codes and the future date. Check RailCore coverage and scopes or Amadeus sandbox limitations. |
| Shell executable missing | Use `settings terminal` and select an installed shell. Confirm its executable path before retrying. |

When reporting a problem, include platform, Python version, Sentience revision, menu choices, expected result and a redacted error. Replace real paths, account names, keys, document text and window titles with examples. Include the smallest sequence that reproduces the problem.

[Previous · Skills, Boss and connectors](05_SKILLS_AND_CONNECTORS.md) · [Return to the command reference](../START_HERE.md#main-command-reference)
