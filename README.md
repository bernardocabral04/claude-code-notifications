# Claude Code macOS Notifications

Native macOS notifications for Claude Code using hooks. Get distinct sounds for permission requests and response completions.

## Setup

Add this to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Action required\" with title \"Claude Code\" sound name \"Glass\"'"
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
            "command": "sleep 2 && osascript -e 'display notification \"Response complete\" with title \"Claude Code\" sound name \"Ping\"'"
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

The `Stop` hook has a 2-second delay to avoid colliding with `PermissionRequest` notifications on macOS.

## Notes

- **macOS only** — uses `osascript` for native notifications
- Hooks hot-reload, no restart needed after editing `settings.json`
- You can change sounds to any valid macOS sound name (e.g. `Hero`, `Submarine`, `Tink`)
- The `PermissionRequest` hook is a dedicated event type — do **not** use `Notification` with `permission_prompt` matcher (it won't work)
