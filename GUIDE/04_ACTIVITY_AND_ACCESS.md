[User guide](../START_HERE.md) / 4

# Activity and access

Sentience separates **collecting activity**, **granting file access** and **letting a chat query activity**. A recorded file change can appear in Argus before any chat can search that history. Conversely a chat with workspace Read permission can read current files without any recorded changes.

## Archive

![Archive permission reference and management menu](screenshots/linux-archive.png)

*Linux demo 00:49 - The permission reference explains all five flags. Choose 2 to register a path or 3 to edit a saved entry.*

Use Archive when you want a file or folder to remain registered across sessions. For one document in one conversation, consider [chat attachments](03_CHAT_AND_FILES.md#choose-how-to-give-the-chat-a-file).

| Command | Menu alternatives | Procedure |
|---|---|---|
| `archive list` | `1` | Inspect the serial number, path, type, elapsed time and access flags. The duration shows time since registration. |
| `archive add` | `2`, `new` | Choose `1` to enter an absolute path or `2` for the picker. In the picker choose `1` folder or `2` file. Answer five permission prompts. |
| `archive edit` | `3`, `perm`, `permission`, `permissions` | Enter the current serial number. Reply to each permission question. Enter preserves that flag's existing value. |
| `archive remove` | `4`, `delete`, `rm` | Choose the serial number. Enter `e` to edit instead, `n` to cancel or `r` to remove. The removal also accepts `y`. |

Use existing paths such as `C:\Demo\Notes` or `/home/user/demo/notes`. If a picker is unavailable, select manual entry. A duplicate path should be edited through its existing entry. After adding or editing, use `home` → `archive list` to verify the result.

### Permission prompts in order

| Prompt | Default for new entries | Meaning |
|---|---|---|
| Track | Yes | Watch filesystem events. Adding a tracked path can start its watcher immediately. |
| Read | Yes | Allow the chat file tools to read supported content. |
| Edit | No | Allow creating, overwriting and deleting files in scope. Read and Edit are separate. |
| Index | Yes | Record permission for local indexing and search. Adding a path does not build a chat PDF index. |
| History | Yes | Request snapshots and diffs and allow eligible history to be queried. |

Type **`n`** to refuse and **`y`** to allow. Avoid spelling out “no” because several handlers only check for `n`. At edit prompts, pressing Enter preserves the existing choice even if the displayed default looks different.

**Example** — To review changes to a sample folder without giving the model permission to edit, choose `archive add` → `1` → the absolute folder path → `y` Track → `y` Read → `n` Edit → `n` Index → `y` History. Confirm the result before continuing.

![Folder picker selection and five Archive permission answers](screenshots/linux-permissions.png)

*Linux demo 01:10 - The demo grants Edit and Index. For read-only use, answer n to Edit. If you also see a watcher warning, verify new events in Argus.*

**Try changing a grant without removing it.** Enter `archive remove` → the current serial number → `e`. Press Enter to retain Track, choose `n` to revoke Read and review the remaining three flags individually. Check `archive list`. The same action accepts `edit`, `permission` or `permissions`. To actually remove the entry, return to `archive remove` and choose `r`, `remove`, `y` or `yes`. There is no second deletion question.

**Picker alternatives** — At `archive add` use `path` for manual entry or `picker` / `gui` to browse. In the picker target menu `2`, `file` and `f` select a file. Choose `1` for a folder. Registering one file is useful when other files in its directory should remain outside the grant.

**Privacy limits in this revision**

- The snapshot loop iterates active entries. Some paths inspect disk contents independently of the displayed permission flags. Do not rely on turning off Index, Read or History alone to keep private files out of local snapshots. Keep sensitive directories outside registered roots, including their parent folders.
- On Windows, an Archive Read grant can expose current files to chat tools even with history disabled. Linux adds Argus checks for reads in history-enabled roots, including overlapping workspaces. If a Linux file is unavailable, check both the grant and `/enable`.
- A chat workspace, another overlapping Archive grant or a separate attachment can still supply access. Check each independently.
- Removing an entry stops its watcher and deletes its database entry, associated events and snapshot records. It leaves original files in place. Separate shadow Git data and content already copied to chats may remain.

## Argus

Argus lets you inspect file changes directly without an AI model. It combines filesystem observations, file metadata, available Git snapshots and window information. A **shadow Git repository** stores revision information separately from your project's normal Git history.

### Follow a change from edit to diff

![Argus listing of tracked filesystem roots](screenshots/linux-argus.png)

*Linux demo 01:18 - The demo selects the Test folder using its serial number. Your registered paths and numbers will differ.*

1. Register a disposable folder using the example above. Verify the daemon is active under `settings`.
2. In an editor, create `notes.txt` containing `Status: draft`. Save and close it. Allow a snapshot to be recorded, then replace `draft` with `reviewed` and save again.
3. From the main prompt enter `argus`. Choose the serial number shown for the folder. You can also use `argus 1` if it is currently item 1.
4. Select the file number for `notes.txt`. A directly registered file opens its own history without the folder selection step.
5. Look for the activity type, timestamp, change summary and available revision identifier. Enter the revision number to inspect its diff. In a typical diff a line beginning with `-` shows removed text and `+` shows added text. The expected change is from draft to reviewed.
6. Type `cat` to inspect the **current** on-disk contents. For a deleted file use an available historical diff. Use `back` to return through the views or `home` for the main prompt.

![File selector for the Test folder in Argus](screenshots/linux-folder.png)

*Linux demo 02:14 - The folder contains 1.txt. Enter its row number to open the revision timeline.*

![Two revisions of 1.txt in the Argus timeline](screenshots/linux-timeline.png)

*Linux demo 02:14 - The recorded file is 1.txt. Revision 2 adds a line. The separate notes.txt exercise above illustrates a replacement.*

A minus line shows what was removed. A plus line shows what replaced it. A label such as `L1:C1` points to line 1, column 1.

| In file history | Effect |
|---|---|
| `n` or `next` | Next page of revisions, up to 15 per page. |
| `p`, `prev` or `previous` | Previous page. |
| `cat`, `c`, `view` or `content` | Show current readable content. |
| A displayed revision number | Inspect the recorded changes or request the available Git diff. |

Filesystem events and snapshots have different timing. The periodic snapshot interval defaults to **300 seconds**. Several rapid saves can collapse into a single comparison. A first observation, binary file or missing baseline can lack a useful line diff. Window overlap is evidence of foreground activity, not proof of who made a change. Argus is an inspection tool. Keep independent backups for recovery.

### Why events, files and revisions differ

- **File count vs. edit count** — The folder view can include files currently on disk even when no event was observed. A listed file alone does not establish when you edited it. The file view combines observations with available revision data and can reconcile changes when opened.
- **Time and line numbers** — A recorded change can predate the corresponding snapshot. A diff like `L12:C5` refers to line 12 and its first non-whitespace character at column 5. Removed lines use the older version's line numbers. Added lines use the newer version's. A short preview can omit later changes, so select the revision number for the full comparison.
- **Current contents** — `cat` reads the current disk file as UTF-8 text. Use it for a text file. Open binary documents with the appropriate viewer. Argus cannot show the current contents of a deleted file.
- **Watcher filters** — The filesystem watcher ignores path components `.git`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `node_modules`, `.sentience`, `.venv`, `venv`, `.tox`, `.eggs`, `dist`, `build` and `.cache`. It also filters suffixes `.pyc`, `.pyo`, `.swp`, `.swo`, `.swn`, `.tmp`, `.temp`, `.bak` and `.lock`, names ending in `~` and names beginning with `.#` or `.goutputstream`.
- **Different filters for different operations** — For example, saving `draft.tmp` may produce no watcher event even when a folder scan can see it. Shadow Git, the recursive file listing and filesystem notifications use different filters. Keep private items outside authorized paths.

**A focused recovery exercise** — If you accidentally replace a paragraph, open `argus` → the registered folder → the document → the relevant revision. Identify the removed lines and compare them with `cat`. Copy only the required text into a separate recovery file, inspect it, then decide whether to update the original. There is no interactive Argus restore command.

## Window history

Foreground tracking samples the active application and title, normally about once per second. Consecutive observations can form a session. Titles may contain document names, browser tabs or personal information. The duration indicates foreground time and can include idle time.

| Command | Alternatives | How to use it |
|---|---|---|
| `window all` | `1`, `view all` | View the last 45 days of available sessions, up to 5,000 rows. Enter refreshes at the view prompt. |
| `window filter` | `2`, `range`, `time` | Enter bounds or an inline range. Up to 10,000 rows can be returned. |
| `window delete` | `3`, `delete history` | Choose `1` for all recorded sessions or `2` for an inclusive range. Review carefully and type uppercase `DELETE` to confirm. Any other confirmation cancels. |

In a scrollable table use **↑**, `k` or `p` to move up one row and **↓**, `j` or `n` to move down one row. The scrolling viewer recognizes `q`, Esc, Enter and Ctrl+C as exit keys. Use `q` to leave the scrolling view, then `back` to leave the prompt. For a short table the viewer skips scrolling and takes you straight to the prompt.

![Foreground application history with titles, timestamps and durations](screenshots/linux-window.png)

*Linux demo 02:29 - The recording shows individual application sessions. Check their start and end times before using a date filter.*

### Time examples

Use 24-hour local time. Replace the dates with dates for which you have records.

| Input at Start | Input at End | Meaning |
|---|---|---|
| `09:00 - 11:30` | Skipped | This morning. Keep spaces around the separator. |
| `2026-10-10` | `2026-10-10` | One complete day. |
| `2026-10` | `2026-10` | A full month. |
| `2026-10-10 22:00` | `2026-10-11 01:30` | Across midnight. Include the date at each end. |
| `2026-10-10 14:30:15` | Enter | From that second onward. |

The parser also accepts `YYYY/MM/DD` with optional `HH:MM` or `HH:MM:SS`, as well as `HH:MM:SS` alone. An end time of `10:15` includes that whole minute. A date-only end includes the entire day. A month-only end includes its last day. Blank Start allows an open lower bound in the filter. For deletion you must give both bounds.

**Example with a known session** — If `window all` shows a session from 09:55 to 10:15, try `window range` → `10:00 - 10:05`. The session still appears because the ranges overlap. To practice the deletion menu safely, enter `window delete` → `range` → `10:00` → `10:05` and decline the final confirmation. `delete by range` is another name for `range`. The alternative `1`, `all` or `delete all` targets all stored sessions, including any outside the default view.

You can also use ` to ` between two full timestamps. If the table is empty, try a wider interval. For deletion, enter the start and end separately. Preview the same range with `window filter` first. Deleting sessions does not disable future monitoring.

**Range deletion** removes every overlapping session in full. A session from 09:55 to 10:15 is entirely removed by a 10:00-10:05 deletion. Check the count before confirming.

### Platform setup

- **Windows** uses the User32 foreground window API. Open `settings window` for the explanation. Switch between two applications for several seconds, then check `window all`.
- **Linux** uses GNOME session queries with `gdbus` or X11 queries with `xprop` where available. On GNOME Wayland, `settings window` displays the Looking Glass procedure. Alt+F2 → `lg` opens it. The guide shows `global.context.unsafe_mode = true` and `global.context.unsafe_mode = false` in its evaluator. Enabling unsafe mode relaxes desktop protections beyond Sentience. Leave it off if you do not accept that risk. If temporarily enabled, restore `false` afterward. These expressions belong in Looking Glass.
- `settings window` is an information screen. Use [daemon control](06_SETTINGS_AND_TROUBLESHOOTING.md#settings) to stop collectors as a group.

## Ask the agent about recorded activity

First verify the records manually. Then open a chat, type `/enable` → `yes`, and choose `1` for Argus, `2` for window history or `3` for both. Check `/box`. Try these requests independently.

![Agent history access selection and confirmation for both sources](screenshots/linux-history.png)

*Linux demo 05:25 - After confirming access, the demo selects 3. The green line confirms that both Argus and window history are enabled for this chat.*

- “Which files were modified in my demo folder today between 09:00 and 11:00? Give timestamps.”
- “Show only the latest recorded line changes for notes.txt. Include the revision time.”
- “Which application was in the foreground yesterday between 14:00 and 14:15? Separate recorded time from guesses.”

The history tool can filter by source, dates, path, application and event types such as created, modified, deleted, renamed or moved. Its relative look-back is capped at 45 days. Ask for explicit dates when precision matters. Compare the answer against `argus` or `window filter`. Type `/disable` when finished. This revokes chat history access while leaving the stored activity available for inspection.

### Ask about editing time and follow up

1. Choose `/enable` → `yes` → `both`. The source names `argus` and `window` or `windows` also work individually. The label “Windows logger” refers to window activity on both platforms.
2. Ask “Which files did I create and modify in Notes yesterday?” Include the exact path when two folders share a name.
3. Follow up with “For notes.txt, show only the exact line changes for the last edit.” The runtime can reuse up to six earlier history-related requests when interpreting a follow-up. If the scope is unclear, repeat the date and path.
4. Ask “How long was notes.txt open yesterday between 9 am and 11 am? Include the matching window titles.” Check both the revisions and the window sessions. A filename in a title can match a different document with the same name. Sessions without that filename can be missed. Foreground time cannot establish continuous typing.
5. For a narrow check, use `/enable` → `yes` → `2`, then ask only about application sessions. Earlier source-dependent answers can be withheld from later model requests when their sources are disabled.

The automatic history parser understands expressions such as “today”, “yesterday”, “past 3 days”, “10 October 2026” and “between 2 pm and 4 pm”. “This week” and “last week” can both mean a rolling seven days, while “last month” can mean the preceding 30 days. When several dates appear, automatic extraction can favor the last one. For a precise multi-day window check, use `window filter` with two full dates.

**Platform difference** — Windows accepts a case-insensitive filename match in a window title, including browser and terminal titles. Linux additionally looks for a recognized editor session. A terminal title showing just a directory or a filename may therefore give no match. If you have two projects with `main.py`, report the uncertainty and inspect the relevant window times manually.

[Previous · Conversations and files](03_CHAT_AND_FILES.md) · [Next · Skills, Boss and connectors](05_SKILLS_AND_CONNECTORS.md)
