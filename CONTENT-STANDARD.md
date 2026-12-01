# Standard: Portable Content Repos (`atlas-<domain>-content`)

> The contract for every `atlas-<domain>-content` repository and for every project or agent that
> reads one. These repos hold **content only** (Markdown, JSON Schema, SVG and docs, no code), so
> any project can vendor them and any person or agent can navigate them with no outside context.
> A repo that diverges from this document is non-conformant. Each repo carries a copy as
> `CONTENT-STANDARD.md`.

## 1. Purpose and principles

**These repos hold durable, reusable AI reference knowledge as portable data,** authored once and reused by many projects; TheAIAtlas is the first consumer.

1. **Content only, zero code.** Only Markdown, JSON Schema, SVG assets and Markdown docs; no scripts, packages or CI code. Tooling lives in the consumer (for TheAIAtlas: `packages/atlas-content`).
2. **Self-describing.** Two machine entrypoints (`meta.json`, `schema/registry.json`) plus human docs let any reader discover, validate and extend the repo from the repo alone.
3. **Dual-audience.** Every convention serves a human author and an agent alike: predictable structure, stable IDs, explicit links.
4. **Portable and versioned.** `schema_version` per file, semver tags, `CHANGELOG.md`, `LICENSE`; nothing couples a repo to one consumer.
5. **The Markdown is the source of truth.** Anything a consumer builds from it is derived and rebuildable; the repo holds no derived output.

## 2. Repository skeleton

**Every repo has the same top-level shape;** only the type folders vary.

```
atlas-<domain>-content/
├── README.md              # human entrypoint: what it is, structure, quick start
├── AGENTS.md              # agent entrypoint: discover, read, validate, extend
├── CONVENTIONS.md         # the rules: slugs, frontmatter, sections, IDs, links
├── CHANGELOG.md           # changes, grouped by schema_version or release
├── LICENSE                # reuse terms
├── meta.json              # machine entrypoint 1: repo descriptor
├── schema/
│   ├── registry.json      # machine entrypoint 2: type → folder, schema, ID prefix, sections
│   ├── _shared.schema.json# shared definitions (source, provenance, enums)
│   └── <type>.schema.json # one per type (JSON Schema draft 2020-12)
├── templates/<type>.template.md
├── <type-folder>/<slug>.md
└── assets/                # SVG files referenced by `figures[].asset`
```

**Which repository holds a record:**

- **One repository per top tab** of the site: models, evaluation, frameworks, hardware, research, news.
- **A record lives in the repository of the tab that shows it,** whatever job writes it.
- **A type may be registered in more than one repo** (`feed-item` is), as long as IDs stay unique.
- **A new repository is created only for a new top tab.**

## 3. The two machine entrypoints

**An agent reads these two files first and then knows how to handle the whole repo.**

### 3.1 `meta.json`: repo descriptor

Small and stable (no counts): what the repo is and where its contract lives.

```json
{
  "name": "atlas-models-content",
  "domain": "models",
  "title": "AI Models — reference knowledge",
  "schema_version": "3.1",
  "description": "Portable reference knowledge for AI models.",
  "entrypoints": {
    "human": "README.md",
    "agent": "AGENTS.md",
    "conventions": "CONVENTIONS.md",
    "registry": "schema/registry.json"
  },
  "types": ["model", "organization", "license", "task", "..."],
  "license": "CC-BY-4.0"
}
```

### 3.2 `schema/registry.json`: type map

**Maps every type to its folder, schema, ID prefix and body sections;** one read gives the whole authoring and validation contract.

```json
{
  "schema_version": "3.1",
  "shared": "schema/_shared.schema.json",
  "types": {
    "hyperparameter": {
      "folder": "hyperparameters",
      "schema": "schema/hyperparameter.schema.json",
      "id_prefix": "hyperparameter/",
      "sections": ["Definition"],
      "optional_sections": ["How It Works", "Calculation", "Worked Example", "What To Watch"]
    }
  }
}
```

### 3.3 Folder layout of a type: flat or dated

| Layout | Where a file lives | Used for |
|---|---|---|
| flat (default) | `<folder>/<slug>.md` | Reference records looked up by name |
| `dated` | `<folder>/<year>/<month>/<slug>.md` | Records that accumulate without end, such as the feed |

- **Year and month come from the record's own date,** never the day it was written, so a rerun never moves a file; no date → `<folder>/undated/`.
- **The slug stays unique across the whole type;** the ID is still `<type>/<slug>`.

## 4. File contract

### 4.1 Base frontmatter (every file, every domain)

```yaml
---
id: hyperparameter/learning-rate     # stable, globally unique "<type>/<slug>"; never changes
type: hyperparameter                 # must be a key of registry.json types
slug: learning-rate                  # lowercase, hyphenated, ASCII; equals the file name
schema_version: 3.1                  # the one value the type's schema allows
title: "Learning Rate"
tags: [training, optimization]       # lowercase, hyphenated
updated: 2026-07-16                  # ISO date of last edit
sources:                             # provenance; open-source first, cite, never copy
  - url: https://arxiv.org/abs/2001.08361
    title: "Scaling Laws for Neural Language Models"
    trust: 0.9
related: [hyperparameter/effective-batch-size]   # optional; resolvable IDs, never titles
---
```

**Mandatory:** `id`, `type`, `slug`, `schema_version`, `title`, `tags`, `updated`, `sources`. Each type adds its own fields in `schema/<type>.schema.json`.

### 4.2 Body sections and type patterns

**Prose lives under `##` headings in the declared order;** structured data (lists, matrices, settings) lives in frontmatter so it stays machine-readable. Required and optional sections are declared in `registry.json`.

**Patterns the types follow** *(each type's schema is the full contract)*:

- **Model-written text carries one `provenance` block** (section 4.3). A passage the source cannot support is absent; the word `unknown` is never stored.
- **Who wrote it decides which fields exist:** a `feed-item` a model wrote states `relevance` and `provenance`; one copied by code states neither.
- **Counts, not thresholds:** a record keeps what was measured and the verdict (a `research-direction`'s `selection` and `activity`); rule thresholds live in the consumer's configuration.
- **Parameters, not drawings:** a figure is stored as the numbers it is computed from (`visual` on teaching records); the consumer draws it.
- **Rules a consumer derives from:** `framework-support` states which platforms a framework supports, so a GPU's support is derived, not stored per GPU. Unknown is not unsupported.
- **Facts alone, origin stated:** a `framework` is `curated` (a person wrote the prose) or `discovered` (facts, plus prose a model may write from the README with its `provenance`).
- **Structured lists with one optional passage:** an `atlas-weekly-issue` holds its lists in frontmatter and an optional `## Introduction`.
- **Two classifications on a model:** `model_category` (what it is for) and `model_kind` (how it is built, which decides the allowed architecture blocks).

### 4.3 Provenance of model-written text

**Every record whose text a model wrote carries the same `provenance` block,** defined once in `_shared.schema.json` (`$defs/provenance`) and identical in every repo.

```yaml
provenance:
  generated_by: { job: models-sync, run_id: 41 }   # the job run that wrote the text
  review: { score: 9.0 }                            # the Critic's score, 0 to 10
  quotes:                                           # text field -> the source spans it rests on
    summary: ["Phi-2 is a Transformer with 2.7 billion parameters."]
    intended_use: ["Direct adoption for production tasks without evaluation is out of scope."]
```

- **`quotes` keys the text field:** a frontmatter field (`summary`, `description`) or a body section's heading in snake_case (`why_it_matters`, `introduction`); each type lists the keys it allows.
- **One span per passage,** or one per sentence where each sentence is checked against its own (a research direction).
- **`generated_by` and `review` come together:** on text a job wrote and the Critic passed. Text a model wrote outside a job keeps `quotes` only.
- **No block on text a person wrote or code copied;** a type with no model-written text never refers to it.

### 4.4 Authored figures: `diagram_svg`

**An `architecture-era` record may carry one hand-authored SVG** in the `diagram_svg` field (a YAML block scalar). The consumer sanitises it and colours it from the classes below, so both themes work.

- **One root:** `<svg class="atlas-figure" viewBox="0 0 W H" role="img" aria-label="...">`, no `width` or `height`.
- **Forbidden:** `<style>`, `<script>`, `<foreignObject>`, and colours in attributes (`fill`, `stroke`, `style`).
- **Text:** 10 to 12 px in figure units.

| Kind | Classes |
| --- | --- |
| Text | `d-title`, `d-label`, `d-note`, `d-math` |
| Shapes | `d-box`, `d-node`, `d-frame`, `d-fill-soft` |
| Roles | `d-role-input`, `d-role-embedding`, `d-role-position`, `d-role-attention`, `d-role-feedforward`, `d-role-router`, `d-role-output`, `d-role-vision`, `d-role-audio`, `d-role-projector` |
| Lines | `d-line`, `d-line-strong`, `d-line-accent`, `d-line-back` |
| Arrow heads | `d-arrow`, `d-arrow-accent`, `d-arrow-strong` |

### 4.5 IDs and relationships

- **`id` is `<type>/<slug>` and immutable;** a rename is a breaking change (note it in `CHANGELOG.md`, update referrers).
- **Every cross-reference is an ID, never a title,** so the consumer can detect dangling links.
- **A name with no record is named text, not a guessed ID** (`license_note`, `gpu_name`); a record sets one of the two, never both.
- **A reference may point into another content repo;** the consumer resolves IDs across every mounted repo.
- **No reverse link is stored;** the consumer derives "what points here" from the links.

## 5. Validation

- **The JSON Schema travels with the content** (`schema/`); **validation runs in the consumer** (the repo has no code).
- **Strict records:** an undeclared field is refused, fixed-shape blocks are closed, and `schema_version` is a constant per type.
- **A schema failure or dangling reference fails the load** and names the file.
- **Every fact is stored once;** anything derivable is derived by the reader.

## 6. Consumption and git-submodule mechanics

**How a change reaches a content repo and its consumer**

```mermaid
flowchart LR
    AUTHOR(["Person"]) -->|"author, validate, commit"| REPO[("atlas-domain-content<br/>main branch")]
    JOB["Consumer job<br/>own clone"] -->|"validated, diff-only,<br/>one commit per run"| REPO
    REPO -->|"pull"| JOB
    REPO -->|"pinned by SHA at release"| SUB["Consumer submodule<br/>content/"]
    REPO -->|"latest"| LOADER["Consumer loader"]
    SUB -->|"reproducible"| LOADER
```

- **Mounted as a git submodule pinned by commit SHA,** never branch-tracked at build time.
- **By hand:** author, validate, commit. Fields written by hand can be listed in `locked`, and automated writers never overwrite them.
- **By a job run:** the consumer's job works in its own clone, validates each record, writes only files that differ, never deletes, commits once per run with job, run and item count, and never force-pushes.
- **The clones are the current state; the pins are the reproducible one.** A pin bump's `git show --stat` shows exactly one `Subproject commit` line.

## 7. Versioning and reuse

- **`schema_version`** is per file, fixed by the type's schema and mirrored in `meta.json` and `registry.json`; minor bump for additive fields, major for breaking ones, with every record converted in the same change and a `CHANGELOG.md` entry.
- **Semver tags** mark releases; a consumer pins a tag or SHA.
- **`LICENSE`** governs reuse; the default is `CC-BY-4.0` unless a repo states otherwise. Content is open-source first and citation-based.

## 8. Authoring workflow (human or agent)

1. Read `meta.json`, then `schema/registry.json`.
2. Copy `templates/<type>.template.md`.
3. Fill the frontmatter and required sections; link by ID.
4. Validate against `schema/<type>.schema.json`.
5. Check every referenced ID resolves.
6. Commit; the consumer bumps its pin at release.

## 9. Conformance checklist

- [ ] Only Markdown, JSON Schema, SVG and Markdown docs; no code files.
- [ ] `meta.json` and `schema/registry.json` present and consistent.
- [ ] Every file has the full base frontmatter with a stable `<type>/<slug>` `id`.
- [ ] Every type has a schema, a template and declared sections.
- [ ] Every relationship is a resolvable ID.
- [ ] `README.md`, `AGENTS.md`, `CONVENTIONS.md`, `CHANGELOG.md`, `LICENSE` present.
