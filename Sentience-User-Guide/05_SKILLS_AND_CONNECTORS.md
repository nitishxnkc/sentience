[User guide](00_START_HERE.md) / 5

# Skills, Boss and connectors

Use **Skills** for repeatable tasks, **Boss** for lasting preferences and **Connectors** for access to external accounts. Instructions alone do not grant file permissions, install software or authorize external services.

## Skills

For example, a release editor might want every change summarized under “User impact”, “Required action” and “Known limitations”. Save that pattern once and apply it in the chats where it helps.

| Main command | What to do |
|---|---|
| `skills list` or `skills 1` | Inspect names and numbers. At the list prompt enter a number, `open <name>`, `view <id>`, `show <id>` or `cat <id>`. Use `r` or `refresh` to redraw. |
| `skills open <number>` or `skills view <name>` | Read the skill. Press Enter to leave or type `edit`, `e`, `write` or the configured editor command to change it. Save and close the editor. |
| `skills add`, `skills new` or `skills 2` | Enter a name. Sentience opens a Markdown template in your editor. |
| `skills remove`, `skills delete` or `skills 3` | Select the current numeric ID and confirm with `y` to remove the registered skill. Check the list again because numbers can change. |

### Build and test a skill

![Six built-in skills and their numeric IDs](screenshots/linux-skills.png)

*Linux demo 06:42 - The demo chooses skill 1, Word Documents. Use the numbers in your own installed list.*

1. Check `settings editor` and make sure that the editor is installed. For editors that return immediately, choose a command that waits for the file to close, such as `code --wait` if available.
2. Type `skills add` and name it `Release Review`. Choose a distinct name so you do not reuse an existing Markdown file.
3. Replace the placeholder text with the example below. Save the file and close the editor. The first ordinary line supplies the description.

```markdown
# Skill: Release Review

## Description
Turn change notes into a short release announcement.

## Instructions
1. Use only facts in the supplied change notes.
2. Use the headings User impact, Required action and Known limitations.
3. If the notes omit something, say “Not specified”.
4. Keep the announcement under 120 words.
```

4. Return home and type `skills open Release Review` to check what was saved. If you still see placeholders, type `edit` and save again.
5. Open a chat and enter `/skills add Release Review`. Check `/box`. Ask “Summarize these changes. The search box now accepts dates. Existing filters stay the same.”
6. Check the headings and whether missing facts are labeled correctly. Use `/skills remove Release Review` to detach it from that chat. Use the main-menu removal command only to remove the registered skill.

![Word Documents instructions and editor prompt](screenshots/linux-skill-view.png)

*Linux demo 06:42 - Enter edit to open the selected skill. The recording uses nano on Linux. The editor on Windows may differ.*

The built-in skills cover **Word Documents**, **Markdown Files**, **Text Files**, **PDF Files**, **Code Generation** and **File Creation**. Words like “PDF”, “refactor” and “save as” can select relevant guidance automatically. Custom skills with matching trigger terms can also be selected. Explicit attachments are visible in `/box`. Keep instructions short because the combined skill guidance is truncated to 7,500 characters.

### Practice each built-in skill

Enter `/skills add` followed by the exact name below, for example `/skills add Markdown Files`. Then submit the example message. Keep Write disabled for practice. When finished, enter `/skills remove Markdown Files` or use the matching name for the selected skill.

| Skill | Sample message | Check the response |
|---|---|---|
| Word Documents | “Draft the content of a Word document announcing a Friday release. Include a heading and three checklist items. Show it here.” | Check the heading and list before requesting a DOCX file. |
| Markdown Files | “Format these release notes as Markdown with a heading, a table of changes and a checklist.” | Preview the Markdown and check column alignment. |
| Text Files | “Convert this list to plain text, one item per line, with no formatting.” | Check for unwanted bullets or code fences. |
| PDF Files | “Prepare a one-page PDF outline for a refund policy. Mark missing deadlines as unknown.” | Check wording and page length before authorizing output. |
| Code Generation | “Explain why this function fails on an empty list and propose a test here.” | Supply the function and review the proposed fix. |
| File Creation | “Plan a workspace with notes.md and tasks.txt. Show paths and proposed contents only.” | Review the target folder and filenames before granting Write. |

**Managing a custom skill** — `Release Review` becomes `release_review.md`. Punctuation is stripped and runs of spaces or hyphens become underscores. Similar names can point at the same file. To update an existing skill use `skills list` → `open Release Review` → `edit`, then save, close and refresh with `r`. Removing a registration can leave the Markdown file on disk. Built-in definitions may be replaced during upgrades, so keep customized instructions in a separately named skill.

## Boss

Boss stores general instructions and learned preferences in `boss_skills.md` under the configured skills directory. A preference can influence future conversations. Keep task-specific facts in the relevant chat instead.

- `boss read`, `boss 1` or `boss r` opens the current rules for inspection.
- `boss edit`, `boss 2`, `boss write` or `boss rw` opens the file in the preferred editor. Edit or remove a specific preference, save and close. Reopen `boss read` to verify. Preserve unrelated rules.
- `/learn` inside a chat switches learning on for that session. Look for `[learn:on]`. A second `/learn` switches it off. Ordinary chat saving is independent of learning.

**Try it** — Turn on `/learn` and send “Please learn that I prefer dates in YYYY-MM-DD format.” Look for a saved-memory message. Turn learning off, enter `/home` and inspect `boss read`. Start a new chat and request a sample date to test the preference.

**Correct a remembered preference** — If the current rule says “Use US date formatting”, use `boss read` to locate it. Open `boss edit`, change just that line, save and close. Verify the result with `boss read` and test in a fresh conversation. To forget one preference, delete only its line in the editor. There is no `boss delete` subcommand.

The session gate ignores learning messages longer than 12,000 characters. Duplicate or equivalent preferences may be skipped. A saved preference belongs to the shared Boss file. Disabling learning stops new learning for the session but leaves that file in use.

The review requires an explicit message containing the word `learn`. Negated requests such as “do not learn” are excluded, and long or sensitive requests may be rejected. Review can use the selected model and existing profile. Avoid secrets or confidential details. If nothing was saved, check the learning indicator and try one short, specific preference. For direct control, edit the file through `boss edit`.

## Connectors

Connect only services you intend to use. Connector credentials use the OS credential vault through `keyring`. The connection list and status are separate from the stored credentials. A model needs tool support to use connected services. Searches can transmit queries and return private information to the conversation without a separate confirmation.

| Main command | Action |
|---|---|
| `connector list` or `connector 1` | Inspect connected services, provider, account and status. |
| `connector add` or `connector 2` | Choose `1` Gmail, `2` Calendar, `3` Flights or `4` Trains. The service names `gmail`, `calendar`, `flights` and `trains` also work. |
| `connector edit`, `connector reconnect` or `connector 3` | Select an existing service, replace credentials or repeat consent. |
| `connector remove`, `connector disconnect` or `connector 4` | Choose the current service ID and confirm disconnection with `y`. |
| `connector test` or `connector 5` | Choose a connected service. Wait for a successful check before using it in a chat. |

**Service numbers differ between menus.** Add uses the catalog order above. Test, edit and remove use the current connected list. Always read the service label. After setup, use `home` → `agent` and make requests in ordinary language. Tool names below explain what the model can do.

![Connector management and the four services in the Add menu](screenshots/linux-connectors.png)

*Linux demo 07:02 - The first selection, 2, opens Add service. The next selection, 1, chooses Gmail.*

### Google sign-in for Gmail and Calendar

1. In a Google Cloud project, enable the Gmail API, Google Calendar API or both, depending on your needs. Configure the OAuth consent screen. If the app is in testing, include your account as a test user.
2. In [Google Cloud Credentials](https://console.cloud.google.com/apis/credentials), create an OAuth client of type **Desktop app**. Download the client JSON and store it privately. Use the same client for both services.
3. Enter `connector add` → `1` for Gmail or `2` for Calendar. If no client is stored, choose `1` to pick the JSON, `2` to enter its path or `3` to cancel. Never paste the JSON into chat.
4. Review the requested permissions. Confirm sign-in with `y`, use the browser on the same computer and return to the terminal. The callback listens on a temporary loopback port with a 180-second timeout.
5. Run `connector test` and select the service. Gmail can show the account and message count. Calendar can show the primary calendar name. Repeat Add for the other service if desired. The authorization can include earlier scopes.
6. If consent fails, check API enablement, client type, account eligibility and the local browser callback. Use `connector reconnect` if the saved grant lacks a permission.

![Gmail requirements and the Desktop OAuth JSON prompt](screenshots/linux-google.png)

*Linux demo 07:02 - The demo reaches the client JSON picker. Choose 2 for manual path entry or 3 to go back.*

### Gmail

Gmail requests account identity, read-only mailbox access and send access. The `search_gmail` tool can retrieve 1–10 messages per request, with a default of five. Reading does not mark messages read.

- **Find messages** — “Search Gmail for `is:unread newer_than:7d`. Show the three most recent subjects and senders.”
- **Draft only** — “Write a reply here for me to review. Do not send it.” This is conversational drafting. The integration has no dedicated Gmail draft-saving tool.
- **Send** — Supply the exact recipient, subject and body. When `send_email` displays the preview, verify all fields. Only uppercase `SEND` at the confirmation prompt approves delivery. Any other response cancels. For a practice run, cancel. After a real send, check the returned result and Sent folder before retrying.

### Google Calendar

The `create_calendar_event` tool requests event access. Ask “Prepare a 30-minute event called Demo review on [date] at 10:00 in Europe/London, with no attendees.” Substitute a real future date. Supply an explicit timezone, as the tool defaults to `Asia/Kolkata` when one is omitted.

Check the title, date, start, end, timezone, notes and attendees in the preview. Only uppercase `CREATE` approves creation. Cancel by entering anything else. After creation verify the event link or calendar entry. This chat tool covers event creation. Use Calendar itself for later edits or cancellation.

### Flights

1. Obtain an app key and secret for the [Amadeus developer](https://developers.amadeus.com/) test environment.
2. Enter `connector add` → `3`. Enter the API key and then the secret at its hidden prompt. Run `connector test`. A successful test verifies sandbox authentication.
3. Ask “Find flights from DEL to BOM on [YYYY-MM-DD] for two adults in INR with a maximum price of 15000.” Substitute a future date. You can provide city names or airport codes. The search accepts 1–9 passengers, currency and an optional maximum price.
4. Check origin and destination codes and compare the returned offers. This implementation queries **Amadeus sandbox data**. Results can be incomplete and cannot be booked through Sentience. Confirm live fares separately.

### Trains

1. Obtain a [RailCore](https://railcore.tech/developers) API key with `stations:read` and `journeys:read` permissions.
2. Enter `connector add` → `4` and provide the key at the hidden prompt. Run `connector test`. The test checks station lookup. A journey query also needs the journey permission.
3. Ask “Find trains from New Delhi to Mumbai Central on [YYYY-MM-DD]. Show the station codes and departure times.” Check that the matched stations are correct. Use exact station codes if names are ambiguous.
4. The shared `search_tickets` tool provides read-only Indian rail information with up to ten returned train entries. Confirm availability and purchase separately through the booking service.

**Travel search limits** — A flight search defaults to one adult and USD when the request omits them. The client extracts up to ten offers with carrier, flight number, segment endpoints, times, stop count and price where returned. Ask “Show each connection and compare total prices in the same currency.” For trains the client uses the first station match, so repeat the route with more specific station names if the codes look wrong. A suggested booking link is an external handoff.

### Disconnect and recover

**Example reconnect sequence** — Enter `connector list` and locate the account. At the connector menu use `test` → `gmail`. If read access is missing, choose `reconnect` → `gmail`, review requested permissions and repeat `test`. Edit and Test accept a service name or the connected row number. Remove requires the numeric row. To practice without disconnecting, choose `remove` → the row → `n`.

Use `connector remove` and check `connector list`. Gmail and Calendar share Google credentials while either is connected. To revoke account-side access, use the provider's account controls as well. Disconnecting cannot undo email delivery, calendar events or earlier data transfers. If a request times out after approval, verify the external account before repeating it.

[Previous · Activity and access](04_ACTIVITY_AND_ACCESS.md) · [Next · Settings and troubleshooting](06_SETTINGS_AND_TROUBLESHOOTING.md)
