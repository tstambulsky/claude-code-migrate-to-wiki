---
name: migrate-to-wiki
description: Migrates a monolithic CLAUDE.md into a two-layer architecture (operational CLAUDE.md + thematic docs/ wiki). Classifies, extracts, organizes, and cross-links automatically.
---

# Skill: Migrate CLAUDE.md to Wiki

## Purpose

Takes a project where all knowledge lives in a single `CLAUDE.md` and restructures it into two layers:

1. **`CLAUDE.md`** → Operational rules only: gotchas, constraints, dev commands, work protocols.
2. **`docs/`** → Project knowledge wiki: architecture, features, integrations, operations, product.

Inspired by the [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (Karpathy): structured, interlinked markdown maintained incrementally by the LLM.

---

## Instructions

### Phase 1: Analyze — Read and classify

#### 1a. Read the full CLAUDE.md

Read the entire file. If too large, read in sections.

#### 1b. Classify each section

For each section (`##` heading), assign one of two categories:

| The section... | Category | Destination |
|----------------|----------|-------------|
| Prevents bugs or common errors | **OPERATIONAL** | Stays in CLAUDE.md |
| Contains dev/test/deploy commands | **OPERATIONAL** | Stays in CLAUDE.md |
| Is a work protocol or hard constraint | **OPERATIONAL** | Stays in CLAUDE.md |
| Is a known gotcha or trap | **OPERATIONAL** | Stays in CLAUDE.md |
| Explains how the system works | **KNOWLEDGE** | Moves to docs/ |
| Describes a module, feature, or flow | **KNOWLEDGE** | Moves to docs/ |
| Documents an external integration | **KNOWLEDGE** | Moves to docs/ |
| Is an architectural decision | **KNOWLEDGE** | Moves to docs/ |
| Documents a long operational process | **KNOWLEDGE** | Moves to docs/ |

**Golden rule**: If you need it to NOT break things while coding → CLAUDE.md. If you need it to understand how something works → docs/.

**Hybrid sections**: Some sections contain both. In that case, **split**: the operational gotcha stays as a one-liner in CLAUDE.md, the full explanation goes to docs/.

#### 1c. Assign docs/ category for each KNOWLEDGE section

| Type of knowledge | docs/ directory |
|-------------------|-----------------|
| System components, data flows, design principles | `docs/architecture/` |
| Documentation of a specific module or feature | `docs/modules/` |
| Integration with external services (APIs, SDKs, platforms) | `docs/integrations/` |
| Infra processes, deploy, recovery, lifecycle | `docs/operations/` |
| End-user-facing features, product flows | `docs/product/` |
| Designs, RFCs, proposals | `docs/designs/` |

Don't force all categories. Only create those that have actual content.

#### 1d. Present the classification to the user

Before executing, show a summary table:

```
Section                              | Category      | Destination
-------------------------------------|---------------|------------
Development Commands                 | OPERATIONAL   | CLAUDE.md (stays)
Architecture Overview                | KNOWLEDGE     | docs/architecture/overview.md
Known API Gotchas                    | OPERATIONAL   | CLAUDE.md (stays)
Stripe Usage-Based Billing           | HYBRID        | Gotcha in CLAUDE.md + detail in docs/integrations/stripe.md
...
```

Ask for confirmation before proceeding. The user can reclassify sections.

---

### Phase 2: Create docs/ structure

#### 2a. Create directories

Only the ones needed based on the classification:

```bash
mkdir -p docs/architecture docs/modules docs/integrations docs/operations docs/product
```

#### 2b. Create thematic files

For each section classified as KNOWLEDGE:

1. **Create the file** in the corresponding directory
2. **Format**:
   ```markdown
   # Descriptive Title

   1-2 line summary of what this page covers.

   ## [content extracted from CLAUDE.md]

   ## Related docs
   - [Other Page](relative/path.md) — brief description
   ```
3. **Self-contained**: Add context that was implicit from the section's position in CLAUDE.md
4. **Cross-links**: Link to other pages where relevant

**Group related sections** into a single file. Don't create one file per sub-section — group by topic. Example: "Message Flow" + "Tool Orchestration" + "Data Models" → a single `message_flow_and_orchestration.md`.

#### 2c. Create `docs/index.md`

```markdown
# docs/ — Project Knowledge Wiki

Thematic catalog of project documentation. Update on every ingest.

For operational rules, gotchas, and commands → see `CLAUDE.md`.

---

## Architecture
- [Overview](architecture/overview.md) — brief description

## Modules
- [Feature X](modules/feature_x.md) — brief description

[... only categories with content ...]
```

#### 2d. Create `docs/log.md`

```markdown
# docs/ — Change Log

Append-only chronological record of documentation changes.

## [YYYY-MM-DD] create | Migrated CLAUDE.md to wiki architecture

Extracted project knowledge into N thematic docs:
- `architecture/` (X files): [list]
- `modules/` (X files): [list]
[...]

CLAUDE.md reduced to operational rules only (~X% of original).
```

---

### Phase 3: Rewrite CLAUDE.md

#### 3a. Keep operational sections intact

Do not touch the content of sections classified as OPERATIONAL.

#### 3b. Replace KNOWLEDGE sections with one-liners

Each moved section is replaced by a "See also":

```markdown
### Section Name
> Detail: [docs/path/to/file.md](docs/path/to/file.md). Warning: [operational gotcha if any].
```

If the section had an operational gotcha (hybrid section), the gotcha stays inline and the detail is linked.

#### 3c. Consolidate gotchas

If gotchas are scattered throughout the file, group them under a `## Critical Rules and Gotchas` section. Not mandatory if the current CLAUDE.md is already well-organized.

#### 3d. Add knowledge persistence section

Append to the end of CLAUDE.md:

```markdown
## Project Knowledge Persistence

This repository separates documentation into two layers:
1. **`CLAUDE.md`** → operational rules, constraints, gotchas, dev workflow
2. **`docs/`** → project knowledge wiki: architecture, features, integrations, operations, product

### Classification Rule

| Information type | Destination | Criteria |
|-----------------|-------------|----------|
| Operational rule | `CLAUDE.md` | Gotchas, commands, protocols needed while coding |
| Architecture / design | `docs/architecture/` | How the system works, principles, data flows |
| Module / feature | `docs/modules/` | Documentation for a specific module or feature |
| External integration | `docs/integrations/` | APIs, SDKs, external platforms |
| Operations / infra | `docs/operations/` | Lifecycle, recovery, deploy |
| Product / UX | `docs/product/` | End-user-facing features |

**Simple rule**: Need it to not break things → `CLAUDE.md`. Need it to understand how things work → `docs/`.

### Wiki Maintenance

**Ingest** (after completing a task): Evaluate if the work produced reusable knowledge. If yes → process into the right `docs/` page. Update `docs/index.md` if a new page is created. Append to `docs/log.md`.

**Query** (when researching): Search `docs/` first before exploring code. Wiki pages are curated summaries — faster than reading source.

**Lint** (when touching a module): Verify that the module's docs are still accurate. Look for contradictions and stale claims.

### Special files in docs/

- **[`docs/index.md`](docs/index.md)** — Catalog by category. Update on every ingest.
- **[`docs/log.md`](docs/log.md)** — Append-only chronological log.
```

#### 3e. Add docs/ link at the top

In the first lines of CLAUDE.md, add:

```markdown
For architecture, features, and integration details → see [docs/index.md](docs/index.md).
```

---

### Phase 4: Verification

1. **Line count**: CLAUDE.md should be 40-60% of the original
2. **Verify links**: Every link in CLAUDE.md points to an existing file in docs/
3. **Verify index**: `docs/index.md` lists all created files
4. **Verify cross-links**: docs/ pages link to each other where relevant
5. **Verify completeness**: Nothing was lost — all original content is in either CLAUDE.md or docs/
6. **Verify gotchas**: All operational gotchas/traps remain in CLAUDE.md (not accidentally moved to docs/)

---

## Output format

When finished, show:

```
Migration complete:

CLAUDE.md: XXX → YYY lines (ZZ% reduction)
  Kept: [list of operational sections]
  Gotchas preserved: N critical rules

docs/ wiki: N files in M directories
  architecture/ (X): [list]
  modules/ (X): [list]
  integrations/ (X): [list]
  [...]

  index.md — thematic catalog
  log.md — changelog

Verification:
  CLAUDE.md → docs/ links: OK
  Completeness: OK
  Gotchas in CLAUDE.md: OK
```

---

## Important notes

- **Don't lose information.** All content from the original CLAUDE.md must exist somewhere after migration.
- **Don't create empty files.** Only create categories/files that have real content.
- **Prefer small, thematic files** over a single large file per category.
- **Group related sections** into a single file — don't create one file per paragraph.
- **Classification is the most important step.** If classification is wrong, the whole migration loses value. Ask for user confirmation.
- **Respect the project's language.** If the CLAUDE.md is in English, docs/ go in English. If in Spanish, in Spanish. If mixed, keep mixed.
