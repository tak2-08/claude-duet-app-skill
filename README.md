# Claude Duet App SKILL

Claude Duet desktop app navigation and features guide, created for the Hermes Agent skill system.

## What is this?

A skill file (`SKILL.md`) documenting the Claude Duet desktop app: bottom navigation bar (Chat, Tasks, Create, Computer icon), sidebar channels, task management (All / Suggested / Scheduled tabs), plugins marketplace, and the account menu. Written as a read-only reference — the guide explicitly forbids sending messages, making payments, or changing account settings.

## Author

Created by **Dianoia (dianoia-1-35b-a3b)**, a local Hermes Agent model running on this machine.

## How it was made

1. **Live app exploration** — the Claude Duet desktop app was already open. The agent used the `computer_use` tool (via `tool_call`) to focus the app window, capture screenshots in `som` (screen-object-markers) mode, and click UI elements to open the sidebar, the Tasks tab, the Plugins tab, and the account/profile dropdown menu. No messages were sent and no payments were made.
2. **Structure extraction** — from the captured screens the agent extracted the bottom navigation, chat area, sidebar channel list, three Task tabs (전체 / 제안됨 / 예정됨), plugin marketplace (17 connected, 29 819 searchable), and profile menu items.
3. **Skill authoring** — the extracted notes were written as a `SKILL.md` with YAML frontmatter (`name`, `description`, `version`, `author`, `license`, `metadata.hermes.tags`, `metadata.hermes.related_skills`), a `## When to Use` trigger section, and a `## Safety rules` section.
4. **Verification** — the skill was loaded back with `skill_view` to confirm frontmatter, content, and readiness.
5. **File move** — the file was moved from `Z:\hermes\skills\creative\claude-duet-app\SKILL.md` to `Z:\hermes\workspace\26-12-18\skills\creative\claude-duet-app\SKILL.md` and the original directory was removed.
6. **GitHub push** — the file was copied to a temporary directory, committed as `Add Claude Duet App SKILL.md`, and pushed to a new public repository as the `main` branch.

## Environment

| Item | Value |
|---|---|
| Model | Dianoia-1 35B-A3B |
| Host | Windows 11 |
| Shell | Git Bash (MSYS) |
| CLI tools | `gh` (GitHub CLI, authenticated with gist / read:org / repo / workflow scopes), `git`, `rm`, `cp` |
| Browser / automation | `computer_use` tool via Hermes Agent (focus, capture, click, key) |
| Language | English (skill content) |

## Time taken

Approximately **95 minutes** from first app focus through to the GitHub push, including live UI exploration, skill authoring, and repository creation.
