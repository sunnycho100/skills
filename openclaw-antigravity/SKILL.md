# openclaw-antigravity

## Description
Execute Antigravity (Google AI coding IDE) via exec for code gen, file edits, and shell tasks. Use when needing Antigravity-powered coding or automation as a subagent from OpenClaw.

## Installation
<!-- TODO: OpenClaw to fill in after trying Antigravity -->
```
# Antigravity is installed at ~/.antigravity/
# Verify:
antigravity --help
```

## Authentication
<!-- TODO: OpenClaw to fill in after trying Antigravity -->
1. Run `antigravity` (interactive mode).
2. Follow login/auth prompts.

## Usage
### Non-interactive (one-shot prompts)
<!-- TODO: OpenClaw to fill in exact flags after trying Antigravity -->
```
antigravity -p "Your prompt here" --allow-all --silent
```

**In OpenClaw exec:**
```
exec:
  command: antigravity -p 'Generate a Python script to...' --allow-all --silent
```

### Interactive
<!-- TODO: OpenClaw to fill in after trying Antigravity -->
```
exec:
  command: antigravity
  pty: true
```
Then use `process` tool:
- `send-keys`: Send input like `['prompt text', 'Enter']`
- `log`: View output

## Examples
<!-- TODO: OpenClaw to fill in with real tested examples -->
### Shell task
```
antigravity -p 'List all .js files and summarize' --allow-all
```

### Code generation
```
antigravity -p 'Create a simple Express server in Node.js' --allow-all --silent
```

### File edits
```
antigravity -p 'Add error handling to main.js' --allow-all
```

## Test
<!-- TODO: OpenClaw to document a real test run here after trying Antigravity -->

## Tips
<!-- TODO: OpenClaw to fill in with real observed behaviour -->
- Global skills dir: `~/.gemini/antigravity/skills/`
- Logs likely at: `~/.antigravity/logs/`
