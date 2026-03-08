# Claude Code macOS Notifications

Native macOS notifications for Claude Code using hooks. Distinct sounds for permission requests and response completions, with click-to-focus support.

## Prerequisites

```bash
brew install terminal-notifier
```

## Setup

1. Create the notification script at `~/.claude/scripts/notify.sh`:

```bash
#!/bin/bash
# Claude Code notification helper
# Usage: notify.sh <subtitle> <message> <sound>

SUBTITLE="$1"
MESSAGE="$2"
SOUND="$3"

if [ "$TERM_PROGRAM" = "vscode" ]; then
  APP="Cursor"
elif [ "$TERM_PROGRAM" = "iTerm.app" ]; then
  APP="iTerm"
else
  APP="Terminal"
fi

terminal-notifier \
  -title 'Claude Code' \
  -subtitle "$SUBTITLE" \
  -message "$MESSAGE" \
  -sound "$SOUND" \
  -execute "open -a '$APP'"
```

```bash
chmod +x ~/.claude/scripts/notify.sh
```

2. Add hooks to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "bash ~/.claude/scripts/notify.sh 'Permission Required' 'Action required' Glass"
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "bash ~/.claude/scripts/notify.sh 'Done' 'Response complete' Ping"
          }
        ]
      }
    ]
  }
}
```

## How it works

| Hook | Sound | When |
|------|-------|------|
| `PermissionRequest` | Glass | Claude needs you to approve a tool action |
| `Stop` | Ping | Claude finished responding |

Clicking a notification brings the correct app (Cursor, iTerm, or Terminal) to the foreground.

## Customization

- Change sounds to any macOS sound name (e.g. `Hero`, `Submarine`, `Tink`)
- Add more apps to the `if/elif` chain in `notify.sh` (check `$TERM_PROGRAM` value)
- Hooks hot-reload — no restart needed after editing `settings.json`

## Notes

- **macOS only** — uses `terminal-notifier` for native notifications
- `PermissionRequest` is a dedicated hook event — do **not** use `Notification` with `permission_prompt` matcher (it won't work)
- `terminal-notifier`'s `-activate` flag doesn't work with Electron apps (like Cursor), so we use `-execute "open -a ..."` instead
