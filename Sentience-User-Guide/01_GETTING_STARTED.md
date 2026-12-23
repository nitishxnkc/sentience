[User guide](00_START_HERE.md) / 1

# Getting started

If `sentience` already opens the main prompt, skip installation. A successful launch means the application is ready. Chat also needs a running model service and a task assignment.

## Requirements

| Feature | What you need |
|---|---|
| Core application | 64-bit CPython 3.13.x with pip and venv, Git, a writable user profile and an interactive terminal. The package requires Python ≥3.13 and <3.14. |
| Windows installer | PowerShell, the `py` launcher with Python 3.13 registered, and Git for Windows on PATH. |
| Linux installer | Bash, `python3.13` and Git on PATH. Some distributions package venv separately. |
| Installation | Network access to fetch dependencies and, for the installer, the source repository. Use the project installer or pip to install the declared libraries together. |
| Local chat | A model runtime, a downloaded model suitable for chat and a running API server. Disk space and memory depend on the chosen model. |
| Online chat | A provider account, API key, internet connection and permission to use the chosen model. Check quotas and charges. |
| File tools and services | A model that can request tools. Test with one read-only request before relying on it. |
| PDF questions | A separate embedding assignment and a working embedding endpoint. The package includes PDF extraction and OCR dependencies. |
| File picker and window tracking | A graphical desktop for the picker and desktop tracking. You can enter paths manually. Linux tracking depends on the desktop session. |
| Editing skills and preferences | A text editor that Sentience can launch. |
| External connectors | A working OS credential vault, network access and service credentials. Google also needs browser authorization. |

## Install for your user account

Run these commands in your operating system terminal. If you already have the repository, start in its top-level folder, where `Windows` and `Linux` are visible. Otherwise obtain the source first.

```sh
git clone https://github.com/nitishxnkc/sentience.git
cd sentience
```

The bundled installers default to `nkc-gh/Sentience`. The examples below select the linked repository for a **fresh** installer checkout. An existing installation updates its own configured Git remote. Use the source instructions below if you want to run exactly the files you checked out.

> **Before running an installer** — Review the installation directory. The installer manages its own `source` and `venv` subfolders. It can replace a non-Git `source` folder or an incompatible virtual environment. Never point `SENTIENCE_INSTALL_DIR` at a folder containing unrelated work. Installing and running Sentience creates files outside the checkout.

### Windows PowerShell

```powershell
py -3.13 -c "import sys, struct; print(sys.version, struct.calcsize('P') * 8)"
git --version
$env:SENTIENCE_REPO_URL = 'https://github.com/nitishxnkc/sentience.git'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Windows\install.ps1
```

Check that the first command reports 3.13.x and 64. Run only a reviewed installer. The execution policy option applies to this PowerShell process. Open a fresh PowerShell window after installation.

```powershell
Get-Command sentience
sentience
```

Default launcher if PATH has not refreshed yet:

```powershell
& "$env:LOCALAPPDATA\Sentience\bin\sentience.cmd"
```

### Linux

```bash
python3.13 -c "import sys, struct; print(sys.version, struct.calcsize('P') * 8)"
git --version
SENTIENCE_REPO_URL=https://github.com/nitishxnkc/sentience.git bash Linux/install.sh
"$HOME/.local/bin/sentience"
```

Check for Python 3.13.x and 64. The default launcher is a symlink in `~/.local/bin`. If `command -v sentience` finds nothing, run `export PATH="$HOME/.local/bin:$PATH"` for this session. The installer also accepts `SENTIENCE_BIN_DIR` for a different launcher directory.

## Run directly from a checkout

Choose this method for development or testing a specific revision. Start in the repository root. These commands create a separate environment under the platform directory. **The application still uses your normal profile data.** Close any other Sentience session first.

**Windows**

```powershell
Set-Location Windows
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\sentience.exe
```

**Linux**

```bash
cd Linux
python3.13 -m venv .venv
.venv/bin/python -m pip install -e ".[dev]"
.venv/bin/python -m pip check
.venv/bin/sentience
```

The editable install uses files from this checkout. The `dev` extra includes test dependencies. You can launch again with just the last command from the same platform folder. Activation is optional.

## Your first conversation

![Online provider and the models returned by discovery](screenshots/linux-models.png)

*Linux demo 03:13 - The recording shows an online Groq provider. For the local exercise below, look for your own runtime and model IDs in the same list.*

**Goal** — Get one answer without giving the model a new workspace, attachment or connector. This example assumes a local Ollama server already has a chat model. For another server or a cloud key use [provider setup](02_MODELS_AND_PRIVACY.md#providers).

1. **Check startup.** At `sentience >` type `help`. Expect a command list. Open `settings` to review the daemon status. If you want monitoring off, use option `3` only if it currently says Active, then confirm and return with `home`.
2. **Check existing permissions.** Type `archive list`. Review any entries, then `home`. Existing grants can apply across chats. Check `connector list` the same way.
3. **Select privacy.** Type `sentinel`, choose `1` for Local and verify the mode. Return to the main prompt. If a menu repeats after a successful action, type `home`.
4. **Register the server.** Type `model add` → `2` for Local Runtime → `2` for Ollama. Look for a registration message and a nonzero model count. Use `home` and `model list` to check the name. Skip registration if already present.
5. **Assign a model.** From the main prompt enter `routing add` → `1` for Chat → `1` for Local Models. Enter the number beside your chat model, then `home`. The number comes from that screen.
6. **Restrict the route.** Enter `routing edit` → `1` for Chat → `2` for Strict Local. Return home. Check `routing list` for your model in the Chat row and the correct policy.
7. **Create a chat.** Enter `agent` → `2` → `First conversation` → `1` for Chat → `3` for no workspace. If asked for a starting mode or preferred model, choose a displayed option. Press Enter for the first choice when offered.
8. **Test it.** Enter `Reply with the sum of 7 and 5 in one sentence.` Expect an answer giving 12. Type `/box` to inspect the current model. Use `/home`, then `chats show` to verify that the chat was saved.
9. **Resume or finish.** Return home, enter `agent` → `1` and select the displayed chat ID. Ask `Which two numbers did I give you?` To finish, enter `/home` followed by `exit` at the main prompt.

If you see a model registration but no selectable chat model, check the task assignment and policy. If the model is selectable but the request fails, check that the server is running. See [diagnostics](06_SETTINGS_AND_TROUBLESHOOTING.md#troubleshooting).

## Update an installation

Close Sentience and [back up your data](06_SETTINGS_AND_TROUBLESHOOTING.md#storage-and-backups). For an installer-managed copy, check the remote in the install directory's `source` folder with `git remote -v`. Rerun the same platform installer to attempt a fast-forward update and refresh dependencies. If Git reports divergent history, preserve local work and resolve the source checkout separately. For a developer checkout, select the intended revision using your project workflow and repeat the editable install and `pip check` in that environment.

[Previous · Overview](00_START_HERE.md) · [Next · Models, routing and Sentinel](02_MODELS_AND_PRIVACY.md)
