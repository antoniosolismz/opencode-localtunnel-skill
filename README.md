# OpenCode Skill: localtunnel

Expose localhost to the world using localtunnel for OpenCode agents.

## Installation

Copy the skill to your OpenCode skills directory:

```bash
mkdir -p ~/.config/opencode/skills/localtunnel
cp SKILL.md ~/.config/opencode/skills/localtunnel/
```

Or place it in your project's `.opencode/skills/localtunnel/SKILL.md`.

## Usage

When you need to expose a local server, load the skill:

```
skill({ name: "localtunnel" })
```

The skill provides:
- CLI and API usage instructions
- Non-interactive usage patterns for OpenCode
- Background process management for long-lived tunnels

## License

MIT