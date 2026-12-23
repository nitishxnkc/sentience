[User guide](00_START_HERE.md) / 2

# Models, routing and Sentinel

A **provider** is a service that runs models. A **model ID** tells that service which model to use. A **route** is the list of models you allow for a task. **Sentinel** applies privacy rules to chat requests. You need all three settings to agree.

For example, a chat can have two local models assigned and one online model stored. If its task policy is Strict Local, only the two local models are eligible. If both fail, fix the local service or deliberately change your policy.

## Sentinel

Enter `sentinel` at the main prompt. Inspect Active mode, Cloud allowed, Privacy scanning, Routing and Policy. Choose a number or name **inside** the menu. Reopen it to verify the saved value.

![Sentinel mode table and Hybrid status](screenshots/linux-sentinel.png)

*Linux demo 09:28 - The dot marks Hybrid. Review the status at the top before selecting another mode.*

| Choice | Intended use | What happens |
|---|---|---|
| `1` or `local` | Private conversations | Sentience rejects nonlocal chat models. Assign local candidates before starting a chat. |
| `2` or `hybrid` | Mixed local and online workflows, the default | Eligible online chat requests can proceed after local checks. The scanner can replace detected sensitive values with placeholders or redact them. |
| `3` or `cloud` | Deliberate use of cloud models without Sentinel filtering | Read the warning. The exact confirmation is `ENABLE CLOUD`. Any other response cancels. Prompts, files, history and tool results may leave the computer without these checks. |

**Understand the limits.** The scanner looks for patterns such as credential assignments and personal identifiers. It can miss information, including business context that matters to you. Hybrid may still send surrounding text. Cloud mode bypasses Sentinel checks and does not create a provider or populate missing task assignments.

Local is a chat policy. A custom endpoint labeled local can still be remote. Model discovery, PDF embedding, preference review and external connectors use separate request paths. For private work, verify the server address, configure **Strict Local for every relevant task**, use only local models for learning and avoid external services. Test with invented content.

## Providers

| Direct command | Menu alternatives | Result |
|---|---|---|
| `model add` | `1`, `add provider` | Register a local runtime or online API. |
| `model list` | `2`, `show`, `list providers` | Show providers, masked keys or URLs, model IDs and known context limits. |
| `model remove` | `3`, `delete` | Select a provider number and type `y` to remove it and its models. |

**Before re-registering** — Adding a provider with the same name, even with different capitalization, replaces the previous entry. Record your task assignments first. A failed discovery followed by an empty manual entry can leave a provider with zero models. Always check `model list` and `routing list` afterward. Removing a provider leaves its external account and downloaded models intact.

### Local server

1. Start your chosen runtime outside Sentience. Load or install a chat-capable model and enable the API server. Check its displayed port. Leave the server running.
2. Enter `model add` → `2`. Choose a preset below. For a different address choose `6`, enter a distinct name and supply a port or full API base URL.
3. Wait for discovery. If prompted for a manual ID, copy the exact ID from the runtime, including any tag. Manual registration cannot start a stopped server.
4. Return with `home` and inspect `model list`. Assign a route before starting `agent`.

| Number | Runtime | Preset base URL |
|---|---|---|
| 1 | LM Studio | `http://localhost:1234/v1` |
| 2 | Ollama | `http://localhost:11434/v1` |
| 3 | Jan | `http://localhost:1337/v1` |
| 4 | llama.cpp server | `http://localhost:8080/v1` |
| 5 | vLLM | `http://localhost:8000/v1` |
| 6 | Custom | A port such as `9090` becomes `http://localhost:9090/v1`. |

![Provider management and the Online API or Local Runtime question](screenshots/linux-provider.png)

*Linux demo 02:46 - The demo selects Online API. To follow the local setup, choose 2 at the add-type prompt instead.*

**Custom server example** — For a compatible local server on port 9090, enter `model add` → `2` → `6` → `Workshop Local` → `9090`. A blank name becomes `Custom Local`. A blank port uses 8080. If you enter a hostname instead of a port, supply the complete trusted URL including the required version path. Bare hostnames receive an HTTP prefix. This local form has no hidden key prompt.

For loopback discovery the client recognizes `localhost`, `127.0.0.1` and IPv6 `::1`, along with several private address ranges. An address on a private network can still point to another machine. Check who runs it before classifying the endpoint as local.

**Example check for Ollama** — Run one of these in the operating system terminal. An answer containing installed models means the server responds. An empty list means it has no advertised models. Connection refused usually means the runtime is stopped or listening elsewhere.

```powershell
Invoke-RestMethod http://localhost:11434/api/tags | Select-Object -ExpandProperty models
```

```bash
curl -fsS http://localhost:11434/api/tags
```

### Online API

1. Obtain a key from the provider account that has access to the required model. Check billing and usage limits. Do not paste it into an agent conversation.
2. Enter `model add` → `1`. Enter a provider name. The runtime has paths for Google/Gemini and Anthropic, plus OpenAI-compatible defaults for OpenAI, Groq, DeepSeek, Mistral and OpenRouter.
3. Paste the key at the hidden API key prompt. Leave the custom base URL empty for a supported default. For another compatible service, enter its trusted API base URL including any required version path. The compatible chat client appends `/chat/completions` when needed.
4. Inspect discovery. Enter an exact model ID if necessary. A service can support listing models while a particular model lacks chat, tool or embedding support.
5. Enter `home` → `routing add` → `1` → `2` → the online model number. Check the Chat policy allows online use. For a first test select Hybrid in `sentinel` and use a synthetic question. Unfiltered Cloud mode is optional.
6. Start `agent`, choose Chat and test a short message. An HTTP 401 or 403 usually warrants checking the key, endpoint and account permissions.

Provider keys are stored in the local `providers.json` configuration. Masked display does not protect the file itself. Keep it out of support bundles and source control. If a key leaks, revoke it with the provider and register the replacement.

### Discovery and API compatibility

**Check the destination before entering a key.** For an unrecognized online provider name with no base URL, the generic discovery branch can try OpenAI's model-list endpoint. Always supply the intended provider's verified API base when its default is uncertain. Correct a mistaken entry before continuing. Rotate a key if it went to the wrong service.

| Operation | What this client tries | Example diagnosis |
|---|---|---|
| Local discovery | Ollama `/api/tags` first, then compatible model lists such as `/v1/models` and `/models` | A custom server can support chat but offer no model listing. Enter its exact model ID manually. The local setup form has no API-key prompt. |
| Online discovery | Provider-specific branches include Google/Gemini, Anthropic/Claude, Groq, DeepSeek, Mistral, Together, OpenRouter, xAI/Grok, Cohere and Perplexity | Discovery alone does not ensure a chat adapter or compatible request format. For the Anthropic chat path use the provider name `Anthropic`. |
| Compatible chat | A custom base normally gets `/chat/completions` appended | With a local compatible service at `http://localhost:9090/v1`, the chat request goes to `http://localhost:9090/v1/chat/completions`. Avoid supplying the model-list URL as the base. |
| Embedding | Local Ollama uses `/api/embed`. Other adapters use `/embeddings` after base normalization | An explicit base ending in `/v1` can lose that suffix before the embedding path is appended. If chat works but indexing returns 404, compare the actual expected API path before changing routes. |

**Replace a provider deliberately** — First note the enabled tasks and candidate order in `routing list`. Run `model remove`, select the provider's current numeric row and review its name. Enter `n` to keep it or `y` to remove it. Register the replacement using `model add`, verify model IDs and restore each task independently. Reopen existing chats to check model selection.

**Try a privacy check with sample text** — In Hybrid, use a fictional address such as `alex@example.invalid` in a harmless message. Personal identifiers may be tokenized and restored locally in the reply. Credential patterns can be redacted instead. Full-file inputs whose filenames contain hints such as `.env`, `password`, `credential`, `secret`, `token`, `private` or `key` may be omitted from cloud context. This can also affect an innocent filename like `keyboard-notes.txt`. A readable answer alone cannot prove what the provider received. Use Local for confidential material.

## Routing

![Routing menu showing list, configure, edit and reset](screenshots/linux-routing.png)

*Linux demo 03:22 - Choose 2 to assign candidates. Choose 3 to change which group of candidates the task may use.*

Type `routing` to open the menu or use a direct command.

| Command | Choices | How to use it |
|---|---|---|
| `routing list` | `1`, `show`, `routes` | Inspect each task, local and online candidates, and active policy. |
| `routing add` | `2`, `set`, `configure` | Choose the task, then `1` local or `2` online. Enter model numbers in preference order, such as `3,1`. This sets that side's list. Include every candidate you want to retain. |
| `routing edit` | `3`, `policy`, `mode` | Choose the task and policy below. Review the resulting row. |
| `routing remove` | `4`, `delete`, `clear`, `reset` | Choose task, then `1` to clear local, `2` to clear online or `3` to clear both and reset the task policy to hybrid. Providers remain registered. |

### Task numbers

![Two online chat candidates selected in preference order](screenshots/linux-routing-add.png)

*Linux demo 03:38 - The demo selects online models 6 and 10, in that order. Use the numbers from your own model list.*

| Number | Task | Example use |
|---|---|---|
| `1` | `chat` | Summarize notes, compose a reply or answer a question. |
| `2` | `reasoning` | Compare options against several constraints or analyze a plan. |
| `3` | `code` | Explain source code or request an edit in a permitted workspace. |
| `4` | `embedding` | Convert PDF passages and questions to vectors for retrieval. Choose an embedding-capable model. You still need a conversational task for answers. |

### Policy numbers

![Chat task policy selection and Online Only confirmation](screenshots/linux-policy.png)

*Linux demo 03:45 - The recording chooses option 3 for Online Only. For the local exercise, select option 2 for Strict Local.*

| Choice | Eligible candidates |
|---|---|
| `1` Manual Choice, also `hybrid` | Both explicitly assigned lists. A failed request can move from one side to the other. |
| `2` Strict Local, also `local` or `strict` | Only local candidates. |
| `3` Online Only, also `online` or `cloud` | Only online candidates. Sentinel Local can still reject the chat request. |

**Example with fallback** — In `routing add` choose `3` for Code, `1` for Local and `2,1` if those are the two local code models you want. In `routing edit` choose `3` then `2`. Start a chat with modes `1,3`. Use `/model` to pick Code and the preferred model. If a request fails, Sentience tries other permitted candidates, preferring the same scope before crossing to the other scope when allowed. Cancellation stops this retry sequence. Review the model named in the response or `/box`.

**What counts as a failed attempt?** Connection failures, missing providers and even authentication errors can lead to another permitted candidate. Manual Choice can cross from local to online and the other way around. If you want neither an online attempt nor an online fallback, use Strict Local and Sentinel Local before submitting. A response that contains a poor answer still counts as a response. Switch models manually if needed.

**Keyboard alternatives** — At the provider type or route slot prompt, `2` means Local Runtime in `model add` but `1` means Local Models in `routing add`. Both local prompts also accept `local` or `l`. At the policy prompt `h` means Manual Choice, `l` means Strict Local, and `o` or `online-only` means Online Only. For candidate order, `2,1,2` keeps 2 then 1 once each. A number outside the displayed range rejects the selection.

**Example for PDF search** — Register a server that offers embeddings. Use `routing add` → `4` → `1` → the embedding model's displayed number. Use `routing edit` → `4` → `2` to keep embedding local. Check both Chat and Embedding rows. Follow the [PDF exercise](03_CHAT_AND_FILES.md#ask-questions-about-a-pdf).

### Remove a route without deleting a provider

For example, to retire an online Code fallback, enter `routing remove` → `3` → `2`. Check `routing list` for an empty online column and the retained local candidates. At the final selection `3`, `all` or `reset` clears both lists and returns the task to Manual Choice. Changes take effect on selection. Use `back` to cancel before that step.

[Previous · Getting started](01_GETTING_STARTED.md) · [Next · Conversations and files](03_CHAT_AND_FILES.md)
