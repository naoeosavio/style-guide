# style-guide

This skill defines the code style for TypeScript, Rust, C, Lua, and Bend.
It also defines the ASD-STE100 writing rules in the user's language.

## Installation

This skill is one folder.
The folder contains a `SKILL.md` file.
Each agent reads the skill from its own skills folder.

### One shared copy

Most agents read the shared folder `~/.agents/skills/`.
Clone this repository into the shared folder.
Restart your agent after the installation.

```bash
git clone git@github.com:naoeosavio/style-guide.git ~/.agents/skills/style-guide
```

If the folder already exists and contains a `.git` folder, update the folder:

```bash
git -C ~/.agents/skills/style-guide pull
```

If the folder exists but contains no `.git` folder, move the folder aside.
Clone the repository again:

```bash
mv ~/.agents/skills/style-guide ~/style-guide.bak
git clone git@github.com:naoeosavio/style-guide.git ~/.agents/skills/style-guide
```

Claude Code does not read `~/.agents/skills/`.
Create a link from the Claude folder to the shared folder.
These commands use macOS or Linux.

```bash
mkdir -p ~/.claude/skills
ln -s ~/.agents/skills/style-guide ~/.claude/skills/style-guide
```

On Windows, clone the repository into `~/.claude/skills/style-guide` instead.

### Native folders

Use the native folder if your agent does not read the shared folder.
Or use the native folder for a project installation.

| Agent          | User folder                        | Project folder        |
|----------------|------------------------------------|-----------------------|
| Claude Code    | `~/.claude/skills/`                | `.claude/skills/`     |
| Codex          | `~/.agents/skills/`                | `.agents/skills/`     |
| Cursor         | `~/.cursor/skills/`                | `.cursor/skills/`     |
| OpenCode       | `~/.config/opencode/skills/`       | `.opencode/skills/`   |
| Antigravity    | `~/.gemini/config/skills/`         | `.agents/skills/`     |
| GitHub Copilot | `~/.copilot/skills/`               | `.github/skills/`     |
| Muse Code      | `~/.config/muse/skills/`           | `.agents/skills/`     |
| Kimi Code      | `~/.kimi-code/skills/`             | `.kimi-code/skills/`  |
| DSH            | `~/.dsh/skills/`                   | `.dsh/skills/`        |
| Pi             | `~/.pi/agent/skills/`              | `.pi/skills/`         |

Codex, Cursor, Antigravity, GitHub Copilot, OpenCode, Muse Code,
Kimi Code, DSH, and Pi also read `~/.agents/skills/`.
Cursor, OpenCode, and Muse Code also read `~/.claude/skills/`.

### One project only

Clone the repository into the project folder of your agent.
This example uses the shared project folder `.agents/skills/`.

```bash
git clone git@github.com:naoeosavio/style-guide.git .agents/skills/style-guide
```

If the folder already exists and contains a `.git` folder, update the folder:

```bash
git -C .agents/skills/style-guide pull
```

If the folder exists but contains no `.git` folder, move the folder aside.
Clone the repository again:

```bash
mv .agents/skills/style-guide ./style-guide.bak
git clone git@github.com:naoeosavio/style-guide.git .agents/skills/style-guide
```

Replace `.agents/skills/` with the project folder from the table.
Name the folder `style-guide`.
The name in `SKILL.md` must match the folder name.
Restart your agent after the installation.

## Update

Update the shared folder:

```bash
git -C ~/.agents/skills/style-guide pull
```

A link reads the new version.
You update only the shared folder.
For a project installation, run `git pull` in the project folder.

## Structure

- `SKILL.md`: the main skill rules.
- `references/`: the details the agent reads when needed.
