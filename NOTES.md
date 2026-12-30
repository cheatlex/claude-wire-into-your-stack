# Notes

## MCP server: `docs`

**What it is:** `@modelcontextprotocol/server-filesystem`, configured in `.mcp.json` at project scope. It lets Claude list, search and read the files in `docs/`, and nothing else.

**Why it is useful here:** `docs/api.md` is the API reference. Claude can look up the documented endpoints and error format before it changes a route or a test.

**When to use it:** For questions about documented API behaviour, such as "What does the API reference say about `GET /health`?"

**Allowed without a prompt** (`permissions.allow` in `.claude/settings.json`):

| Tool | Use |
| --- | --- |
| `mcp__docs__list_directory` | List the files in a folder |
| `mcp__docs__search_files` | Find files by name pattern, such as `**/*.md` (does not search file contents) |
| `mcp__docs__read_text_file` | Read one file |
| `mcp__docs__read_multiple_files` | Read several files at once |

**How access is limited** (server arguments in `.mcp.json`):

- `./docs` is the only allowed directory.
- `--confine-roots` is required. Without it, the project root that Claude Code sends to the server replaces `./docs`, which opens the whole repo.
- `--read-only` removes every tool that writes, edits or deletes.
- The version is pinned so that an update cannot change this behaviour unnoticed.

These limits apply to this server only. Claude's built-in tools, such as `Read`, can still open other project files.

**Setup:** Requires Node 24 or later. Start Claude Code in the project root and approve the `docs` server the first time. Check it with `/mcp`.

## Skill: `add-route`

**What it captures:** The steps every new or changed endpoint needs, in order: store helper, route, mounting, tests, `docs/api.md`, then `npm test` and `npm run lint`. `CLAUDE.md` holds the general conventions, and the skill adds the order, the status codes and what to test.

**How the description makes it fire:** It names the task (adding or changing an endpoint or resource) and gives example requests in everyday words. It also rules out questions about existing routes.

**Tested with:** "Let clients delete a user" triggered the skill without naming it. "What does GET /users/:id return when the user is missing?" did not.
