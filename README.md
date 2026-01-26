# Claude ntfy

A simple bridge to send notifications to [ntfy](https://ntfy.sh/) from [Claude](https://claude.ai/).

Get the ntfy app from [ntfy.sh](https://ntfy.sh/) to receive notifications on your phone.

## Use case

Claude can take a while to process complex tasks. With this, you can walk away and get a notification on your phone when Claude finishes or needs input.

## How it works
Claude ntfy listens for messages from Claude and forwards them to an ntfy topic of your choice.

## Installation

Add `CLAUDE_NTFY_TOPIC` to your shell profile (e.g., `~/.bashrc` or `~/.zshrc`):

```bash
export CLAUDE_NTFY_TOPIC=your-topic-here
```

Then merge the settings with your Claude configuration:

```bash
jq -s '.[0] as $a | .[1] as $b | ($a * $b) * {hooks: {Stop: ((($a.hooks.Stop // []) + ($b.hooks.Stop // [])) | unique), PreToolUse: ((($a.hooks.PreToolUse // []) + ($b.hooks.PreToolUse // [])) | unique), PermissionRequest: ((($a.hooks.PermissionRequest // []) + ($b.hooks.PermissionRequest // [])) | unique)}}' ~/.claude/settings.json settings.json > ~/.claude/settings.json.tmp && mv ~/.claude/settings.json.tmp ~/.claude/settings.json
```

## Troubleshooting

If you get an error, it is likely because the environment variable is not set correctly. An alternative is to set it directly inside the `~/.claude/settings.json` file.

```json
"env": {
  "CLAUDE_NTFY_TOPIC": "your-topic-here"
}
```
