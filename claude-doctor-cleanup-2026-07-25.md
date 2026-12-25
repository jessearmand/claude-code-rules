# Claude Code cleanup — 2026-07-25 (/doctor run)

Record of everything disabled or changed, with recovery steps. All changes are
reversible toggles. A full pre-change backup of the user settings file exists at
`~/.claude/settings.json.bak-doctor-20260725` — restoring that file undoes every
settings change below in one step.

Basis: scan of 35 sessions (2026-06-25 → 2026-07-25) plus lifetime usage
counters over 448 startups. Est. context savings: ~17k tokens per session.

## 1. Plugins disabled (18)

Flipped to `false` under `enabledPlugins` in `~/.claude/settings.json`.
Re-enable any one via `/plugin`, or by setting its entry back to `true`.

| Plugin | Reason |
|---|---|
| `huggingface-skills@claude-plugins-official` | 1 lifetime use; ~12.3k est. resident tokens (largest single cost). claude.ai Hugging Face connector still covers hub lookups. |
| `chrome-devtools-mcp@chrome-devtools-plugins` | Duplicate — same plugin stays enabled from `claude-plugins-official`. |
| `feature-dev@claude-plugins-official` | 0 uses ever. |
| `pr-review-toolkit@claude-plugins-official` | 0 uses ever; large agent descriptions resident. |
| `code-review@claude-plugins-official` | 1 use (2026-03). Built-in `/review` and `/security-review` remain. |
| `code-simplifier@claude-plugins-official` | 0 uses ever. |
| `frontend-design@claude-plugins-official` | 0 uses ever. |
| `plugin-dev@claude-plugins-official` | 0 uses ever. |
| `mcp-server-dev@claude-plugins-official` | 0 uses ever. |
| `claude-code-setup@claude-plugins-official` | 0 uses ever. |
| `claude-md-management@claude-plugins-official` | 1 use (2026-05). |
| `skill-creator@claude-plugins-official` | 2 uses (2026-05). |
| `session-report@claude-plugins-official` | 0 uses ever. |
| `pydantic-ai@claude-plugins-official` | 0 uses ever. |
| `cloudflare@claude-plugins-official` | 0 uses ever. |
| `lua-lsp@claude-plugins-official` | 0 LSP deliveries ever; no Lua work in history. |
| `ast-grep@ast-grep-marketplace` | 0 uses ever. |
| `discord@claude-plugins-official` | No tool calls in window; access skills last used 2026-04. NOTE: this was partly a passive inbound channel — re-enable if you want Discord messages reaching Claude again. |

Kept (used or deliberate): hookify, remember, security-guidance, codex,
typescript-lsp, rust-analyzer-lsp, chrome-devtools-mcp@claude-plugins-official,
commit-commands, astral, obsidian, huggingface (claude.ai connector).

## 2. User skills disabled (14)

Added under `skillOverrides` in `~/.claude/settings.json` with value `"off"`.
The skill files remain untouched in `~/.claude/skills/`. Re-enable by deleting
the skill's `skillOverrides` entry.

Never used (0 uses in 448 startups): `acpx`, `anywidget-generator`,
`find-skills`, `gemini-api-dev`, `gemini-interactions-api`, `grep-code-search`,
`process-pdf`, `scanning-code`, `xurl`.

Stale (last use Feb–Apr 2026): `agent-browser` (5), `browser-use` (1),
`check` (1), `fetching-docs` (3), `qmd` (2).

Kept: firecrawl, commit-staged, gemini-live-api-dev, xplorertui-mention-thread,
lang-rust, lang-python, lang-swift, lang-typescript, xcode-build (the lang-*
and xcode-build skills are referenced by this repo's CLAUDE.md).

## 3. MCP server

`filesystem` (project-scoped to `~/Develop/zola-site`, zero calls in the scan
window): disabled by running `/mcp disable filesystem` in that project.
Re-enable with `/mcp enable filesystem`. (This does not delete its config.)

## 4. Permission mode

Added to `~/.claude/settings.json`:

```json
"permissions": { "defaultMode": "auto" }
```

Auto mode lets a safety classifier approve routine actions instead of prompting
per action. Revert by removing the `defaultMode` key (or the whole
`permissions` block if it contains nothing else).

## 5. Project CLAUDE.md trim (zola-site)

Removed the generic TypeScript/Python Code Style bullets from
`~/Develop/zola-site/CLAUDE.md` (derivable from tsconfig/pyproject; ~120 est.
tokens). The Content conventions (TOML front matter, date-prefixed filenames)
were kept. Recoverable from this repo's git history (`git log -p CLAUDE.md`)
or from the block below:

```markdown
**TypeScript (`api/` directory)**
- ES modules with strict TypeScript
- `async/await` for all async operations
- JSDoc comments for public functions

**Python (`file_search/` directory)**
- Uses `uv` for package management (see `pyproject.toml`)
- Type hints, f-strings, PEP 8 naming
```
