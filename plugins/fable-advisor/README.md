# Fable Advisor

Fable Advisor gives Codex an explicit workflow for consulting Fable 5 through the Claude Code CLI before complex planning or review work.

Codex remains responsible for local repo inspection, implementation, verification, commits, and final reporting. Fable is used only as a read-only advisor.

## Requirements

- Claude Code CLI installed and authenticated.
- Fable 5 access through Claude Code.
- Available Fable usage credits.

## Use

Invoke the skill explicitly when you want Fable advice:

```text
$fable-advisor review this change before continuing
```

or:

```text
Consult Fable as an advisor before planning this task.
```

The skill uses:

```bash
claude -p --model fable --permission-mode plan --output-format json --tools ""
```

It passes multi-line prompts through stdin, tries `claude-fable-5` if the `fable` alias is unavailable, and does not silently switch to another model.
