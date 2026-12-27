# stonks-releases

Public desktop installers and portable coding-agent plugin/skill for **Stonks** (local Danish tax tracker).

## Desktop installers

Download the latest release for macOS (`arm64` / `x64`), Windows (`x64`), or Linux (`x64` AppImage) from [Releases](https://github.com/diegomsft/stonks-releases/releases/latest).

### macOS (no Apple Developer certificate)

The macOS builds are ad-hoc signed (not notarized with an Apple Developer certificate), so macOS Gatekeeper may block first launch or say the app is "damaged."

**Option 1 — Terminal (fastest, also fixes the "damaged" warning)**

1. Open the `.dmg` and drag **Stonks.app** into **Applications**.
2. Remove the quarantine attribute:
   ```bash
   xattr -dr com.apple.quarantine /Applications/Stonks.app
   ```
3. Launch **Stonks** from **Applications**.

**Option 2 — System Settings (macOS 15 Sequoia and later)**

1. Drag **Stonks.app** into **Applications** and try opening it once (click **Done** — do not move it to Trash).
2. Open **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway** next to the Stonks warning.
3. Authenticate and confirm **Open Anyway**.

## Agent skill / plugin installation

Add this repo directly to your coding agent so it can safely query, What-If preview, import, back up, and update your local Stonks installation via its bundled loopback `Stonks.Api` sidecar.

Plugins auto-update from this repo; `skills.sh` / manual installs copy editable files. Pick one per agent.

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add diegomsft/stonks-releases
claude plugin install stonks@stonks-releases
```

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add diegomsft/stonks-releases
codex plugin add stonks@stonks-releases
```

</details>

<details>
<summary><strong>GitHub Copilot</strong> (CLI and VS Code)</summary>

```bash
copilot plugin marketplace add diegomsft/stonks-releases
copilot plugin install stonks@stonks-releases
```

In VS Code, run **Chat: Install Plugin From Source** and enter `https://github.com/diegomsft/stonks-releases`.

</details>

<details>
<summary><strong>Gemini CLI</strong></summary>

```bash
gemini skills install https://github.com/diegomsft/stonks-releases.git --path skills/stonks
```

</details>

<details>
<summary><strong>Any other agent</strong> (Cursor, Antigravity, Windsurf, OpenCode, etc.)</summary>

```bash
npx skills add diegomsft/stonks-releases -g
```

Or download `Stonks-<version>-agent-skill.zip` from [Releases](https://github.com/diegomsft/stonks-releases/releases/latest) and extract it into `~/.agents/skills/` (or `~/.claude/skills/`).

</details>

See [skills/stonks/SKILL.md](skills/stonks/SKILL.md) for safety rules and usage.
