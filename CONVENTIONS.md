# CONVENTIONS.md — authoring rules

The rules every file follows. Humans and agents follow the identical process. The authoritative
cross-repo spec is the
[content-repo standard](https://github.com/sudhir13s/TheAIAtlas/blob/main/docs/content-repo-standard.md);
this file is the `frameworks`-domain instance.

## Slugs and file names

- Slugs are **lowercase, hyphen-separated, ASCII** — no spaces, no underscores. Example:
  `build-a-rag-app`, `fine-tuning`, `vector-dbs`. A `framework` slug is the project's catalog id
  (`pytorch`, `hugging-face-transformers`).
- The file name is `<slug>.md` and **must equal** the `slug` frontmatter field.
- A file lives in the folder mapped to its `type` in `schema/registry.json`
  (`use-case` → `use-cases/`, `framework-category` → `categories/`, `framework` → `frameworks/`).
- **Frontmatter keys are `snake_case`** at every depth (`short_description`, `framework_id`).

## IDs and references

- `id` = `<type>/<slug>` (e.g. `use-case/build-a-rag-app`). Globally unique, **immutable**.
- **Every link is an ID** (`<type>/<slug>`) that must resolve to an existing record. Dangling
  references fail validation. This covers `related`, `related_use_cases`, a framework's `category`,
  `alternatives` and `ecosystem_connections`, and every framework reference in a category or use
  case (`defacto.framework_id`, `rising[].framework_id`, `alternatives[].framework_id`), which is
  `framework/<slug>`, and every `blocks[].options[].record` and `blocks[].browse.record` of a use
  case (a framework, model, benchmark, category or task record, in any repo). The site reader strips the
  `use-case/` and `framework/` prefixes so the pages receive bare slugs.

## Frontmatter

Base fields on **every** file: `id`, `type`, `slug`, `schema_version`, `title`, `tags`, `updated`,
`sources`. Optional base fields: `related`, `aliases` (other written names, so later sources can
match the record), `locked` (field paths no job may change; a human edits them). Each type adds its
own fields — see `schema/<type>.schema.json`. Put **structured/reference data in frontmatter**
(arrays, stacks, plans, reading lists) so it stays machine-parseable; the body carries only prose.

- `tags`: lowercase, hyphen-separated.
- `updated`: ISO date (`YYYY-MM-DD`).
- `sources[]`: `{ url, title, trust }` — `trust` in `[0,1]`. Open-source-first; cite, do not copy.
- `schema_version`: the version of the type's schema. Every schema fixes the value (`framework`: `3.2`, every other type: `3.1`) and a record with any other is refused; a breaking change raises it and converts every record.
- **No unknown fields** on any type, at the top level or inside a block of fixed shape.
- **Model-written text carries one `provenance` block**, defined once in `schema/_shared.schema.json` and identical in every atlas content repository: `quotes` (each written field mapped to the source spans it rests on), and the Critic's `review` with the `generated_by` job run. A record a person wrote has none.

## Body sections

- Prose lives under `##` headings. The **required sections** and their order per type are declared in
  `schema/registry.json → types.<type>.sections`; `optional_sections` may be absent and, when present,
  follow the required ones in the declared order.
- The body is for human readers. The web pages (`/frameworks/getting-started`,
  `/frameworks/categories`) render from frontmatter, so keep every UI-visible fact in frontmatter.

## Per-type specifics

- **use-case** — "I want to build X: what do I need?". Carries `goal`, `stages[]` (2 to 4 ordered
  lanes of the system: `id`, `name`, `note`), `blocks[]` (ordered by where they sit in the system:
  `id`, `stage`, `name`, `purpose`, `options[]`, `how_to_choose[]`, optional `browse`), `learn_next[]`
  and `related_use_cases[]` (IDs). An option is an Atlas record (`record`) or, until the Atlas has
  one, `name` + `url`; `choice` is `default` (exactly one per block, listed first) or `alternative`.
  No install commands or day plans. `label` is the short goal name; `order` controls display order.
  Body section: Overview.
- **framework-category** — a per-category landscape. Carries `short_description`, `why_it_matters`,
  an optional single `defacto` framework (absent until someone has judged it), `rising[]`,
  `alternatives[]`, `key_concepts[]` and `canonical_reading[]`. `label` is the
  category name; `layer` (required: `build`, `train`, `data`, `run`, `operate`, `domain` or `other`)
  files it under a layer of the AI stack and `order` sorts it within the layer. Every category is
  listed by the site; one without `defacto` simply shows no default pick. All body sections
  (Overview → Landscape → Notes) are optional.
- **framework** — one framework, library or tool. `status` says who wrote the record: `curated`
  (a person; `subcategory`, `description`, `best_for`, `key_features`, `use_cases` and `pros` are
  then required) or `discovered` (the discovery step, from repository facts alone; `frameworks-sync`
  may then write its `description`, `best_for` and `not_ideal_for` from the project's README, with
  their `provenance`). `kind` is `framework` (code you build inside),
  `library` (code you call) or `tool` (a program or service you run); it is absent on a record
  copied from GitHub facts alone, because no fact says which it is. `category` is a
  `framework-category/<slug>` ID. Authored fields: `tagline`, `description`, `best_for`,
  `not_ideal_for`, `key_features`, `use_cases`, `pros`, `cons`, `language`, `languages_supported`,
  `subcategory`, the three URLs, `maintained_by`, `maturity`, `backing`. A record names **at least
  one link**: `github_url`, `docs_url` or `website_url`; one with none is refused (delete it). The
  optional `package` (`registry`: `pypi` or `npm`, and `name`) is the published package whose
  downloads and version the sync reads, trusted as declared: set it when the package's metadata
  does not link the repository, or when the repository's languages do not show where it is
  published. The licence is `license_spdx` (one
  SPDX identifier) or, when compound or proprietary, `license_note` (the original text). GPU
  support is not a field here: it lives, with its source pages, in the `framework-support` record
  of the hardware content repo whose `framework` names this record.
  `alternatives` and `ecosystem_connections` are lists of `framework/<slug>` IDs. The agent-owned
  block `registry_signals` holds the numbers that change (`github_stars`, `downloads_monthly`,
  `latest_version`, `latest_release_date`) with `observed_at` and `source`; an unknown value is
  absent, never `0`. `backing.orgs` names each organization by the ID of its record in the
  models repository (`organization/<slug>`) when it has one, else by name. No body section: the
  prose is `description`, stored once.

## Sourcing

Open-source-first, zero plagiarism. Prefer official framework documentation, open papers, and public
repositories. Reference paywalled material only as a cited pointer, never as copied text. Record
everything in `sources[]`.
