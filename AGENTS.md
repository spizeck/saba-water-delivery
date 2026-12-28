<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Agent skills

Organizational and third-party agent skills are installed in
`.agents/skills/` via the `skills` CLI (open agentskills.io standard;
`skills-lock.json` pins exact versions). Codex and OpenCode discover
them natively; Claude Code follows the `.claude/skills/` symlinks.
Organizational doctrine is authored in `spizeck/app-foundations`
(`house`); do not hand-edit `.agents/skills/` copies — update with
`npx skills update`. See the agent-skills-distribution guide in the
app-foundations repository (docs/) for the full mechanism.
