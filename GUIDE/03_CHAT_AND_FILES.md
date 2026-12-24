[User guide](../START_HERE.md) / 3

# Conversations and files

## Create or resume a conversation

At `sentience >` type `agent`. Choose **`2`, `new` or `create`** to create a chat. For an existing conversation choose **`1`, `continue` or `resume`** and enter the current Chat ID from the table.

1. **Name** — Use a recognizable name such as `Release notes review`. Enter accepts a generated name.
2. **Modes** — Enter `1` Chat, `2` Reasoning, `3` Code or `4` Embedding. Combine choices with commas, for example `1,3` or `chat,code`. Enter defaults to Chat. Include at least one conversational mode. Embedding alone cannot answer.
3. **Workspace** — Choose `1` for an existing folder path, `2` for a picker or `3` for none. With a folder, answer Read and Write separately. For read-only use `y` then `n`. Check [Archive permissions](04_ACTIVITY_AND_ACCESS.md#archive) separately.
4. **Starting model** — Only enabled conversational modes with assigned candidates are offered. Pick a mode and a model if asked. Enter accepts the first choice. Sentience automatically uses a sole candidate and attempts to restore the saved selection on resume.
5. **Conversation** — Send a message with Enter. Inspect `/box` before sharing data. A saved conversation can include past messages, active skills, attached text, retrieved passages and information returned by tools.

If no eligible model appears, return home and configure [routing](02_MODELS_AND_PRIVACY.md#routing). To use a task you left out when creating a chat, start a new one with that mode enabled.

![New chat name, Chat mode, no workspace and preferred model prompt](screenshots/linux-new-chat.png)

*Linux demo 04:00 - The demo names the chat test, enables Chat and chooses 3 for no workspace. Two online candidates appear in this example.*

## Slash command reference

![Agent session header with the current model and chat commands](screenshots/linux-chat.png)

*Linux demo 04:25 - The left column reports workspace, skills, files and local data. The right column lists slash commands.*

Use these at `agent [name] >`. Plain words such as `home` can be sent to the model here. The slash matters.

| Input | What happens |
|---|---|
| `/help` | Show the short in-chat command list. |
| `/box` | Show the current chat, modes, model, available context information, workspace permissions, skills, files and local sources. |
| `/multi` | Begin a multiline draft. Enter each line separately. |
| `/send` | On a line by itself in a draft, submit the assembled message. |
| `/cancel` | On a line by itself, discard the draft before submission. |
| `/model` | Select an eligible mode if prompted, then an assigned model. Saves the choice for this chat. |
| `/add` or `/add <path>` | Attach a single file. With no path, `1` opens the picker and `2` asks for a path. |
| `/files` | Show attachment paths, full-file handling or PDF passage count and embedding model. |
| `/remove` or `/remove <number or name>` | Detach a file and **erase prior chat messages**. Use `/remove` alone to see numbered choices. A unique partial name or exact path also works. |
| `/change` | Choose `1` path, `2` picker, `3` clear workspace or `4` cancel. Changing the path or permissions **erases the transcript and all attachments**. |
| `/enable` | Confirm with `yes`, then choose `1` Argus, `2` window history, `3` both or `4` neither. This replaces the selected sources. Declining clears the selection. |
| `/disable` | Revoke both history sources for this chat. Background collection and separate file grants are managed elsewhere. |
| `/skills` | Show available skills and toggle one by number or name. Use `back` to leave unchanged. |
| `/skills add <name>` | Attach a skill explicitly. Omit the name for a selection prompt. Example `/skills add Review`. |
| `/skills remove <name>` | Detach a skill from this chat while keeping the installed copy. A number or ID also works. |
| `/learn` | Toggle session learning. While enabled, an explicit message containing the word `learn` can save a preference in Boss. |
| `/clear` | Redraw the chat screen, preserving stored messages. |
| `/back` | Return to the agent menu. Ctrl+C or end of input at the chat input prompt also returns there. |
| `/home` | Jump to `sentience >`. Use `exit` there to close the application. |

While a model is responding, press **`q`** when the waiting prompt offers it. Stopping the wait cannot undo a file operation or external action already completed. Check the result before retrying.

**Prompt shortcuts** — At the new workspace question `path`, `picker` and `none` or `skip` select the three options. At that particular question `back` also continues without a workspace. At the later `/change` menu, `back` or `cancel` leaves the workspace unchanged. Use `3` there to clear the workspace. In the `/add` menu `picker` and `path` match options 1 and 2, the reverse of the workspace menu. At `/remove` type `back` or `cancel` to leave the file attached.

### Switch modes and interpret the status panel

**Example** - In a chat with only Chat and Code available, Code appears as option 2, even though it was option 3 during setup. Follow the current list.

1. Configure Chat and Code routes. Create a conversation with `1,3`, `chat,code` or `chat,coding`. The mode prompt also accepts semicolons between selections and removes duplicates. Check the saved modes because unrecognized entries can be skipped.
2. Enter `/model`, choose the displayed mode number or name and select an eligible model. When only one mode or model is available its question can be skipped. A model can be chosen by number, exact name or model ID. A bad model choice can select the first candidate, so verify the confirmation before sharing information.
3. Enter `/box`. **Max** is the reported context ceiling. **Loaded** is the runtime's active capacity when available. **In** and **out** describe the latest reported prompt and answer token counts. For example, 1,024 in and 512 out against 8,192 loaded is 18.75% of that capacity. Missing figures mean the provider did not report them.
4. Return with `/back`, choose `continue` and select the conversation again. Expect the saved model if still eligible. If an automatic fallback succeeded, the replacement becomes the saved selection. Use `/model` again to return to the original.

A stopped request can leave “Response stopped by user” in the transcript. If a previous request ended without an answer, Sentience can add a failure entry on resume so that the next message starts a new turn. Restate the original request only after checking for side effects.

### Compose a longer request

Type the following as four separate lines. Only the middle two lines become the message.

```text
/multi
Compare the two plans below and identify the cheaper one.
Plan A costs 10 per month. Plan B costs 96 per year.
/send
```

Expect a comparison of 120 and 96 per year. To abandon the draft, use `/cancel` in place of `/send`.

## Choose how to give the chat a file

| Need | Use | Consequence |
|---|---|---|
| Repeated access to a working folder | Chat workspace | File tools can operate in the approved folder while access is granted. |
| One short document in the conversation | `/add` with text, code, Markdown or DOCX | Extracted text is stored with the chat and included in requests, subject to context limits. |
| Questions about a longer PDF | `/add` with a PDF | Sentience builds a searchable passage index and retrieves relevant excerpts. |
| Ongoing access or history across chats | Main menu `archive` | Saved grants are independent of this chat. |
| Past changes or application usage | `/enable` | The model can query selected recorded sources. Collection must already have captured the activity. |

### Supported file types

The document reader recognizes the following groups. A supported format still needs permission and readable content.

| Group | Extensions or names |
|---|---|
| Text and documentation | `.txt`, `.md`, `.rst`, `.tex`, `.adoc`, `.log` |
| Document formats | `.docx` and `.pdf` have dedicated readers. PDF attachments use retrieval. |
| Source code | `.py`, `.js`, `.ts`, `.jsx`, `.tsx`, `.java`, `.kt`, `.go`, `.rs`, `.rb`, `.php`, `.c`, `.h`, `.cpp`, `.hpp`, `.cs`, `.swift`, `.lua`, `.r`, `.pl`, `.scala`, `.dart`, `.sql` |
| Web | `.html`, `.htm`, `.css`, `.scss`, `.sass`, `.less`, `.vue`, `.svelte` |
| Data and configuration | `.json`, `.yaml`, `.yml`, `.toml`, `.xml`, `.csv`, `.tsv`, `.ini`, `.cfg`, `.conf`, `.env`, `.vim`, `.dockerfile`, `.gitignore`, `.editorconfig` |
| Shell scripts | `.sh`, `.bash`, `.zsh`, `.fish`, `.bat`, `.ps1` |
| Special filenames | `Dockerfile`, `Makefile`, `Rakefile`, `Vagrantfile`, `Gemfile`, `Procfile`, `Justfile` |

The reader also attempts plain text for extensionless files. The writer checks specific extensions and names. Avoid attaching configuration files that contain secrets. For spreadsheet data, export a small, reviewed CSV or TSV. The reader has no dedicated XLSX or PPTX parser. OCR is used for PDF pages without extracted text.

### Read and write in a workspace

Try a disposable folder containing a sample `notes.md` with two tasks. Start a read-only chat for that folder. Ask one request at a time.

- “List the files in this workspace. Do not modify anything.”
- “Read notes.md and quote the two tasks exactly.”
- “Draft a checklist here in the conversation.”

The model can request `list_files` and `read_file` when permitted. These are tool names, not commands to type. Check that the answer matches the sample file. A model without tool support may respond without actually reading the file.

**When a path is ambiguous** — Without a workspace, a relative path can resolve against a single readable or writable Archive directory. With several roots or a single registered file, provide an absolute path. A path resolving outside the approved roots is rejected. Existing Archive exclusion patterns can also prevent access.

**When a listing looks incomplete** — A recursive listing skips `.git`, `node_modules`, `.venv`, `venv` and `__pycache__`. It stops at 500 files per root and truncates the combined result at 30,000 characters. Ask “List just the files in the reports subfolder” instead of repeatedly asking for the entire tree. A skipped listing entry does not revoke access to its contents.

For writing, start a separate test chat with Read and Write enabled. Ask “Create a new file checklist.md in this workspace with the two tasks. Leave notes.md unchanged.” Open the output and inspect it. Relative paths use the workspace when present. With multiple approved roots use an absolute path to avoid ambiguity.

**Write access includes replacement and deletion.** The `write_file` tool can create parent folders and replace supported text, code, Markdown, DOCX or PDF files. Its input limit is 1,000,000 UTF-8 bytes. DOCX and PDF output is generated from text, so complex original formatting may be lost. The `delete_file` tool can permanently remove one existing file, including a file outside the text formats, within a writable grant. It refuses directories. Do not count on a second confirmation. Keep originals backed up.

### Practice creating and deleting a file

Use an empty, disposable workspace with Read and Write enabled. Check its absolute path with `/box`. These are messages to the agent.

| Request | What to verify |
|---|---|
| “Create demo-only.txt containing the single word orange. Stop if the file already exists.” | Open the file yourself before continuing. |
| “Replace orange with blue in demo-only.txt. Leave every other file alone.” | Use a second read to verify the saved content. The write tool replaces the whole file. |
| “Delete only demo-only.txt from this workspace.” | This is a real deletion request. Use it only for the sample you created. Verify the path disappeared. |
| “List the remaining files.” | Check that unrelated files were left alone. |

A request to produce instructions or draft text in chat does not require Write. Keep Write off for a discussion of proposed edits.

### Attach a short document

For example, `policy.pdf` should show PDF retrieval and a passage count. `notes.md` should show Full file.

Enter one of the following in chat, using an existing path on your computer.

```text
/add "C:\Demo Files\notes.md"
```

```text
/add /home/user/demo/notes.md
```

Check `/files` for **Full file**. Ask “List the deadlines in notes.md and quote their source lines.” Full-file attachments must have extractable text, be at most 1,000,000 bytes and yield at most 100,000 characters each. Several files can compete for context. Attach only what you need. Use a fresh chat for an updated copy if you need to preserve the old conversation.

**Updating an attachment** — The chat stores extracted text or indexed passages at the time of `/add`. Editing the disk file alone leaves that copy unchanged. Run `/add` again with the same absolute path to update the stored copy without detaching it. Old messages may still quote earlier text. To compare independent versions, attach distinct filenames.

There is also a **shared 100,000-character budget** for full-file content per request. For example, two 70,000-character files can pass individual checks while only part of the second fits. Ask about one file at a time, shorten the inputs or use different conversations.

**Linux users** — If a file falls under a history-enabled Archive root, it can appear in `/files` yet be omitted from full-text or PDF context while Argus is disabled. Use `/enable` → `yes` → `1` only if you intend that access. This check happens when building the request. Check embedding privacy **before** `/add`.

## Ask questions about a PDF

1. Verify a conversational route and an [embedding route](02_MODELS_AND_PRIVACY.md#routing). Indexing sends extracted passages to the embedding service. Check that destination before adding the PDF.
2. In chat enter `/add` → `2` and supply the PDF path. Text extraction can use OCR for scanned pages. Check the reported passage count and embedding model.
3. Type `/files` and look for **PDF retrieval**. Ask a specific question, for example “In the refund policy PDF, what is the deadline for a damaged item? Give the page and quote the clause.”
4. Compare the answer with the original page. Retrieval ranks passages against the question and includes up to five matches within a 12,000-character result. A missed clause can change the answer. Ask separate questions about individual sections.
5. If search stops working after a model change, restore the embedding model that indexed the file or index a new copy in a fresh chat. The retrieval step uses available matching model IDs.

The PDF limit is 25,000,000 bytes and 4,000 passages per document. Split oversized documents. If extraction fails, check readability, encryption and OCR dependencies. A scanned document may take longer and OCR may misread numbers.

**Why a PDF can stop answering after a provider change** — Each successful index records the internal ID of the embedding model. Re-adding a provider may assign a new ID even when its display name is unchanged. Check `routing list` and run `/add` again for the same PDF. Sentience batches up to 32 passages at a time, tries eligible embedding candidates and replaces the old index after a successful pass. A chat created with Chat alone can use retrieval as long as the separate Embedding route works.

## Manage saved conversations

![Continue chat picker showing the saved model and context usage](screenshots/linux-resume.png)

*Linux demo 05:25 - The demo resumes chat 1. Confirm the name in the current list before you select a number.*

The Continue picker includes any previously archived chats, while `chats show` and `chats delete` use the active list. Match the name on the current screen. The main `archive` command manages files and directories. It does not archive conversations.

**Reading the Models column** — `chats show` may display “Standard Assistant” when no model summary is available for a row. To verify the model actually in use, enter `agent` → `1`, reopen that conversation and type `/box`.

- `chats show`, `chats list` or `chats 1` displays current conversation rows. Use `agent` → `1` to actually reopen one.
- `chats delete`, `chats remove` or `chats 2` opens deletion. Enter a single displayed ID or comma-separated IDs such as `2,5`. Check the names in the confirmation and type `y` only to permanently delete them. Use `back` at selection or decline the confirmation to cancel.
- List again after deleting. The display numbers close gaps. Never reuse an old number without checking.

The confirmation names the selected chats. Press Enter to cancel.

## What changes your data

Choose `4` to cancel. Choosing `3` when a workspace exists clears the conversation context and its attachments.

| Action | What to expect |
|---|---|
| `/clear`, `/back`, `/home` | Stored conversation remains available. |
| `/disable` | Removes history access and limits reuse of source-derived context. Earlier replies may remain visible. |
| `/remove` | Removes the chosen attachment and clears stored messages. Other attachments remain. |
| `/change` with a different folder or permissions | Clears stored messages and all added files for this chat. Choosing identical settings leaves them in place. |
| `chats delete` | Removes selected conversations. It cannot recall content already sent to services. |

Detaching a document or clearing the chat workspace leaves the original disk file in place. Start another chat if the original history matters.

[Previous · Models, routing and Sentinel](02_MODELS_AND_PRIVACY.md) · [Next · Activity and access](04_ACTIVITY_AND_ACCESS.md)
