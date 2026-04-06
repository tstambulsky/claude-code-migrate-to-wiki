# migrate-to-wiki

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that migrates a monolithic `CLAUDE.md` into a two-layer wiki architecture.

## The Problem

As projects grow, `CLAUDE.md` becomes a massive file mixing operational rules ("don't use temperature != 1") with project knowledge ("here's how the billing system works"). This makes it hard to maintain, slow to scan, and prone to contradictions.

## The Solution

Split into two layers:

| Layer | Purpose | Example |
|-------|---------|---------|
| `CLAUDE.md` | Operational rules, gotchas, commands | "price_total includes tax — never use for unit price calculations" |
| `docs/` | Project knowledge wiki | "How the billing pipeline works end-to-end" |

**Simple rule**: Need it to not break things → `CLAUDE.md`. Need it to understand how things work → `docs/`.

## What it does

1. **Classifies** every section of your CLAUDE.md as OPERATIONAL (stays) or KNOWLEDGE (moves)
2. **Asks for confirmation** before executing — you can reclassify any section
3. **Creates thematic docs** in `docs/` with cross-links between pages
4. **Slims down CLAUDE.md** to ~40-60% of original size, keeping only operational rules
5. **Adds wiki maintenance rules** (Ingest/Query/Lint) so the wiki stays alive
6. **Creates `docs/index.md`** (thematic catalog) and **`docs/log.md`** (append-only changelog)

## docs/ structure

```
docs/
  architecture/    ← System components, data flows, design principles
  modules/         ← Module and feature documentation
  integrations/    ← External services (APIs, SDKs, platforms)
  operations/      ← Infra, deploy, recovery, lifecycle
  product/         ← End-user-facing features
  designs/         ← RFCs, proposals
  index.md         ← Thematic catalog (update on every ingest)
  log.md           ← Append-only changelog
```

Only directories with actual content are created.

## Installation

```bash
# Clone to your skills directory
git clone https://github.com/tstambulsky/claude-code-migrate-to-wiki.git ~/.claude/skills/migrate-to-wiki
```

Or add as a symlink if you prefer to keep it elsewhere:

```bash
git clone https://github.com/tstambulsky/claude-code-migrate-to-wiki.git ~/my-skills/migrate-to-wiki
ln -s ~/my-skills/migrate-to-wiki ~/.claude/skills/migrate-to-wiki
```

## Usage

In any project with a `CLAUDE.md`:

```
/migrate-to-wiki
```

The skill will:
1. Read your CLAUDE.md
2. Show you a classification table
3. Ask for confirmation
4. Execute the migration
5. Show a verification summary

## Wiki maintenance after migration

The skill injects maintenance rules into your CLAUDE.md:

- **Ingest**: After completing a task, evaluate if it produced reusable knowledge → process into the right `docs/` page
- **Query**: Search `docs/` first before exploring code
- **Lint**: When touching a module, verify its docs are still accurate

## Inspiration

- [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) by Andrej Karpathy — structured, interlinked markdown maintained incrementally by the LLM
- The pragmatic reality that a 600-line CLAUDE.md helps nobody

## License

MIT
