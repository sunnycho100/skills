# openclaw-antigravity

## Description
Execute Antigravity (Google's AI coding IDE — a VS Code fork with Gemini/Cloud Code integration) via exec for AI-assisted coding, file edits, and chat tasks. Antigravity's `chat` subcommand opens the GUI and injects prompts into the IDE's chat panel. There is **no headless stdout mode** — it is a GUI-first tool. Use it to dispatch tasks into Antigravity's agent/ask/edit modes, or open files for the user to review.

---

## Installation

Antigravity is pre-installed at `~/.antigravity/`.

**Binaries:**
- `~/.antigravity/antigravity/bin/antigravity` — full binary
- `~/.antigravity/antigravity/bin/agy` — shell wrapper (calls the above)

Neither is in `$PATH` by default. Always use the full path:
```
~/.antigravity/antigravity/bin/agy <subcommand>
```

**Verify install:**
```bash
~/.antigravity/antigravity/bin/agy --version
# → Antigravity 1.107.0
```

---

## Architecture

Antigravity is a VS Code fork with a bundled language server (`language_server_macos_arm`) that connects to Google's Cloud Code endpoint:
```
https://daily-cloudcode-pa.googleapis.com
```

The language server runs as a background process and communicates over an internal HTTP API (CSRF-protected). Each open workspace gets its own language server instance.

**Key facts:**
- `agy chat "prompt"` — injects prompt into Antigravity's chat panel (GUI only)
- `agy chat` **does NOT output to stdout** — response appears in the GUI window
- Supports modes: `ask`, `edit`, `agent` (default: `agent`)
- Can add files as context with `-a <path>`
- Can read from stdin as a file (not a streaming prompt): `cat file.txt | agy chat "summarize this" -`

---

## Authentication

Antigravity uses Google authentication via the `antigravity_auth` provider (OAuth).

**Check auth status:**
```bash
# If auth is working, the language server will already be running
ps aux | grep language_server_macos | grep -v grep | head -2
```

If not authenticated, open Antigravity and run `Log in to IDE` from the command palette. Auth is stored persistently — once done, it persists across sessions.

---

## Usage

### Opening a file or folder in Antigravity

```bash
~/.antigravity/antigravity/bin/agy /path/to/file.py
~/.antigravity/antigravity/bin/agy /path/to/project/
```

### Chat (GUI-injected prompt)

```bash
# Send a prompt to Antigravity's chat panel (opens GUI)
~/.antigravity/antigravity/bin/agy chat "Your prompt here"

# Specify mode
~/.antigravity/antigravity/bin/agy chat "Refactor this file" --mode edit
~/.antigravity/antigravity/bin/agy chat "Explain what this does" --mode ask
~/.antigravity/antigravity/bin/agy chat "Fix the bug and run tests" --mode agent

# Add file context
~/.antigravity/antigravity/bin/agy chat "Review this code" -a ~/project/main.py

# Open in new window
~/.antigravity/antigravity/bin/agy chat "Your prompt" --new-window

# Reuse existing window
~/.antigravity/antigravity/bin/agy chat "Your prompt" --reuse-window

# Open a folder and inject a prompt
~/.antigravity/antigravity/bin/agy /path/to/project/ && \
  ~/.antigravity/antigravity/bin/agy chat "Summarize the codebase" --reuse-window
```

**Important:** The `chat` command exits immediately (code 0) after injecting the prompt into the GUI. It does not block or return the response. The user sees the response in the Antigravity window.

### Reading from stdin (as file content, not streaming prompt)

```bash
# Pipe file content as additional context
cat myfile.py | ~/.antigravity/antigravity/bin/agy chat "What does this code do?" -
```

Note: The `-` appends stdin as a file attachment, not as a streaming chat input.

---

## Using via exec tool in OpenClaw

### Send a task to Antigravity's agent

```yaml
exec:
  command: ~/.antigravity/antigravity/bin/agy chat "Create a FastAPI server with user auth" --mode agent --new-window
```

### Open a project and start a task

```yaml
exec:
  command: |
    ~/.antigravity/antigravity/bin/agy /Users/sunny/myproject/
    sleep 2
    ~/.antigravity/antigravity/bin/agy chat "Add unit tests for all functions in utils.py" --mode agent --reuse-window
```

### Non-blocking dispatch (fire and forget)

Since `chat` exits immediately, it's safe to use without background (`&`):
```yaml
exec:
  command: ~/.antigravity/antigravity/bin/agy chat "Fix all TypeScript errors" --mode agent
  # No PTY needed, exits immediately, response is in GUI
```

---

## Real tested examples

### Example 1: Basic chat dispatch (tested 2026-03-12)
```bash
~/.antigravity/antigravity/bin/agy chat "say hello and introduce yourself in one sentence" --new-window
# Exit code: 0 immediately
# Result: Prompt injected into Antigravity's chat panel; response appears in GUI
```

### Example 2: Version check
```bash
~/.antigravity/antigravity/bin/agy --version
# → Antigravity 1.107.0
```

### Example 3: Checking language server is running
```bash
ps aux | grep language_server_macos | grep -v grep | head -2
# Shows processes with: --cloud_code_endpoint https://daily-cloudcode-pa.googleapis.com
```

---

## Limitations

1. **No stdout/headless output** — `agy chat` injects into GUI, does not return text. If you need programmatic output, you'll need to monitor files or use a different approach.
2. **GUI required** — Antigravity must have a display available. Does not work in pure headless server environments.
3. **No `--wait` for chat** — The `chat` subcommand does not support `--wait`. It always exits immediately.
4. **CSRF-protected API** — The internal language server HTTP API requires a CSRF token from the process arguments. Direct API calls are not documented and not reliable.
5. **No PTY needed** — `agy chat` does not need `pty: true`. It's a simple fire-and-forget command.

---

## How to orchestrate as a subagent

Since Antigravity has no stdout, the orchestration pattern is:

1. **Assign Antigravity a task that produces a file output**
   ```bash
   agy chat "Generate utils.py with functions for string manipulation and save it" --mode agent
   ```

2. **Poll for the output file**
   ```bash
   # Check if Antigravity has written the file
   ls -la ~/project/utils.py
   ```

3. **Or use a workspace directory** — open a project folder, ask Antigravity to edit files, then check git diff:
   ```bash
   agy /path/to/project/
   agy chat "Refactor main.py to use async/await" --mode agent --reuse-window
   # Later: git diff to see what changed
   ```

---

## Logs

Language server logs: `~/Library/Application Support/antigravity/logs/`
Contains: `ls-main.log`, `ptyhost.log`, `network-shared.log`, and per-window logs.

---

## Tips

- **Use `--mode agent`** for autonomous tasks (default). Agent mode lets Antigravity run shell commands, edit files, and iterate.
- **Use `--mode edit`** for targeted file edits.
- **Use `--mode ask`** for explanations and Q&A without file changes.
- **Use `--add-file` / `-a`** to give Antigravity specific files as context.
- **Use `--new-window`** when starting a fresh task; `--reuse-window` when continuing in an existing workspace.
- **Check language server health** with `ps aux | grep language_server_macos | grep -v grep` — if no processes appear, Antigravity may not be running or auth may have lapsed.
- The `agy` binary at `~/.antigravity/antigravity/bin/agy` is a Bash wrapper that calls the full `antigravity` binary — either works.
