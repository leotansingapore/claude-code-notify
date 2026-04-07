# claude-code-notify

Get a native macOS notification with a sound when Claude Code finishes a task. Never miss a completed run again.

![macOS notification](https://developer.apple.com/design/human-interface-guidelines/images/intro/components/notification-intro-dark_2x.png)

## What it does

Adds a **Stop hook** to Claude Code that fires a macOS notification with the "Glass" sound every time Claude finishes working. Useful when you context-switch while waiting for long tasks.

## Setup (one command)

Open your Claude Code settings:

```bash
claude config edit
```

Then add the `Stop` hook inside the `"hooks"` object:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Task complete\" with title \"Claude Code\" sound name \"Glass\"' &",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```

If you already have other hooks, just add the `"Stop"` key alongside them.

## Manual setup (alternative)

Edit `~/.claude/settings.json` directly and merge the hook config above.

## Customization

### Change the sound

Replace `"Glass"` with any macOS system sound:

| Sound | Name |
|-------|------|
| Glass | `Glass` |
| Ping | `Ping` |
| Pop | `Pop` |
| Purr | `Purr` |
| Submarine | `Submarine` |
| Hero | `Hero` |
| Sosumi | `Sosumi` |

Find all available sounds:

```bash
ls /System/Library/Sounds/
```

### Change the message

Replace `"Task complete"` with whatever you want:

```json
"command": "osascript -e 'display notification \"Claude is done!\" with title \"Claude Code\" sound name \"Ping\"' &"
```

### Linux alternative

On Linux, replace the `osascript` command with `notify-send`:

```json
"command": "notify-send 'Claude Code' 'Task complete' &"
```

For sound on Linux, you can chain with `paplay`:

```json
"command": "notify-send 'Claude Code' 'Task complete' && paplay /usr/share/sounds/freedesktop/stereo/complete.oga &"
```

### Windows alternative

On Windows (WSL or Git Bash), use PowerShell:

```json
"command": "powershell.exe -Command \"[System.Reflection.Assembly]::LoadWithPartialName('System.Windows.Forms'); [System.Windows.Forms.MessageBox]::Show('Task complete','Claude Code')\" &"
```

Or with `BurntToast` module:

```json
"command": "powershell.exe -Command \"New-BurntToastNotification -Text 'Claude Code','Task complete'\" &"
```

## How it works

Claude Code supports [hooks](https://docs.anthropic.com/en/docs/claude-code/hooks) -- shell commands that run at lifecycle events. The `Stop` event fires whenever Claude Code completes a conversation turn. This hook uses macOS's built-in `osascript` to trigger a native notification center alert with a sound.

## Requirements

- Claude Code CLI
- macOS (for the default setup), Linux, or Windows (see alternatives above)

## License

MIT
