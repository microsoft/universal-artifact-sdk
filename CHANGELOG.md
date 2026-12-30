# Changelog

All notable changes to the npm and Python bindings of `artifact-sdk/v1`.

The format follows [Keep a Changelog](https://keepachangelog.com/); versions are
pre-1.0. Releases through 0.8 emitted `evaluable-artifact/v2`; 0.9 changes the write
boundary to v3 while retaining v2 reads. Package versions stay in lockstep.

## [Unreleased]

### Added
- Schema v3: optional result fields `output_path` (where re-running `produced_by` writes the
  evidence) and `volatile` (evidence keys a correct re-run does not reproduce byte for byte)
  (SPEC §2.3).
- Spec: `aebench-loop/v1` ([`docs/aebench-writer-spec/evaluation.md`](docs/aebench-writer-spec/evaluation.md)),
  the evaluation contract that fills `evaluation-record.yml` from a Cupola run: inputs, run →
  record mapping, per-claim verdicts (`pass`/`fail`/`unverifiable`/`unassessable`), status versus
  score, provenance checks, `IM-*` errors and warnings, and rescores. Adopted from Bo's
  (`bastoica`) importer in `generative-artifact-explorer`. Addresses #99 §1.

### Changed
- AEBench writer spec §8: `results_compared` is the number of results the task compares, not
  the number of `result:` checks that ran; §8 now points to `aebench-loop/v1`. Reader spec §7.3:
  an evaluator may add top-level keys to the record.
- Artifact Explorer spec (`artifact-explorer/v1`, DRAFT; addresses #99 E1–E4):
  - Markdown links: `embedded` is one level deep, and the new top-level key `markdown_links`
    (added within `artifact-explorer/data/v1`) holds a flat link table in which each Markdown
    file appears once, so shared files and cycles no longer grow or crash a build (§3.1).
    Follows Bo's independent build (bastoica).
  - The explorer renders the Artifact Reader's repaired view; each repair is a build warning
    with its `RD-` code (§2.2, §2.3, §2.6, §3.2, §3.12; scenario X11).
  - Manifest encoding gate: for direct artifact input, a manifest (including a `manifest.yaml`
    variant) that is not valid UTF-8, contains a NUL byte, or is detected as UTF-16/UTF-32 by
    YAML 1.2 §5.2 (with or without a byte-order mark) is a format-gate rejection (exit 2), not
    an absent manifest. Inside a sealed run's snapshot the Reader's case C applies (read as
    absent, warning), so the site shows what the judge evaluated (§2.3, §2.4; X98, X115, X118).
  - Every JSON input is parsed as I-JSON (RFC 7493): repeated member names, `NaN`/`Infinity`,
    lone surrogates, a byte-order mark, or a top-level non-object make the file unparsable
    (exit 2 for a sealed run) (new §2.8). Credit: Bo SP-04 (bastoica).
  - New conformance scenarios X111–X118 (§7.9); scenario counts move to §7.10.
- The npm package requires Node.js 22 or later (`engines.node` `>=22`); Node.js 20 reached
  end of life in April 2026. CI tests Node.js 22 and 24.
- Development: vitest and `@vitest/coverage-v8` 5.0.3; Dependabot updates the vitest
  packages together.

## [0.9.0-rc.1] — development fork, 2026-10-14

### Added
- Both bindings declare/edit/get/list/remove optional contributions, with journal target
  `contribution`, full significance/originality/provenance metadata, open paper locators,
  many-to-many supporting claims, and preservation of unknown nested extension fields.
- Canonical `schema/evaluable-artifact-v3.schema.json`, used directly for contribution
  shape validation in both runtimes. Draft support is a warning; duplicate IDs, malformed
  fields and dangling known claim/result/bibliography identities are errors. No semantic
  significance/originality/qualification verdicts are produced.
- `contributions.yml` via `paths.contributions`, inventory `has_contributions` /
  `contribution_count`, checksums and hash-guarded generated state. Conservative
  open snapshots permit intentional editing; external edits cannot be silently
  overwritten/deleted or resurrected after index removal.
- Shared declaration/edit/removal/migration fixtures and expanded binding tests for
  path safety, no-clobber, citations, schema alignment and extension preservation.

### Changed
- `FORMAT_VERSION` is `evaluable-artifact/v3`. All writes emit v3; v2 can be opened
  and explicitly migrated by writing, without mutating the caller's version field.
  Unsupported future versions are rejected. The v2 schema is unchanged.
- TypeScript freeze lifted for this coordinated development. Unrelated #32 behavior
  remains deferred.
- npm version `0.9.0-rc.1`; the matching Python project version uses the same spelling
  (normalized to `0.9.0rc1` in Python distribution metadata). `jsonschema` is now a Python
  runtime dependency for contribution schema validation.

### Security
- Both bindings check and read `paper.references_export` through a single open file
  descriptor, so the file cannot be swapped between the check and the read.

### Compatibility warning
- Already deployed v2 SDK runtimes did not gate every read/write by version; the new
  stamp cannot retroactively fix them. Upgrade contribution-unaware writers or enforce
  a host-side version gate before processing v3. This fork has not published upstream.

## [0.8.0]

### Added
- First-class native Python 3.10+ distribution, `universal-artifact-sdk`, imported as
  `universal_artifact_sdk`. It provides authored dataclasses and the complete
  snake_case authoring, validation, inventory, serialization, reopening, lifecycle,
  and journaling API, exported through an explicit, maintained `__all__`.
- Root Hatchling packaging with the canonical schema packaged as data, deterministic
  YAML 1.2 emission via `ruamel.yaml`, `py.typed`, and separate `dist-python/` build
  output that never touches the npm `dist/` directory.
- A language-neutral conformance corpus in `parity/cases`, described by
  `parity/case.schema.json`, covering the complete worked example, every model
  collection and validator kind, partial artifacts and warning behavior, all experiment
  dispositions and rationale policies, authored/generated classification, safe-path
  rejection and reserved-path collisions, optional-index omission, schema and
  referential failures, nested extension keys and top-level drop behavior, ambiguous
  YAML scalars, fixed-clock journal snapshots, staging replacement and missing-blob
  warnings, frozen reflection and stale-index reclassification, builder defaults,
  upserts and removals, `gated_by` on every validator kind including `attest`, a
  non-active disposition whose rationale is omitted, `dataset.study.extra` alongside an
  unknown sibling key on the same block, and null values inside opaque
  producer-authored maps. Two runners execute the same cases, assert the reviewed
  expectations, and then reopen each other's output: Python opens the TypeScript
  submission and TypeScript opens the Python submission, comparing the full normalized
  models, reports, ledgers and documents.
- CI, Dependabot, CodeQL, and release automation for both bindings. The Python matrix
  covers the minimum supported 3.10 and the newest stable 3.14, and enforces strict
  typing, lint, tests, package build, `twine check --strict`, and a clean-environment
  wheel install. PyPI publishing uses GitHub Actions trusted publishing; it requires an
  administrator to configure the PyPI project/trusted publisher before the first
  release.

### Changed
- The lockstep distribution version is now `0.8.0`. The emitted format version remains
  `evaluable-artifact/v2`; frozen files under `src/` were not changed.

## [0.7.0]

Adds **typed exhibits** — a first-class, optional way to connect a claim to the
non-numeric artifact that substantiates it (a figure, table, proof, derivation, or
code listing). **Additive and backward-compatible**: the emitted format id
(`evaluable-artifact/v2`) is unchanged, `exhibits.yml` is written only when at least
one exhibit exists, and a submission that never calls `addExhibit` produces
byte-for-byte identical output to `0.6.0`.

### Added
- **`Exhibit` element and `exhibits` collection** (`SPEC.md` §2.3.1). An exhibit
  carries `id`, `type` (`figure` | `table` | `proof` | `derivation` | `listing`),
  `caption`, and `validates` (the claim ids it supports), plus optional `path`
  (a `proof`/`derivation` may substitute a formal `statement` for a rendered file),
  `produced_by`, `from_result`, `statement`, `depends_on`, `validation_mode`,
  `source`, `alt_text`, `language`, and `order`.
- **Builder API**: `addExhibit`, `getExhibit`, `listExhibits`, `removeExhibit`
  (mirroring the Result API; add-or-replace with journal entries).
- **`defaultExhibitValidationMode(type)`**: exhibits default to `inspect` (a human
  reads the rendering), except `proof` → `re-execute` (run the checker) — distinct
  from Result defaults, which is the gap typed exhibits close.
- **Validation**: id/type/caption required; `path` required unless a `proof`/`derivation`
  substitutes a `statement`; safe relative `path`/`source`, `validation_mode` enum, and
  referential integrity for `produced_by` (→ experiment), `from_result` (→ result),
  `validates` (→ claim), and `depends_on` (→ exhibit, with self-dependency and cycle
  detection).
- **Evidence inventory**: `has_exhibits` / `exhibit_count`.
- **Schema**: `exhibits` top-level property and `exhibit` definition in
  `schema/evaluable-artifact-v2.schema.json`.

## [0.6.0]

Release-infrastructure, documentation, and toolchain hardening for the public
open-source release. **No runtime or public-API changes** and **no change to the
emitted `evaluable-artifact/v2` format** — output is byte-for-byte identical to
`0.5.0`. This release exists to publish the first npm build from the public repo
through the release-gated pipeline.

### Added
- **Release-gated npm publish pipeline** (`.github/workflows/publish.yml`): builds,
  type-checks, tests, verifies the git tag matches `package.json`, and publishes
  `@microsoft/universal-artifact-sdk` with npm provenance on GitHub Release.
- **CodeQL scanning**, **Dependabot** (npm + GitHub Actions), and **`CODEOWNERS`**.
- **`MOTIVATION.md`** explaining why the SDK exists, linked from the README; authors
  named in the `SPEC.md` byline.

### Changed (toolchain / metadata — no runtime or API impact)
- Package metadata polished for npm publish.
- Dev/CI dependencies bumped: `typescript` 6.0.3 → 7.0.2, `@types/node`,
  `actions/checkout`, `actions/setup-node`, `github/codeql-action`.

## [0.5.0]

### Added
- **`human_interaction` trace kind.** `Trace.kind` gains a dedicated `human_interaction` value for
  human-in-the-loop logs (reviewer clarifications + stage-gate decisions) — a record of *oversight*,
  not of a *run*. It carries no `terminal_state`. Consumers **MUST exclude** it from run-oriented
  dimensions (execution authenticity, trace-report faithfulness); it is instead auditable
  human-oversight evidence for interactive review. Producers should set
  `kind: "human_interaction"` (previously such logs were filed under `other`, which a consumer could
  not distinguish from a run trace). The emitted format id is unchanged; the value is additive and
  the union stays open. See SPEC §2.2.1.

### Changed (toolchain — no runtime/API impact)
- **Dev dependencies bumped** to `typescript@^6.0.3`, `vitest@^4.1.9`, `@vitest/coverage-v8@^4.1.9`.
  TypeScript 6.0 no longer auto-includes ambient `@types/node`, so `tsconfig.json` now sets
  `compilerOptions.types: ["node"]` (fixes `TS2591: Cannot find name 'node:fs'` under the new
  compiler). No change to emitted output or the public API.

## [0.4.0]

### Security
- **Safe relative paths enforced on all producer-declared blob paths.** Every path a producer
  declares — `result.evidence`, `dataset.location.path`/`sample.path`, `trace.path`,
  `paper.pdf`/`source`/`claims_export`/`references_export`, `experiment.directory`,
  `research_agent.path`/`grounding_sources` — is now validated (in `validateStructure`) and
  re-checked at write time (`writeSubmission`). Absolute paths, drive-letter/backslash forms,
  `.`/`..` segments, paths inside `.sdk/`, and collisions with SDK-generated files
  (`manifest.yml`, `claims.yml`, `results.yml`, `datasets.yml`, `traces.yml`, `assessments.yml`,
  `journal.yml`, `reflection.md`, `SHA256SUMS`) are rejected. Previously these flowed unvalidated
  into `join(outDir, rel)` / `cpSync`, so a `..`/absolute path could write or copy **outside** the
  submission directory — a real risk when path fields are LLM/agent-derived. Backward-compatible for
  well-formed submissions.

### Changed
- **Paper: `pdf` or `source` (SPEC §2.6)** — a paper may now be carried as a compiled `pdf`, as
  `source` (LaTeX/Markdown — a single file or a multi-file directory staged verbatim), or **both**;
  a `paper` block requires at least one (previously `pdf` was mandatory). `attachPaper({ source })`
  with no `pdf` is now valid. Prompted by a real submission that shipped multi-file `.tex` and no
  compiled PDF. Backward-compatible: existing `pdf`-only papers are unaffected.

## [0.2.0]

First republish since `0.1.0`, folding in the process-transparency and evidence-source
work plus two correctness fixes. All additions are optional and backward-compatible.

### Added
- **Experiment disposition + provenance journal** (`abandonExperiment`, `failExperiment`,
  `supersedeExperiment`, `purgeExperiment`, `configureJournal`, `listJournal`): retain what
  was tried and *why* — attempted/failed/superseded experiments and a narrated, append-only
  edit history (`journal.yml`), so a refuted attempt reads as an honest negative result.
- **Claim stance** (`stance: "hypothesis" | "finding"` + `tested_by`): distinguish a proposed
  statement under test from a demonstrated result.
- **Research agent** (`attachResearchAgent`): an optional producer-shipped, evidence-grounded
  Q&A witness (`research-agent.md`) with a pinned `model` + `grounding_sources`.
- **Environment digest pinning**: `addEnvironment` auto-fills `image.digest` from a reference
  that already embeds one (`repo@sha256:…`, offline); `writeSubmission` warns (never errors)
  when an image has no effective digest. New `pinnedDigest(reference)` helper.
- **Runnable example**: `examples/quickstart.mjs` — a standalone script that writes a minimal
  submission. Now shipped in the package.

### Fixed
- **Authored-vs-generated ledger** (`.sdk/state.json`): staged producer blobs (paper, evidence,
  traces, research agent) are now classified `authored_files`, not `generated_files`, independent
  of whether `stageFrom` was passed — making the "never clobber authored blobs on re-emit"
  invariant enforceable. Internal bookkeeping only; no API change.
- **Rationale enforcement**: `abandonExperiment` and `supersedeExperiment` now correctly require
  a rationale (SPEC §2.2.2 / §4.2).

## [0.1.0]

Initial release: the core authoring API (`createArtifact`, `addEnvironment`, `addDataset`,
`addExperiment`, `addTrace`, `addResult`, `addClaim`, `addAssessment`, `attachPaper`,
`openSubmission`, `writeSubmission`), the builtin validator catalog, structural validation from
the generated JSON Schema, and serialization to the `evaluable-artifact/v2` layout.
