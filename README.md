# stonks-releases

Public desktop installers and portable coding-agent skill for **Stonks** (local Danish tax tracker).

## Desktop installers

Download the latest release for macOS (`arm64` / `x64`), Windows (`x64`), or Linux (`x64` AppImage) from [Releases](https://github.com/diegomsft/stonks-releases/releases/latest).

## Coding-agent skill

Install the `stonks` skill on any machine with the Stonks desktop app installed so a coding agent can safely query, What-If preview, import, back up, and update your local Stonks data via its bundled loopback `Stonks.Api` sidecar:

```bash
npx skills add diegomsft/stonks-releases@stonks -g
```

Or download `Stonks-<version>-agent-skill.zip` from the latest release and extract it into `~/.agents/skills/` (or `~/.claude/skills/`).

See [skills/stonks/SKILL.md](skills/stonks/SKILL.md) for safety rules and usage.
