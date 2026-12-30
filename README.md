# Universal Artifact SDK

> **Implements:** `artifact-sdk/v1` · **Emits:** `evaluable-artifact/v3` (reads v2 for migration) · **Spec:** [`SPEC.md`](SPEC.md) · **Why:** [`MOTIVATION.md`](MOTIVATION.md)

Research artifacts contain the evidence behind a paper: code, data, experiments, results, proofs,
analyses, and the links between them. Today that structure is usually flattened into prose and
files arranged for a human reader. Every reviewer, script, or agent must then rediscover which
result supports which claim and how strongly that evidence can be checked.

The **Universal Artifact SDK** is a small, vendor-neutral authoring API that prevents that
information loss. A research producer declares the structured facts it already knows — the paper's
claims, their evidence, what ran, and in which environment — and the SDK writes a versioned,
machine-legible submission. Humans, CI jobs, scripts, and agents can all consume the same artifact
without a prose round-trip or submission-specific scraping.

The vision is **deterministic-first, human-authoritative artifact evaluation**: automate structural
and reproducibility checks where evidence permits, preserve human judgment where interpretation is
required, and make missing support visible instead of guessed. The model applies beyond runnable
experiments to qualitative studies, analyses, proofs, and systems or design work. This SDK is the
**producer side only**; it does not review, score, badge, or issue verdicts.

**Learn more:** read the project [`MOTIVATION.md`](MOTIVATION.md) and
[`SPEC.md`](SPEC.md), or skim the [overview slides](docs/presentations/overview/slides.pdf); see the [ACM Artifact Review and Badging
policy](https://www.acm.org/publications/policies/artifact-review-and-badging-current) and
[NISO reproducibility terminology](https://www.niso.org/standards-committees/reproducibility-badging)
for the evaluation context. Related research includes
[CORE-Bench](https://arxiv.org/abs/2409.11363),
[REPRO-Bench](https://arxiv.org/abs/2507.18901), and
[Ara: Agent-Native Research Artifacts](https://arxiv.org/abs/2604.24658)
([project](https://github.com/ARA-Labs/Agent-Native-Research-Artifact)).

## Judge and reviewer (experimental)

> [!WARNING]
> **Experimental.** The judge and reviewer are a draft specification, not a released product.
> The reference implementation is not published. The [example reviews](docs/examples/reviews/README.md)
> are AI-generated and reflect **no human judgement** on the papers they analyze.

The SDK produces artifacts; a downstream **judge** checks them and a **reviewer** drafts a
review for a human. The [judge and reviewer specification](docs/judge-reviewer-spec/README.md)
defines that evaluator in language-neutral terms: a paper adapter turns a PDF into an artifact,
the judge runs deterministic checks on claims and evidence, and the reviewer drafts grounded
questions that cite the paper. A human reviewer makes every decision; the reviewer never sets a
score or verdict.

- **Spec:** [`docs/judge-reviewer-spec/`](docs/judge-reviewer-spec/README.md)
- **Explorer spec:** [`docs/artifact-explorer-spec/`](docs/artifact-explorer-spec/README.md), a
  static, read-only site that links each claim to its evidence, the judge's verdict, and the
  review findings that cite it. It is optional and reads the judge and reviewer outputs without
  changing that spec.
- **Reader spec:** [`docs/artifact-reader-spec/`](docs/artifact-reader-spec/README.md), how any
  tool opens an artifact read-only, tolerates common authoring mistakes, and classifies it
  (`full-artifact`, `spec-artifact`, `paper+evidence`, `paper-only`).
- **AEBench writer spec:** [`docs/aebench-writer-spec/`](docs/aebench-writer-spec/README.md),
  which turns an artifact into a [Cupola](https://github.com/cupola-org/cupola) task (Cupola
  succeeds AEBench) whose oracle re-runs the experiments and compares the regenerated numbers.
  Its [evaluation contract](docs/aebench-writer-spec/evaluation.md) (`aebench-loop/v1`) turns a
  finished Cupola run into an evaluation record with per-claim verdicts.
- **End-to-end example:** [`examples/benford-e2e/`](examples/benford-e2e/README.md), a code-free
  Benford's Law artifact and its Cupola task; an implementation built from its specs alone
  scores 4/4 ([walkthrough](examples/benford-e2e/GUIDE.md)).
- **Example output:** [two AI-generated reviews of public papers](docs/examples/reviews/README.md)
- **Browse the examples:** [explorer views of both reviews](https://microsoft.github.io/universal-artifact-sdk/)
  (AI-generated, no human judgement)
- **Overview:** [slides](docs/presentations/overview/slides.pdf)

## Install

```bash
npm install @microsoft/universal-artifact-sdk
# or
python -m pip install universal-artifact-sdk
```

`dist/` is built automatically on publish (via the `prepare` script), so the installed package is
ready to import — no build step on your side.

### Import (ESM)

```ts
import {
  createArtifact, addEnvironment, addDataset, addExperiment,
  addTrace, addResult, addClaim, attachPaper, writeSubmission,
} from "@microsoft/universal-artifact-sdk";
```

### Import (Python 3.10+)

```python
from universal_artifact_sdk import (
    Claim, Result, add_claim, add_result, create_artifact, write_submission,
)

artifact = create_artifact(id="expt-42", title="Feedback-driven contraction")
add_claim(artifact, Claim(id="C1", statement="Feedback improves contraction"))
add_result(artifact, Result(id="R1", validates=["C1"], evidence="results.csv", kind="metrics"))
write_submission(artifact, "./out", stage_from=".")
```

The native Python binding uses dataclasses and snake_case names, ships type information
(`py.typed`), and exports a single explicit public surface. It is versioned in lockstep
with the npm package and implements the same `artifact-sdk/v1` contract; it does not
invoke Node.js. Both bindings are held to one shared conformance corpus, and each can
reopen the other's submissions. Byte-level output may differ — compliant YAML emitters
quote and wrap differently — so cross-binding equivalence is semantic, not byte-for-byte.
See [`python/examples/quickstart.py`](python/examples/quickstart.py) and
[`PYTHON_BINDING.md`](PYTHON_BINDING.md).

## Quickstart

```ts
import {
  createArtifact, addEnvironment, addDataset, addExperiment,
  addResult, addClaim, writeSubmission,
} from "@microsoft/universal-artifact-sdk";

const a = createArtifact({ id: "expt-42", title: "Feedback-driven contraction" });

addEnvironment(a, {
  name: "primary",
  image: { reference: "reg/artifact:1.2", digest: "sha256:abc…" },
});

addDataset(a, {
  id: "sample_corpus",
  location: { kind: "external", uri: "https://example.org/corpus.tar.gz", sha256: "def…", access: "public" },
  prepare: "tar -xzf corpus.tar.gz -C ./data",
});

addExperiment(a, {
  slug: "posterior_contraction",
  directory: "experiments/posterior_contraction",
  run: { command: "python run.py --seed 0", entrypoint: "run.py", seed: 0 },
  uses_data: [{ dataset: "sample_corpus", at: "data/corpus.parquet" }],
  runs_in: "primary",
});

addResult(a, {
  id: "R1",
  produced_by: "posterior_contraction",
  validates: ["C1"],
  evidence: "experiments/posterior_contraction/contraction.csv",
  kind: "metrics",
  locators: {
    kl_final:   { column: "kl_divergence", row: "final" },
    kl_initial: { column: "kl_divergence", row: "0" },
  },
});

addClaim(a, {
  id: "C1",
  statement: "Posterior contraction improves with more feedback rounds.",
  paper_ref: { section: "5.2", figure: "3" },
  // `validator` (singular) is sugar for a one-element `validators` list
  validator: {
    kind: "builtin", name: "monotonic",
    input: { result: "R1", series: ["kl_initial", "kl_final"] },
    params: { direction: "decreasing" },
  },
});

const report = writeSubmission(a, "./out", { stageFrom: "." });
// → ./out/{manifest.yml, claims.yml, results.yml, datasets.yml, SHA256SUMS, .sdk/state.json, …}
if (report.incomplete) console.warn("incomplete:", report.warnings);
```

A fuller example — a qualitative claim with a trace and **attest-gates-inspect** validators — is
in [`test/worked-example.test.ts`](test/worked-example.test.ts) (mirrors SPEC Appendix A).

## Runnable example

[`examples/quickstart.mjs`](examples/quickstart.mjs) is a standalone, copy-pasteable script that
builds the minimal artifact above and writes a conforming submission. After building the SDK, run it:

```bash
npm install && npm run build
node examples/quickstart.mjs
```

It prints the files written and the generated `manifest.yml`.

## The API

| Call | What it declares |
|------|------------------|
| `createArtifact({ id, title })` | new, empty artifact (in memory) |
| `openSubmission(dir)` | reopen an existing submission to iterate (§4.1) |
| `addEnvironment(a, {…})` | the container image, by reference (§2.5) |
| `addDataset(a, {…})` | an input data source: `in_artifact` \| `in_container` \| `external`, optional `study` ethics block (§2.7) |
| `addExperiment(a, {…})` | a runnable unit + exact run instructions (§2.2) |
| `addTrace(a, {…})` | the record of what actually ran (§2.2.1) |
| `addResult(a, {…})` | an output: `produced_by` + `validates` + evidence + `locators`/`support` (§2.3) |
| `addExhibit(a, {…})` | a typed exhibit connecting a claim to a figure/table/proof/derivation/listing; `path` (or a `statement` for a proof) + `validates` (§2.3.1) |
| `addClaim(a, {…})` | a statement + one or more `validators`; optional `stance` (`hypothesis`\|`finding`) + `tested_by` (§2.4, §2.4.1, §3) |
| `addAssessment(a, {…})` | a whole-submission dimension (usually evaluator-written) (§2.1.1) |
| `attachPaper(a, {…})` | the paper PDF + optional source / claims / references export (§2.6) |
| `attachResearchAgent(a, {…})` | optional producer Q&A witness: pinned `model` + `grounding_sources` (§2.9) |
| `configureJournal(a, { policy, actor, onMissingRationale? })` | set the rationale-elicitation policy for the edit history (§2.8, §4.2) |
| `abandonExperiment` / `failExperiment` / `supersedeExperiment` / `purgeExperiment` | record an experiment's disposition — what was tried and why it was dropped (§2.2.2) |
| `listAbandonedExperiments(a)` / `listJournal(a)` | inspect the retained non-active experiments + the edit history |
| `addContribution(a, { id, statement, … }, ctx?)` | optional candidate advance declaration, not a novelty verdict (§2.4.2) |
| `getContribution` / `listContributions` / `removeContribution` | inspect or withdraw declarations without removing claims |
| `writeSubmission(a, dir, opts?)` | structural validation + serialize to `evaluable-artifact/v3` (§5, §7) |

- **`add*` is upsert-by-id**: calling it with an existing id/slug **replaces** that element, so an
  artifact is edited across iterations, not rebuilt. `remove*` / `get*` / `list*` complete the
  editor surface.
- **Every mutation is journaled with a rationale (§2.8, §4.2).** Each mutating call accepts an
  optional `ctx = { actor?, rationale? }`; `configureJournal` sets whether a missing rationale is
  `required` (throw), `prompt` (ask an `onMissingRationale` callback — the seam a producing harness
  wires its agent into), or `warn` (default: record + flag). This captures **why** an experiment was
  added or dropped — intent a VCS diff cannot recover.
- **`removeExperiment` is a soft-remove**: it tags the experiment `abandoned` and **retains** it (with
  a `DISPOSITION.md` marker) so what was tried is never lost; `purgeExperiment` is the rationale-gated
  hard delete.
- **Claims carry an author `stance` (§2.4.1)**: `finding` (default) asserts a demonstrated result and
  is assessed on substantiation; `hypothesis` is a proposed statement — pair it with `tested_by` +
  experiment disposition so a *refuted* hypothesis reads as an honest **negative result**, not an
  unsubstantiated claim.
- **A submission may ship a research agent (§2.9)**: `attachResearchAgent` records an optional
  producer Q&A witness (persona file `research-agent.md` + a pinned `model` and `grounding_sources`
  in the manifest). It is advisory and **audited** by a downstream evaluator — an evidence source,
  never an authority. Optional: omit it and the corresponding `agent_faithfulness` dimension is
  simply unassessable.
- **A claim can point at a typed exhibit (§2.3.1)**: `addExhibit` connects a claim to the
  non-numeric artifact that substantiates it — a `figure`, `table`, `proof`, `derivation`, or
  `listing`. Unlike a Result (a re-analyzable measurement), an exhibit defaults to the `inspect`
  validation mode (a reviewer reads the rendering); a `proof` defaults to `re-execute` and may
  carry a formal `statement` in place of a rendered `path`. Optional and additive — a submission
  with no exhibits emits no `exhibits.yml`.
- **`writeSubmission` is idempotent**: re-emitting an unchanged artifact rewrites the same bytes;
  it never clobbers producer-authored blobs (paper, evidence, traces, reflection).
- **`stageFrom`** (optional): a root the SDK copies referenced blob files from into the submission.
  Omit it if you place blobs into the output directory yourself.

## Declare candidate contributions

Contributions are optional and independent of claim count. The SDK records declarations,
never decides significance, originality, or qualification. Full field definitions and
citation semantics are in [SPEC §2.4.2](SPEC.md#242-contribution--candidate-advance-not-an-assessment).

```ts
import { addContribution } from "@microsoft/universal-artifact-sdk";

addContribution(artifact, {
  id: "N1",
  statement: "A method addressing an important narrow problem",
  supporting_claims: ["C1"],
  significance: { problem: "Rare failures", impact: "anticipated", evidence: ["claim:C1"] },
  provenance: { kind: "author-declaration" },
}, { rationale: "Record the proposed advance" });
```

```python
from universal_artifact_sdk import (
    ChangeContext, Contribution, ContributionProvenance, ContributionSignificance,
    add_contribution,
)

add_contribution(
    artifact,
    Contribution(
        id="N1", statement="A method addressing an important narrow problem",
        supporting_claims=["C1"],
        significance=ContributionSignificance(
            problem="Rare failures", impact="anticipated", evidence=["claim:C1"],
        ),
        provenance=ContributionProvenance(kind="author-declaration"),
    ),
    ctx=ChangeContext(rationale="Record the proposed advance"),
)
```

Only nonempty `id` and `statement` are required. Missing/empty support is a legal draft
warning; duplicate or dangling support is an error. Existing bibliography identities
come from `paper.references_export`, not an SDK novelty database. Pure validation may
receive `{ referenceIds: [...] }` / `reference_ids=[...]`; writes resolve readable
YAML/JSON/BibTeX exports automatically, warning when identities are unavailable.

Writers emit the optional `contributions.yml` index through `paths.contributions`,
include it in inventory, checksums, and generated state, and preserve unknown nested
extension fields on reopen. A hash/snapshot ownership check refuses accidental overwrites.
Empty-index removal deletes only unchanged SDK-generated content; authored edits remain
on disk but detached from the manifest. [SPEC §5.2](SPEC.md#52-contribution-index-ownership)
defines the exact adoption/removal policy.

### v2 migration

`openSubmission` / `open_submission` accepts v2 and v3. Calling the writer explicitly
migrates v2 to v3; **all writes emit v3**, including artifacts without contributions,
without mutating the caller's version field. Legacy callers may omit the new collection.
The old v2 schema is unchanged; v3 uses its own canonical schema. Unknown future
nonempty versions are rejected.

**Do not rewrite v3 with an old SDK.** Historical v2 runtimes did not consistently
enforce version gates, so a version stamp cannot retroactively make deployed binaries
reject v3. Upgrade the writer or enforce the format gate in the host. This development
release does not imply an upstream release.

## What the SDK checks (and what it doesn't)

The SDK does **structural** validation only (SPEC §7): required fields, legal enums, and
referential integrity (result→experiment/claim, experiment→dataset, trace `covers`→experiment,
claim `tested_by`→experiment, validator `gated_by`→an `attest` validator on the same claim), and
that `external` datasets carry a `sha256`. Hard problems throw `StructuralError`; "incomplete but
legal" cases (a claim with no validator, a not-yet-present evidence file) are **warnings** in the
returned report.

**Semantic** judgment — do results actually support claims, do validators pass — stays with a
downstream evaluator. Keeping the SDK's checks structural (schema-derived, identical across
bindings) avoids cross-language drift.

## Scope

Implemented: the full object model, the builder API, `writeSubmission` (serialization + evidence
inventory + `SHA256SUMS` + `.sdk/state.json`), structural validation, and `openSubmission`.

The canonical [v3 JSON Schema](schema/evaluable-artifact-v3.schema.json) is authored here and the
emitted model is tested against it. The SDK only *declares* validators; *executing* them is the job
of a downstream evaluator, whose behavior is specified in the
[artifact judge and reviewer specification](docs/judge-reviewer-spec/README.md).

## Related work

[Ara (Agent-Native Research Artifacts)](https://arxiv.org/abs/2604.24658) is closely related work
on machine-operable research packages that preserve scientific logic, executable specifications,
exploration history, and claim-grounding evidence. Ara defines a broader research lifecycle and
toolkit; this SDK defines a small producer API and vendor-neutral interchange contract. See
[Relationship to Ara](MOTIVATION.md#relationship-to-ara) for the conceptual mapping, evidence, and
scope boundaries. This project does not currently claim Ara protocol compatibility.

## Develop

TypeScript binding:

```bash
npm run typecheck        # tsc --noEmit
npm test                 # deterministic TypeScript tests
npm run test:coverage    # vitest + v8 coverage
npm run build            # emit dist/
```

Python binding (3.10+):

```bash
python -m pip install -e ".[dev]"
python -m pytest python/tests            # deterministic Python tests
python -m mypy                           # strict, configured in pyproject.toml
python -m ruff check python parity
python -m build --outdir dist-python     # never dist/, which belongs to npm
python -m twine check --strict dist-python/*
```

Cross-binding conformance — runs the shared corpus in `parity/cases` through both
bindings, then reopens each binding's output with the other:

```bash
npm run test:parity
```

The schemas and `parity/cases/*.json` are authored sources, not generated files.
After editing the v3 schema or reviewed cases, `npm run test:parity` regenerates both
bindings' observations under ignored `parity/.scratch/` and validates bidirectional
cross-open. It never regenerates expected answers from implementation output.

## Contributing

This project welcomes contributions and suggestions. See [`CONTRIBUTING.md`](CONTRIBUTING.md)
for details, including the Contributor License Agreement (CLA). See [`SECURITY.md`](SECURITY.md)
for reporting security issues, and [`SUPPORT.md`](SUPPORT.md) for how to get help.

## Code of Conduct

This project has adopted the
[Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more
information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or
contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or
comments.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of
Microsoft trademarks or logos is subject to and must follow
[Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks).
Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion
or imply Microsoft sponsorship.

## License

[MIT](LICENSE) © Microsoft Corporation
