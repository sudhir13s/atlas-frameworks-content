# Changelog

All notable changes to `ai-frameworks-content`. Grouped by schema version / release. Follows
[Keep a Changelog](https://keepachangelog.com/) conventions.

## [Unreleased]

### Schema 3.2 for `framework`: `provenance` for model-written prose (additive)

All 182 `framework` records were converted to `3.2` by changing `schema_version` only; `updated`
was left alone.

- **Added** `provenance` to `schema/_shared.schema.json`, the same definition in every atlas
  content repository: `quotes` (each written text field mapped to a list of source spans), and
  `generated_by` (`job`, `run_id`) with `review` (`score`), stated together on text a job wrote.
- **Added** `framework.provenance`: a discovered record whose `description`, `best_for` and
  `not_ideal_for` a model wrote from the project's README states their spans there. No record
  carries it yet.
- **Changed** the descriptions of `best_for` and `not_ideal_for`: a comma-separated list of
  short phrases, as the records already hold them.

### Schema 3.1 (a declared package, a required link; additive field, tighter rule)

All records were converted to `3.1` by changing `schema_version` only; `updated` was left alone
except on the records whose content changed.

- **Added** optional `framework.package` (`registry`: `pypi` or `npm`, and `name`): the published
  package whose downloads and version the sync reads. It is believed as declared, without the
  check that the package's metadata names the repository, and npm is read whatever the record's
  languages are.
- **Changed** a `framework` must carry at least one of `github_url`, `docs_url` or `website_url`;
  a record with none is refused.
- **Set** `package` on dify, mem0, CopilotKit, DirectML and RAGFlow.
- **Added** the former repository names as `aliases` on LlamaFactory, MediaPipe and MetaGPT, so
  their packages, whose metadata still names the old repository, are matched.

### Schema 3.0 (a stated `status`, strict schemas, a real version; breaking)

All 180 records were converted by the consumer's `atlas migrate frameworks-restructure`. The
conversion only moved, renamed, derived or deleted; `updated` was left alone.

- **Added** `framework.status`: `curated` (a person wrote the record; `subcategory`,
  `description`, `best_for`, `key_features`, `use_cases` and `pros` are then required) or
  `discovered` (the discovery step copied it from repository facts; none of them is required).
  The version number used to say this: the 83 records at `1.1` are `curated`, the 68 at `1.2`
  `discovered`.
- **Changed** `schema_version` to a constant of each schema (`3.0`); a record with any other
  value is refused.
- **Changed** to strict: no unknown field at the top level of any type, in `sources[]`,
  `learn_next[]`, a framework reference or a reading item. No record held an undeclared field.
- **Changed** `framework.backing.orgs`: an organization with a record under exactly that title
  in the models repository is named by its ID (17 entries, 10 organizations: Apple, Google
  DeepMind, Hugging Face, Meta, Microsoft, NVIDIA, OpenAI, Tencent, Ultralytics, deepset); the
  other 57 stay names.
- **Removed** the Overview body section of the 83 curated frameworks: each was a word-for-word
  copy of `description`, which is now its only home. `framework` has no body section.
- **Removed** `framework-category.did_you_know`, which no record held.
- **Kept** as written: the 282 `framework.use_cases` phrases (none names a `use-case` record),
  and both `language` (the implementation language) and `languages_supported` (the languages
  it can be used from): they differ in meaning, and on one record in value.

### Schema 2.4 (GPU support moves to the sourced hardware records)

- **Removed** `gpu_support` from `framework`, its template and the conventions, and from the 83
  records that carried it: its flags cited no source. Which compute platforms a framework supports
  is stated, with the source page of each, by the `framework-support` record of the hardware
  content repo whose `framework` field names the framework record. Six frameworks have one
  (PyTorch, TensorFlow, JAX, ONNX Runtime, vLLM, DeepSpeed); the others show no GPU support.
  Records keep the `schema_version` they were authored against and stay valid.

### Schema 2.3 (framework fields without a source)

- **Removed** `first_release`, `learning_curve`, `community_size`, `signal_strength` and
  `backing.funding_or_parent` from `framework`, its template and the conventions: no record carries
  them. No record was converted; records authored against 1.1 or 1.2 stay valid.

### Content (category accuracy pass)

- **Changed** the default pick reason and every rising and alternative reason in the ten
  categories that name frameworks: each now states only what the framework's own repository or
  documentation says it is or does. Popularity, speed multiples and adoption claims are gone.
- **Changed** `description` and "when you need it" text in those categories to plain statements;
  the fine-tuning and inference lines cite the QLoRA and PagedAttention papers for their figures.
- **Removed** `framework/autogen` from the agents category's rising picks: its repository is
  archived and points new users to Microsoft Agent Framework. The semantic-kernel reason now names
  that successor.
- **Removed** every `did_you_know` list and every `Overview`, `Landscape` and `Notes` body section
  from the category records. The site shows none of them and they cited no source. All are
  optional in the schema and the registry.
- **Changed** further-reading links that had moved to their current pages (LangGraph, CrewAI,
  LangChain, LlamaIndex, vLLM, PyTorch, JAX, Lightning, Weights & Biases), and set `sources` to the
  pages each record now relies on.

### Content (framework accuracy pass)

- **Changed** 54 framework titles to the name each project gives itself in its README or
  documentation (for example `firecrawl` to Firecrawl, `pytorch_geometric` to PyG (PyTorch
  Geometric), `FAISS` to Faiss); the previous spelling is kept in `aliases`.
- **Changed** 124 taglines to the project's own one-line description, without emoji, calls to
  action, superlatives or marketing fragments; hand-written taglines of the older records were
  replaced by the project's wording.
- **Changed** the editorial fields of the 85 hand-written records (description and Overview,
  best and not-ideal fits, features, use cases, pros, cons, languages, maintainer, backing, GPU
  support, maturity, ecosystem links): only statements the project's README, documentation, licence
  file or registry page supports remain. Rankings, comparisons, adoption claims, opinion and every
  number outside `registry_signals` are gone; documented limitations such as archived status stay.
- **Removed** `first_release`, `learning_curve`, `community_size`, `signal_strength` and
  `backing.funding_or_parent` from those records: no primary source supported them.
- **Changed** licences found to differ from the repository's licence file (Weaviate, LiteLLM,
  Seldon Core, Megatron-LM, Claude Agent SDK, Pinecone, Comet, LangSmith, Weights & Biases),
  maintainers of moved repositories (DVC to Treeverse, Great Expectations to Fivetran, Ragas to
  Vibrant Labs), and moved GitHub and documentation addresses; dead ones were removed.

### Schema 2.2 (fine-tuning methods as options)

- **Changed** `use-case` option `record` also accepts `fine-tuning-method/<slug>` (a record of the
  models content repo), so a block can point at a method such as LoRA. This loosens a rule, so no
  record was converted; records authored against 2.1 stay valid.
- **Changed** the "Adaptation method" block of `use-case/fine-tune`: its LoRA, QLoRA and full
  fine-tuning options now name `fine-tuning-method/lora`, `fine-tuning-method/qlora` and
  `fine-tuning-method/full-fine-tuning` instead of an outside link; the LoRA text now says
  "selected linear layers", as the method record does.

### Content (observability category)

- **Added** the `observability` category ("Observability & Tracing", layer `operate`).
- **Changed** `langfuse`, `arize-phoenix` and `langsmith` move from `evaluation` to `observability`:
  their own documentation describes them first as observability and tracing platforms. The
  `evaluation` description no longer mentions tracing.

### Schema 2.1 (category layers)

- **Added (breaking)** `framework-category.layer`, required: `build`, `train`, `data`, `run`,
  `operate`, `domain` or `other`. The categories page groups categories by it. All 18 category
  records carry it and `schema_version: 2.1`.
- **Changed** every category is listed by the site; a category without `defacto` shows no default
  pick instead of being left out. `order` now sorts within a layer.

### Schema 2.0 (use cases as building blocks)

- **Changed (breaking)** `use-case` is now "I want to build X: what do I need?". A record carries
  `goal`, `stages[]` (2 to 4 ordered lanes: `id`, `name`, `note`) and `blocks[]` (`id`, `stage`,
  `name`, `purpose`, `options[]`, `how_to_choose[]`, optional `browse`). An option is an Atlas record
  (`record`: `framework/`, `model/` or `benchmark/`) or, until the Atlas has one, `name` + `url`; its
  `choice` is `default` (exactly one per block) or `alternative`. `browse.record` points at the
  `framework-category/`, `task-group/` or `task/` record that holds the full list. Body section:
  Overview only.
- **Removed** from `use-case`: `languages`, `levels`, `stack`, `day1_plan`, `starter_templates`,
  `pitfalls`, `when_to_level_up`, `community`, `dont_use`; the body sections "Why this stack" and
  "Notes". Records authored against 1.x fail the new schema and must be rewritten.
- **Changed** the loader checks a block's `stage` exists in `stages`, each block has exactly one
  default option, and block ids are unique; every `record` and `browse.record` is a reference the
  loader resolves like any other, so a dangling one names the file.
- `framework` and `framework-category` records are unchanged.

### Schema 1.2 (framework discovery)

- **Changed** `framework`: `kind` is optional. A record copied from GitHub facts alone cannot say
  whether the project is a framework, a library or a tool, so it carries no `kind`. This loosens a
  rule, so no record was converted; records authored against 1.1 stay valid.
- **Added** the `framework-category/other` record, for repositories whose GitHub topics match no
  other category yet.

### Schema 1.1 (migration of the framework snapshot)

- **Added** the `framework` type (`frameworks/`, `framework/<slug>`): `kind` (framework, library,
  tool), `category` (ID), the authored fields of the snapshot, `license_spdx` or `license_note`,
  `alternatives` and `ecosystem_connections` (ID lists), and the agent-owned `registry_signals`
  block (`github_stars`, `downloads_monthly`, `latest_version`, `latest_release_date`,
  `observed_at`, `source`). Optional body section: Overview.
- **Added** the shared optional `aliases` and `locked` fields to every type.
- **Changed** every frontmatter key of `framework-category` and `use-case` to `snake_case`
  (`shortDescription` → `short_description`, `frameworkId` → `framework_id`, `day1Plan` →
  `day1_plan`, and so on, at every depth); the 10 category and 8 use-case records were converted.
- **Changed** framework references (`stack[].framework_id`, `defacto`, `rising[]`,
  `alternatives[]`) from catalog slugs to `framework/<slug>` IDs that resolve inside this repo.
- **Changed** `framework-category`: `defacto` is optional, and every body section is now optional
  (registry `optional_sections`), so a category with no editorial judgement yet needs only
  `label` and `short_description`.
- **Added** 92 `framework` records (one per entry of the framework snapshot) and 7
  `framework-category` records for snapshot categories no existing record covered (automl,
  computer-vision, distributed-training, edge-mobile, evaluation, nlp, reinforcement-learning).

### Added
- Repository scaffold to the content-repo standard: `meta.json`, `schema/registry.json`, the three
  JSON Schemas (`_shared`, `use-case`, `framework-category`), templates, and docs (`README`,
  `AGENTS`, `CONVENTIONS`).
- Initial content library (schema version 1.0), all cited against official framework documentation
  and cross-link-validated:
  - **8 getting-started use cases** — build a RAG app, build an agent, fine-tune an LLM, serve a
    model in production, train an LLM from scratch, deploy on-device, build an ML data pipeline,
    build a multimodal app — each with a concrete stack, day-1 plan, starter templates, pitfalls,
    what to learn next, community, and what not to use.
  - **10 framework categories** — LLM frameworks, training, inference, RAG, agents, data/ETL,
    experiment tracking (MLOps), vector DBs, fine-tuning/PEFT, and deployment/serving — each with the
    defacto choice, rising alternatives, key concepts, and canonical reading.

## Schema versions

- **2.4** — `framework` loses `gpu_support`.
- **2.3** — `framework` loses `first_release`, `learning_curve`, `community_size`, `signal_strength`
  and `backing.funding_or_parent`.
- **2.2** — `use-case` options may name a `fine-tuning-method/` record.
- **2.0** — `use-case` rebuilt as stages and building blocks with options (breaking).
- **1.0** — initial schema for the two frameworks content types (`use-case`, `framework-category`).
- **1.2** — `kind` of a `framework` record is optional; `framework-category/other`.
- **1.1** — `framework` type, `snake_case` keys, ID references for frameworks, shared `aliases`
  and `locked`, optional `defacto` and optional category body sections.
