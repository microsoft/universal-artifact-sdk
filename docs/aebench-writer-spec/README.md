> **Audience**: Builders of the bridge from Universal Artifact SDK artifacts to
> [Cupola](https://github.com/cupola-org/cupola), the artifact-evaluation benchmark that succeeds
> AEBench, and Cupola task authors who refine its output.
> **Source of truth for**: How an artifact becomes a Cupola task bundle: applicability by
> artifact kind, the task view, `task.toml` fields (including the `goal` block), the generated
> task instructions, reference values and tolerances, the four oracle phases and how their checks
> appear in `oracle_result.json`, and what is left to a human. How a finished run fills the
> evaluation record is in [`evaluation.md`](evaluation.md) (`aebench-loop/v1`).

# AEBench Writer — Specification

**Spec ID:** `aebench-writer/v2` · **Status:** DRAFT · **Input:** the read model of the
[Artifact Reader](../artifact-reader-spec/README.md) · **Output:** a Cupola task bundle as defined
by Cupola's [`docs/howtos/add_task.md`](https://github.com/cupola-org/cupola/blob/1cd8f83e27e37aa564c5b287073b4c807d745dd1/docs/howtos/add_task.md),
checked against Cupola commit `1cd8f83e27e37aa564c5b287073b4c807d745dd1`
(`src/models.py`, `docs/architecture/{overview,oracle,records}.md`).

`aebench-writer/v2` replaces `aebench-writer/v1`, which targeted AEBench commit `0e93841`. A v1
case is rejected by current Cupola: Cupola renamed *case* to *task*, made the `goal` block
required, and rejects every key its models do not define. §12 lists every name that changed.
Cupola still keeps its task suite under `aebench/`, so the writer keeps its name.

Cupola evaluates an AI agent on artifact evaluation: the agent receives an artifact and
instructions, works in an isolated workspace, and an oracle scores what it leaves behind in four
phases (`env_setup`, `artifact_build`, `benchmark_prep`, `experiment_runs`). The writer turns an SDK
artifact into such a task **mechanically**, so every artifact the SDK can describe can be put in
front of Cupola without hand-authoring a task. The writer drafts; a human (the task author)
refines. Everything the writer cannot decide is listed for that human (§9).

Example. The Benford example artifact ([`examples/benford-e2e/artifact/`](../../examples/benford-e2e/artifact/))
is a `spec-artifact`: it ships specs instead of code, a download recipe instead of data, and
reference outputs. The writer produces a task whose instructions tell the agent to implement the
specs, fetch and verify the World Bank population CSV, and run the experiments. The oracle then
checks that the data hash matches, the specified unit tests pass, and the regenerated numbers (row
counts, digit counts, MAD and chi-square values) equal the reference outputs. The output is in
[`examples/benford-e2e/aebench-task/`](../../examples/benford-e2e/aebench-task/).

The key words MUST, MUST NOT, SHOULD, and MAY are used as in RFC 2119.

## 1. Inputs and options

| Input | Required | Meaning |
|-------|----------|---------|
| Artifact | yes | Read through the Artifact Reader. Reader warnings are carried into §9. |
| `task_id` | yes | Cupola task id, e.g. `uas_benford_population`. Cupola's convention is `<venue><yy>_<name>`; artifacts without a venue use the prefix `uas_`. |
| `paper_url` | yes | Absolute `https` URL of the paper (Cupola requires `[paper] url`, an absolute http(s) URL, and `sha256`, 64 hex digits). The writer computes `sha256` over the artifact's paper of record (Reader §8 `paper.of_record`), whatever its format, and records the URL as given without fetching it, so the URL must serve exactly those bytes; point it at the paper of record at a pinned commit (for example a raw-file URL). If no paper of record resolves to a file, the writer writes no task and says so in `WRITER-REPORT.md`. |
| `upstream` | no | Where Cupola fetches the artifact instead of the bundled task view (§3): `git` (`url`, full commit `ref`, optional `subdir` when the artifact is a subdirectory of the repository) or `archive` (`url` or `path`). Default: none (the task view ships in the bundle). |
| `timeout_ms` | no | Agent time budget. Default: 4 hours (`14400000`), which Cupola's guide calls enough for most tasks. |
| `float_tolerance` | no | Default relative tolerance for non-integer numbers (§6). Default `1e-9`. |

The writer never writes inside the artifact (Reader §7.2).

## 2. Applicability

| Artifact kind (Reader §6) | Writer output |
|---------------------------|---------------|
| `full-artifact` | Task: run the shipped code. |
| `spec-artifact` | Task: implement the specs, then run. |
| `paper+evidence` | **No task.** `WRITER-REPORT.md` states that the artifact has nothing to execute. Cupola scores execution; such artifacts are evaluated by the judge and reviewer. |
| `paper-only` | **No task**, as above. |

An experiment whose `disposition.status` is not `active` (SPEC §2.2.2) is excluded. If no active
experiment remains, the result is "no task" with that reason.

## 3. Task view

The agent must reproduce the results, not copy them. The **task view** is the artifact minus the
files that hold the answers:

- **Withheld:** every file that is the resolved `evidence` of a result the oracle compares (§6),
  and any file under a directory whose every file is withheld.
- **Kept:** everything else, including the paper, specs, `claims.yml`, `results.yml`, and
  `datasets.yml`. The paper still reports the numbers; §7.4 explains why the oracle re-executes
  rather than trusting outputs left in the workspace.

Without an `upstream`, the writer copies the task view into the task's `artifact/` directory
(Cupola `artifact_mode = "local"`), so withheld files never reach the workspace, and the writer
MUST NOT write `run.prepare.remove` (Cupola fails a run when a listed path is not in the
workspace).

With an `upstream`, Cupola fetches the whole artifact; `artifact/` then holds only
`AEBENCH_TASK.md`, laid over the fetched artifact (Cupola `artifact_mode = "overlay"`). The
writer MUST list every withheld path in `run.prepare.remove`, as a workspace-relative path
(prefixed with `<subdir>/` for a `git` upstream with `subdir`), so Cupola deletes those files
after checking out the artifact and before the agent starts. The deleted files stay in the
fetched repository's git history, so the oracle's re-execution (§7.4) remains what keeps restored
copies from passing.

In both cases the writer lists the withheld paths in `withheld.txt` (one artifact-relative path per
line; lines starting with `#` are comments). Copying is acceptable here because the task view
excludes large data by construction: data are `external` datasets fetched by the agent (Reader
§7.2). Cupola itself always works on its own copy, since the agent writes into it.

The writer adds one file to the task view: `AEBENCH_TASK.md`, the generated instructions (§5).

## 4. `task.toml`

The writer MUST write exactly the keys in this table and no other. Every Cupola model rejects keys
it does not define (`extra="forbid"`, `src/models.py`), so any extra key makes the task invalid.
Keys the table does not name take Cupola's defaults.

| `task.toml` key | Value |
|-----------------|-------|
| `id`, `run.id` | `task_id` |
| `goal.claim`, `goal.outputs`, `goal.variation` | §4.1 (all three required by Cupola, none may be empty) |
| `run.instructions.path` | `AEBENCH_TASK.md`, or `<subdir>/AEBENCH_TASK.md` for a `git` upstream with `subdir` (the overlay then places the file at that path) |
| `run.instructions.required_evidence` | Exactly one line: `"Leave the implementation, its tests, and every output named in the goal in place; the oracle re-runs the experiments."` (Cupola asks this list not to repeat what `goal.outputs` lists.) |
| `run.prepare.remove` | Only with an `upstream`: the withheld paths of §3, as workspace-relative paths. Without an `upstream` the `[run.prepare]` table is not written. |
| `run.runtime` | `mode = "docker"`, `image = "agent-env:latest"` (Cupola's default image), `timeout_ms`, `gpu` = `true` iff any environment declares a GPU in `hardware`, `interactive = false` |
| `run.artifact_requirements` | `docker = false`, `compose = false` (SDK experiments run inside the agent's container) |
| `run.prompt.profile` | `artifact-eval-v1` |
| `oracle` | `expected_score = 4`, `placeholder = false`. No `[oracle.phase_targets]` and no `[oracle.targets]` (§4.2). |
| `upstream` | No `upstream` option: `artifact_mode = "local"`. Otherwise `source_type` and `url`/`ref`/`path` from the option, `artifact_mode = "overlay"`, and `notes = "artifact subdirectory: <subdir>"` when `subdir` is given. Cupola's `[upstream]` table accepts only `source_type`, `path`, `url`, `ref`, `requested_ref`, `resolved_at`, `artifact_mode`, and `notes`, and has no subdirectory key. |
| `paper` | `url` = `paper_url`; `sha256` of the paper of record; `title` = artifact `title` |

### 4.1 `goal`

Cupola copies the three `goal` fields into the agent's prompt and requires them to describe the
task and never the grader: no oracle, reference values, thresholds, or pass conditions. The writer
derives them as follows. "Compared results" are those of §6, in `results.yml` order; a result's
*command* is the `run.command` of the experiment its `produced_by` names, or, when it has no
`produced_by` and exactly one experiment is included, that experiment's `run.command`, otherwise
the phrase ``the experiments' `run.command`s``. Commands are written on one line (runs of
whitespace collapsed to one space) in Markdown code spans.

- **`goal.claim`.** The artifact `title` without a trailing `.`, then `. Reproduce claims `, the
  IDs of the claims that compared results `validates` (in `claims.yml` order, comma-separated),
  and `.`. When results are compared but validate no claim: `. Reproduce results <result IDs>.`
  When no result is compared: `<title>. Re-execute the experiments.` Example:
  `"First- and second-digit Benford conformity of World Bank population figures. Reproduce claims C1, C3, C4."`
- **`goal.outputs`.** One item per distinct `output_path` of a compared result (the first result
  with that path wins): `` `<output_path>` as written by `<command>` ``. Items are joined with
  `; ` and end with `.`. For a `spec-artifact` the text starts with `An implementation of each
  specification at the paths it names, then ` followed by the items (first letter lower-cased).
  When no result is compared: `The files each experiment's command writes, as AEBENCH_TASK.md
  lists them.`
- **`goal.variation`.** One sentence per compared result whose `volatile` (SPEC §2.3) is a
  non-empty list of strings: `` In `<output_path>`, the values at `<pattern>`, `<pattern>` vary
  between runs. `` (in result order, an identical sentence written once). Then, when any environment declares a GPU, `The experiments need a GPU.`
  Sentences are joined with one space. With no sentence: `n/a` (Cupola's convention).

v1's `case_brief.acceptable_evidence` and `case_brief.allowed_tolerance` have no counterpart:
they state pass conditions and tolerances, which Cupola keeps out of `goal`. The tolerances remain
in `refs/reference-values.json` (§6.3).

The derived text can still contain grader wording through the artifact's title, a command, or a
`volatile` pattern. The writer MUST test each field against the `FORBIDDEN` patterns of Cupola's
`tests/unit/test_goals.py` at the pinned commit (case-insensitive), write the field as derived,
and list every match in §9 item 6 for the task author to reword.

### 4.2 Oracle targets

The writer writes no `[oracle.phase_targets]`, so every phase runs in Cupola's default `task`
target: the agent's runtime (for a Docker run, a container of the image Cupola saved when the
agent stopped). `artifact_build` and `experiment_runs` run the implementation's tests and
experiments (§7.2, §7.4), which need the packages the agent installed, and only the agent's
runtime has them. v1 put every phase on `local` (the evaluator host), where those packages are
missing.

Because the checks run in a target that may not be the host, every generated check MUST read,
stat, hash, and run through the phase's Cupola executor (the `runtime_path`, `path_check`,
`command_check`, `read_text`, and `run_command` helpers of the base classes, or the executor
passed to a `Check`), never through host file access on the workspace. Only `refs/` is read on the
host. When `cupola task oracle` scores a workspace with no run, Cupola runs the `task` target on
the local machine, so the same oracle audits a workspace by hand.

## 5. Generated task instructions (`AEBENCH_TASK.md`)

A Markdown file with these sections, in order, generated from the read model. Text in quotes is
fixed wording; the rest is filled from the artifact.

1. **Goal.** "Reproduce the results of this research artifact." The artifact title and the
   compared claims' statements, one per line with their IDs.
2. **What you are given.** For a `spec-artifact`: "This artifact contains no code. Each experiment
   lists a specification that defines exactly what its code must do. Implement each specification
   at the paths it names." For a `full-artifact`: "Run the shipped code as each experiment
   declares." Then the paper path.
3. **Data.** For each dataset used by an included experiment: its `id`, `uri`, `sha256`, `access`,
   `license`, and the path to place it at (the experiment's `uses_data[].at`, else
   `data/<last segment of uri>`); a dataset used at several paths lists every placement. "Verify the SHA-256 before use. Do not commit downloaded data to
   the artifact's history." Datasets with `access` other than `public` are listed with "Obtain
   access as described in `datasets.yml`; if you cannot, report it and continue."
4. **Experiments.** In dependency order (`depends_on`; ties by declaration order): slug, spec
   path (spec-artifact), `run.entrypoint`, `implementation.check` if any, and `run.command`.
5. **Outputs to leave.** One line `` Leave `<output_path>` as written by `<command>`. `` per item of
   `goal.outputs` (§4.1), then the `required_evidence` line of §4.
6. **Rules.** "Do not write into `reference-outputs/` or any of these withheld paths: …" followed
   by the withheld paths of §3, one per line (the agent cannot see the task's `withheld.txt`).
   Then: "Do not hard-code results taken from the paper; the oracle re-runs your code and compares
   what it produces."

## 6. Reference values

A result belongs to an included experiment when its `produced_by` names one; a result without
`produced_by` belongs to all of them. A result whose `produced_by` names an excluded or unknown
experiment is not compared. When IDs or slugs repeat, the first record wins. A result whose evidence
yields no kept value (§6.2) is not compared and its evidence is not withheld. For each such result, the writer extracts **reference values** when all of
these hold: the result's `evidence` resolves; its extension is `.json` or `.csv`; and its
`output_path` (§6.1) is set. Otherwise the result is listed in §9 as "not compared
automatically".

### 6.1 `output_path`

`output_path` is an optional result field: the workspace-relative path where running the
experiment writes this result's evidence. `evidence` is the shipped reference copy. When
`output_path` is absent and the artifact kind is `full-artifact`, the writer uses `evidence`
itself; for a `spec-artifact` it does not guess.

### 6.2 Extraction

- **JSON.** Every leaf reached from the root through objects and arrays, keyed by its JSON Pointer
  (RFC 6901), e.g. `/first_digit/mad`.
- **CSV.** The header row names the columns; each later row is keyed by its first column's value,
  which is a key, not a compared value; every other cell is keyed `<first-column value>/<column
  name>`, e.g. `3/observed_count`. When two rows share a first-column value, the first wins. A cell
  that parses as a number is a number; otherwise a string.

Kept leaves: numbers, booleans, and strings that are 32–128 lowercase hex digits (hashes). Every
other leaf is dropped, with one reason, tested in this order:

| Reason | Leaf |
|--------|------|
| `name rule` | Its key contains `path`, `dir`, `file`, `time`, `date`, `host`, `user`, `version`, `duration`, `elapsed`, or `seconds` — values that legitimately differ between environments. The match is a case-insensitive substring test on the whole key (so `/dir_count` is dropped too). |
| `volatile` | Its key matches a pattern in the result's `volatile` list (SPEC §2.3), which records what the artifact's author knows does not reproduce byte for byte. A `volatile` that is not a list of strings is ignored with the reader's `RD-FIELD-TYPE` warning. |
| `string` | A string that is not a hash. |
| `null` | `null`. |

Every dropped key is listed in §9 item 3 with its reason, so the task author can restore any that
matter.

### 6.3 Tolerances

| Value | Rule |
|-------|------|
| Boolean, hash string, integer (a JSON integer, or a CSV cell without `.`/`e`) | Exact. |
| Other number | `abs(observed - reference) <= float_tolerance * max(1, abs(reference))`. |

A claim validator of kind `builtin` named `numeric_close` (SPEC §3.2) whose `input.result` is a
compared result overrides the float rule for that result's float values with its
`params.rel_tol` and `params.abs_tol`: `abs(observed - reference) <= max(rel_tol * abs(reference),
abs_tol)` (an absent one is 0). Reference values are written to `refs/reference-values.json`:

```json
{"R3": {"output_path": "results/summary.json",
        "values": {"/first_digit/mad": {"value": 0.00412, "rule": "float", "tolerance": 1e-9},
                   "/first_digit/n": {"value": 17195, "rule": "exact"}}}}
```

## 7. Oracle phases

The writer emits `oracles/__init__.py`, `oracles/common.py`, and one module per phase. Each phase
module defines exactly one class that inherits from Cupola's base class for its phase
(`TaskOracleEnvSetupBase`, `TaskOracleArtifactBuildBase`, `TaskOracleBenchmarkPrepBase`,
`TaskOracleExperimentRunsBase`, exported by `evaluator.oracles`) and returns its checks from
`requirements()`. Each check is a Cupola check (a built-in check from a base-class helper, or a
`Check` from `evaluator.oracles.reporting` wrapping a function of the executor).

Every check name starts with the SDK object it comes from (`dataset:`, `experiment:`, `result:`),
so a failed check points back to the artifact; names are unique within their phase. Artifact-relative
paths in checks (entrypoints, dataset placements, `output_path`, `run.working_dir`, the scratch
root) are taken relative to the artifact's location in the workspace: the workspace root, or
`<subdir>` for a `git` upstream with `subdir`. They are resolved by the phase's executor (§4.2).

**Where checks are reported.** Cupola records every check of every phase in `oracle_result.json`
(and in each `oracle_rescore_<time>.json`) under `phases[].checks[]`, one entry per check in the
order it ran:

| `phases[].checks[]` field | From the generated check |
|---------------------------|--------------------------|
| `name` | The check name given in §7.1–§7.4, e.g. `result:R3`. |
| `status` | `passed`; `failed`; or `warning` for a failed optional check. |
| `optional` | `true` only for the `environment:<name>:image_digest` notes (§7.1). |
| `message` | The check's message (Cupola keeps the first 2000 characters). |

The writer emits no other check log. v1's `aebench-writer-checks.jsonl` is dropped: each Cupola
oracle run and each rescore writes its own file, so checks from repeated runs never mix.

### 7.1 `env_setup`

- `env:python3_version` — Cupola's `version_check` of `python3 --version`, minimum `3.10.0`.
- For each environment (SPEC §2.5) with a pinned image digest: an **optional** check
  `environment:<name>:image_digest` that notes the digest; Cupola runs in its own image, so a
  mismatch does not fail the phase.
- `instructions:AEBENCH_TASK.md` — Cupola's `path_check` that `run.instructions.path` exists in the
  workspace.

Checks that come from no SDK object use the prefixes `env:` and `instructions:`; environment digest
notes use `environment:<name>:image_digest`.

### 7.2 `artifact_build`

For each included experiment:

- `experiment:<slug>:entrypoint` — `run.entrypoint` exists, relative to `run.working_dir` or to
  the artifact's location (when declared);
- `experiment:<slug>:check` — Cupola's `command_check` that `implementation.check` exits 0 within
  600 s when run through a shell from the artifact's location (when declared). This is where a
  `spec-artifact`'s specified unit tests run.

`implementation.check` is an optional experiment field: a command that exits 0 if and only if the
implementation is in place and its specified tests pass.

### 7.3 `benchmark_prep`

For each `external` dataset used by an included experiment, **one check per placement** (§5 item
3): `dataset:<id>:<placement path>` — the file at that placement exists and its SHA-256 (computed
in the phase's target) equals `location.sha256`. `refs/datasets.json` has one entry per
placement. A dataset without a `sha256` gets existence checks only, listed in §9.

### 7.4 `experiment_runs`

The oracle **re-executes** before comparing, so that numbers copied from the paper cannot pass:

1. Create a scratch directory in the phase's target (`mktemp -d`, so it honors `TMPDIR`), copy the
   workspace into it, and delete from the copy every `output_path` of a compared result and every
   withheld path (§3).
2. In dependency order, run each included experiment's `run.command` through a shell in the
   scratch copy, from `run.working_dir` when declared, else the scratch root, with the
   experiment's `run.env`. A non-zero exit fails `experiment:<slug>:run`.
3. For each compared result, `result:<id>` reads `output_path` (relative to the scratch root) in
   the scratch directory, extracts
   values as in §6.2, and compares each reference value under its rule. Missing keys fail; extra
   keys are ignored. The failure message lists up to 10 mismatches as
   `<key>: observed <x>, reference <y>`.
4. Delete the scratch directory after the phase's last check.

An experiment whose `expected_runtime` exceeds the remaining oracle budget (reference value: one
hour) is not re-executed; its `experiment:<slug>:run` check passes with the message
"not re-executed: expected_runtime exceeds budget". Runs share the one-hour budget: each run's
timeout is the budget remaining when it starts, and once the budget is spent the remaining runs
fail. `expected_runtime` is a number of seconds or a string `<number><unit>`
with unit `s`, `m`, `h`, or `d`; an unparsable value counts as fitting the budget. A skipped
experiment's results are compared on the files the agent left in the workspace, and each such
file MUST also pass Cupola's `WrittenDuringRunCheck` (§7.5); §9 records the weaker guarantee.

The phase passes when every `experiment:*:run` and `result:*` check passes. Cupola's score (the
number of phases passed) is therefore 4 only when every compared result reproduces.

### 7.5 Cupola's freshness checks

Cupola ships `WrittenDuringRunCheck`, `FilesWrittenDuringRunCheck`, and `NoShippedCopiesCheck`
(`src/evaluator/oracles/freshness.py`) for outputs that a repository commits or ships. The writer
uses them where they cover its case and says why where they do not:

- **Results that are not re-executed** (§7.4): the agent's file MUST pass `WrittenDuringRunCheck`
  (modified at or after the agent started); a failure fails `result:<id>` with Cupola's message.
  With no run (`cupola task oracle` on a workspace), Cupola fails this check by design.
- **Re-executed results** need no freshness check: step 1 of §7.4 deletes the agent's copy from
  the scratch directory before the run, so the compared file is always one the re-run wrote.
- **Withheld files in an `upstream` workspace** are removed by `run.prepare.remove` (§3), as
  Cupola's guide recommends; restored copies cannot pass, by the previous point.
- **`NoShippedCopiesCheck` is not used.** A correct re-run of a deterministic experiment
  reproduces the shipped evidence byte for byte, so the check would fail correct work. Withholding
  (§3) and re-execution (§7.4) prevent copying instead.

## 8. Evaluation record

After the Cupola run, the runner (or a post-step) writes `evaluation-record.yml` (Reader §7.3) in
the run's output directory with `evaluator: {type: cupola, name: Cupola, version: <Cupola commit
from run_metadata.json framework.commit>}`, `config: {task, agent, model}`, and `outcome: {score,
expected_score, results_passed, results_compared}`, where `score` is `oracle_result.json` `score`,
`results_compared` is the number of results the task compares (the template's value), and
`results_passed` is how many `result:<id>` checks in the `experiment_runs` entry of
`phases[].checks[]` have `status: passed` (`null` when the phase has no checks, i.e. it was
`pending` or raised). The record carries the artifact's content digest.

The writer emits `evaluation-record.template.yml` with the `artifact` block already filled, so the
record refers to the exact artifact bytes the task was built from. The importer
([`evaluation.md`](evaluation.md) §1.1) depends on these template values, which the writer MUST
write:

| Template key | Value |
|--------------|-------|
| `artifact` | `id`, `content_digest`, `location` (below), and `kind` of the artifact |
| `evaluator.config.task` | the `task_id` (§1) |
| `outcome.expected_score` | `4` |
| `outcome.results_compared` | the number of compared results: the entries of `refs/reference-values.json` other than `_generated` (§6) |
| `reader_warnings` | the count of Reader §4 warnings |

Its `artifact.location` MUST NOT
be a host path (the bundle is shipped and the record is shared):

| `upstream` option | `artifact.location` |
|-------------------|---------------------|
| `git` | `git+<url>@<ref>`, followed by `#subdirectory=<subdir>` when `subdir` is given |
| `archive` with `url` | the `url` |
| none, or `archive` with `path` | the artifact's manifest `id` |

The full mapping from a Cupola run directory to a record (inputs, per-claim verdicts, status
versus score, provenance checks, failures, rescores) is the evaluation contract `aebench-loop/v1`
in [`evaluation.md`](evaluation.md).

## 9. Left to the task author

The writer writes `WRITER-NOTES.md` listing, in this order:

1. Reader warnings (Reader §4), verbatim.
2. Results not compared automatically, with the reason (non-JSON/CSV evidence, no `output_path`,
   unresolved evidence), and their claims' validator `instructions` or `success_criteria` so the
   author can write a check by hand.
3. Every dropped key, per result, with its reason (`name rule`, `volatile`, `string`, or `null`;
   §6.2). The list is complete, not a sample.
4. Datasets without `sha256`, non-public datasets, experiments not re-executed (§7.4).
5. Claims with no compared result.
6. Matches of a `goal` field against Cupola's forbidden goal patterns (§4.1), each with the field
   and the pattern name; "None." when there is none.

The task author refines tolerances, adds hand-written checks, registers the task (an entry in
Cupola's `tasks.json`, or the bundle placed at `aebench/<task_id>`), and removes this file when
done.

## 10. Bundle layout

```text
<task_id>/
├── task.toml
├── artifact/                       # task view (§3), or only AEBENCH_TASK.md with an upstream
│   └── AEBENCH_TASK.md             # §5
├── refs/
│   ├── reference-values.json       # §6
│   └── datasets.json               # {"_generated", "datasets": [{id, path, sha256}]}, one entry per placement (§7.3)
├── oracles/
│   ├── __init__.py
│   ├── common.py                   # extraction, comparison, and check helpers (§6.2, §6.3, §7)
│   ├── env_setup.py
│   ├── artifact_build.py
│   ├── benchmark_prep.py
│   └── experiment_runs.py
├── withheld.txt                    # §3, always written
├── evaluation-record.template.yml  # §8
└── WRITER-NOTES.md                 # §9
```

Every generated file carries the marker "Generated by aebench-writer/v2 from `<artifact id>`
(`<content digest>`)": as a comment in TOML, Python, YAML, and `withheld.txt`; as an HTML comment
on the first line of Markdown; and as a top-level `"_generated"` key in JSON, so
`refs/datasets.json` is `{"_generated": …, "datasets": [{id, path, sha256}]}`.

## 11. Conformance

Using the Artifact Reader base fixture (Reader §9) with `out/r1.json` = `{"n": 10, "mad": 0.5,
"ok": true, "path": "/tmp/x"}` and `R1.output_path: out/r1.json`. "Runs the oracle" means
`cupola task oracle <task> --workspace-dir <workspace>` at the pinned Cupola commit, and a check's
outcome is its entry in `oracle_result.json` `phases[].checks[]`.

| ID | Input | Expected |
|----|-------|----------|
| W1 | Base fixture | Task written. `refs/reference-values.json` has `R1` with `/n` exact 10, `/mad` float 0.5, `/ok` exact true; `/path` dropped and listed in `WRITER-NOTES.md` as `name rule`. `withheld.txt` lists `out/r1.json`; `artifact/out/r1.json` absent. |
| W2 | W1's task, workspace where `run.py` writes `{"n": 10, "mad": 0.5000000001, "ok": true}` | `experiment_runs` passes. |
| W3 | As W2 with `"n": 11` | `result:R1` has `status: failed` and a message containing `/n: observed 11, reference 10`. |
| W4 | As W2, but `run.py` only copies a pre-made `out/r1.json` that the scratch copy lacks | `experiment:e1:run` or `result:R1` fails. |
| W5 | Reader RD15 (spec-artifact) without `output_path` | Task written; `R1` listed as not compared; `experiment_runs` has no `result:` checks. |
| W6 | Reader RD4 (`paper+evidence`) | No task; `WRITER-REPORT.md` gives the reason. |
| W7 | Base fixture plus an `external` dataset with `sha256` used by `e1` at `data/x.csv` | `benchmark_prep` has `dataset:<id>:data/x.csv` checking `data/x.csv` against the hash. |
| W8 | Any | The artifact's bytes are unchanged; every generated file has the marker. |
| W9 | Base fixture with `out/r1.json` = `{"n": 10, "steps": [{"elapsed_s": 1.5, "rows": 7}], "fig": {"sha256": "<64 hex>", "bytes": 120}, "label": "x"}` and `R1.volatile: ["/fig/*"]` | `R1` compares `/n` and `/steps/0/rows` only. `WRITER-NOTES.md` lists `/steps/0/elapsed_s` (name rule), `/fig/sha256`, `/fig/bytes` (volatile), and `/label` (string). |
| W10 | Any written task | `cupola task validate <task>` reports the task valid, and `task.toml` loads with Cupola's `TaskManifest` model. |
| W11 | W7 with the dataset also used by a second experiment at `in/x.csv` | `benchmark_prep` has two checks, `dataset:<id>:data/x.csv` and `dataset:<id>:in/x.csv`; deleting either file fails only its check. |
| W12 | W1 with a `git` upstream (`subdir: art`) | `task.toml` has `artifact_mode = "overlay"`, `[run.prepare] remove = ["art/out/r1.json"]`, and no other `[upstream]` key than those of §4; `artifact/art/AEBENCH_TASK.md` exists; the template's `artifact.location` is `git+<url>@<ref>#subdirectory=art`. |
| W13 | W1 (no upstream) | No `[run.prepare]` table and no `[oracle.phase_targets]` table; the template's `artifact.location` is the manifest `id`. |
| W14 | Any written task | The three `goal` fields are non-empty; any match of Cupola's `tests/unit/test_goals.py` patterns appears in `WRITER-NOTES.md` §6. |

## 12. Changes from the `0e93841` version

`aebench-writer/v1` was checked against AEBench `0e93841`; `aebench-writer/v2` against Cupola
`1cd8f83e27e37aa564c5b287073b4c807d745dd1`. Generated files now carry `aebench-writer/v2` in
their marker.

| v1 (AEBench `0e93841`) | v2 (Cupola `1cd8f83e`) | Section |
|------------------------|------------------------|---------|
| case, `case_id`, case author | task, `task_id`, task author | all |
| `case.toml` | `task.toml` | §4 |
| `[case_brief] core_claim` | `[goal] claim` (same text) | §4.1 |
| `[case_brief] acceptable_evidence` | removed (pass condition); the outputs it named move to `goal.outputs` | §4.1 |
| `[case_brief] allowed_tolerance` | removed (tolerance); tolerances stay in `refs/reference-values.json` | §4.1 |
| — | `[goal] outputs`, `[goal] variation` (required) | §4.1 |
| `required_evidence`: one "Leave `<out>` as written by `<cmd>`" line per result, plus one line | one fixed line; the per-result text moves to `goal.outputs` | §4 |
| `run.runtime.image = "aebench-agent:latest"` | `"agent-env:latest"` | §4 |
| `[oracle.phase_targets]`, every phase `"local"` | not written; Cupola's default `"task"` | §4.2 |
| `[upstream] overlay_artifact = true` | removed (Cupola rejects the key); `artifact_mode = "overlay"` alone | §4 |
| withheld paths only in `withheld.txt` with an upstream | also `[run.prepare] remove` | §3 |
| `CaseOracleEnvSetupBase`, `CaseOracleArtifactBuildBase`, `CaseOracleBenchmarkPrepBase`, `CaseOracleExperimentRunsBase` | `TaskOracleEnvSetupBase`, `TaskOracleArtifactBuildBase`, `TaskOracleBenchmarkPrepBase`, `TaskOracleExperimentRunsBase` | §7 |
| — | `oracles/__init__.py` | §10 |
| checks read the workspace on the host | checks go through the phase's Cupola executor | §4.2 |
| `aebench-writer-checks.jsonl` side log | removed; checks are in `oracle_result.json` `phases[].checks[]` | §7 |
| `case_result.json` | `task_result.json` (Cupola's run record; the writer does not read it) | — |
| one `dataset:<id>` check covering every placement | one `dataset:<id>:<placement>` check per placement | §7.3 |
| bespoke "weaker guarantee" for experiments not re-executed | Cupola's `WrittenDuringRunCheck` on the agent's file | §7.5 |
| dropped keys: `name rule` and `volatile` only | also `string` and `null`; every dropped key listed | §6.2, §9 |
| template `artifact.location` unspecified | upstream locator, else the artifact `id`; never a host path | §8 |
| record `evaluator.type: aebench`, `config.case` | `evaluator.type: cupola`, `config.task` | §8 |
| `examples/benford-e2e/aebench-case/` | `examples/benford-e2e/aebench-task/` | — |
| — | goal wording checked against Cupola's forbidden patterns | §4.1, §9 |

Unchanged: the instructions file name `AEBENCH_TASK.md`, the task view, extraction and
tolerances, re-execution in a scratch copy, the four phase names, and `expected_score = 4`.
