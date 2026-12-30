> **Audience**: Builders of the step that turns a finished Cupola run of an AEBench Writer task
> into an evaluation record, and tools that read those records.
> **Source of truth for**: The `aebench-loop/v1` evaluation contract: which Cupola run and task
> files are read, how each maps to `evaluation-record.yml`, what a per-claim verdict means, how
> `status` relates to the score, the provenance checks, the `IM-*` error and warning codes, and
> how one record holds the original run and its rescores.

# AEBench Loop — Evaluation of a Cupola Run

**Spec ID:** `aebench-loop/v1` · **Status:** DRAFT · **Input:** a Cupola run directory of a task
written by [`aebench-writer/v2`](README.md), checked against Cupola commit
`1cd8f83e27e37aa564c5b287073b4c807d745dd1`
([`docs/architecture/records.md`](https://github.com/cupola-org/cupola/blob/1cd8f83e27e37aa564c5b287073b4c807d745dd1/docs/architecture/records.md))
· **Output:** `evaluation-record.yml` ([Reader §7.3](../artifact-reader-spec/README.md#73-evaluation-record-and-stage)).

The writer (README) takes an artifact *to* Cupola. This document is the way *back*: it fills
the evaluation record whose template the writer ships (README §8). The two together are the
AEBench loop. A tool that does this is an **importer**.

The design is adopted from Bo's (`bastoica`) importer in
[`generative-artifact-explorer`](https://github.com/bastoica/generative-artifact-explorer)
(`tools/cupola-adapter/src/record/`, commit `4f6b1dc`). His code cites an unpublished
`aebench-loop/v1` (sections §3.1–§3.5, rules V1–V5, amendments F1–F17); this document publishes
that contract, updated to the Cupola file names of the pinned commit. §9 maps his labels here.

The key words MUST, MUST NOT, SHOULD, and MAY are used as in RFC 2119.

## 1. Inputs and options

| Option | Required | Meaning |
|--------|----------|---------|
| `<run_dir>` | yes | The Cupola run directory (`<task-runs-dir>/<task>/<start time>/`). |
| `--task-dir D` | no | The task directory. Default: `task_result.json` `case_dir`. |
| `--artifact D` | no | The SDK artifact. Used to recheck the content digest (§4) and to link results to claims (§3.4). |
| `--out D` | no | Where to write the record. Default: `<run_dir>`. |
| `--force` | no | Replace an existing record whose bytes differ (§5.3). |

**From the run directory** (Cupola records.md, files 2, 5–8, 24):

| File | Required | Used for |
|------|----------|----------|
| `oracle_result.json` | yes, unless `task_result.json` has `oracle_result` | The original evaluation: `status`, `score`, `phases[]` with `checks[]`. |
| `result.jsonl` | yes, unless `task_result.json` has `runtime_result` | The last line: agent, model, times, exit code. |
| `task_result.json` | no | Task id, `status`, `case_dir`, `finished_at`, `runtime_result`, and `oracle_result`. |
| `run_metadata.json` | no | `framework.commit`, `framework.modified`, and fallbacks for agent and model. |
| `audit_report.json` | no | `integrity` (§2.3). |
| `oracle_rescore_<time>.json` | no, any number | One more evaluation each (§6). |

**From the task directory** (README §10):

| File | Required | Used for |
|------|----------|----------|
| `evaluation-record.template.yml` | yes, unless `--artifact` is given | The `artifact` block and the keys of §1.1. |
| `refs/reference-values.json` | no | The compared result ids: its top-level keys other than `_generated` (README §10). |
| `task.toml` | no | `[oracle] expected_score` when the template lacks it. |

**The original run's oracle source.** Cupola writes `oracle_result.json` only when the oracle
ran, so its `status` is `success` or `error`, never `pending`. When the oracle never ran, the
only verdict is `task_result.json` `oracle_result`, with `status: pending` and score 0. The
original evaluation's **oracle source** is `oracle_result.json` when present, else
`task_result.json` `oracle_result`. Both have the same fields. Everything below that reads "the
oracle file" of the original run reads this source.

Everything else Cupola writes (monitor files, `runner_output.log`, workspace archives) is out of
scope for `aebench-loop/v1`.

### 1.1 Template keys the importer depends on

README §8 requires these template values. When one is missing or `null`, the importer uses the
fallback and warns.

| Template key | Required value | If missing |
|--------------|----------------|------------|
| `artifact` | the artifact block of README §8 | no template: `IM-NO-TEMPLATE` (error) unless `--artifact` is given (§4) |
| `evaluator.config.task` | the `task_id` | P4 cannot run; warning `IM-TEMPLATE-INCOMPLETE` |
| `outcome.expected_score` | `4` | `task.toml` `[oracle] expected_score`, else `4`; warning `IM-TEMPLATE-INCOMPLETE` |
| `outcome.results_compared` | the number of compared results (the entries of `refs/reference-values.json` other than `_generated`) | that count, else `null`; warning `IM-TEMPLATE-INCOMPLETE` |
| `reader_warnings` | the count of Reader §4 warnings | `null`; warning `IM-TEMPLATE-INCOMPLETE` |

The warning's message names each missing key.

## 2. Run → record mapping

The importer writes one `evaluation-record.yml`. Its top-level fields have the shape of Reader
§7.3 and describe the **latest** evaluation (§6). It adds three top-level keys: `evaluations`,
`integrity`, and `warnings`. A reader that only knows Reader §7.3 ignores them.

### 2.1 Top-level fields

| Record field | Source |
|--------------|--------|
| first line | the comment `# Generated by aebench-loop/v1 from <artifact id> (<content digest>)` |
| `record_version` | `evaluation-record/v1` |
| `artifact` | the template's `artifact` block, verbatim. Without a template: from `--artifact`, with `location` set as in README §8's "none" row (the manifest `id`). |
| `evaluator.type`, `.name` | `cupola`, `Cupola` |
| `evaluator.version` | the latest evaluation's Cupola commit: `run_metadata.json` `framework.commit`, or a rescore's `rescore.framework.commit`; `null` when absent |
| `evaluator.config.task` | `task_result.json` `id`, else the `result.jsonl` line's `id`, else `run_metadata.json` `case` |
| `evaluator.config.agent` | the `result.jsonl` line's `agent_kind`, else `run_metadata.json` `agent` |
| `evaluator.config.model` | the `result.jsonl` line's `agent.model`, else `run_metadata.json` `model` |
| `started_at`, `finished_at`, `status`, `outcome` | the latest evaluation's (§2.2) |
| `outputs` | the Cupola files read, as paths relative to the record: `oracle_result.json` (when present), each `oracle_rescore_<time>.json`, then `task_result.json`, `result.jsonl`, `run_metadata.json`, `audit_report.json` when present |
| `reader_warnings` | the template's value; `null` without a template |
| `integrity` | §2.3 |
| `evaluations` | every evaluation, oldest first (§2.2, §6) |
| `warnings` | every `IM-*` warning (§5.2) as `{code, message}`, sorted by code then message, each once |

**Times.** Every time is written as a quoted string `YYYY-MM-DDTHH:MM:SS[.f…]Z`. The importer
converts the source's offset to UTC (`+00:00` becomes `Z`; a time without an offset is taken as
UTC) and keeps the source's fractional seconds exactly as given: the same digits, none added or
dropped. A time that does not parse is written as given. Ordering (§6) compares the parsed
instants, never the strings.

`result.jsonl` holds one line per run written to the directory; the importer uses the last
complete line.

### 2.2 One evaluation

Each entry of `evaluations[]` comes from one oracle file: the original run's oracle source (§1),
or one `oracle_rescore_<time>.json`.

| Entry field | Original run | Rescore |
|-------------|--------------|---------|
| `source` | `oracle_result.json`, or `task_result.json#oracle_result` when that is the oracle source | `oracle_rescore_<time>.json` |
| `started_at` | the `result.jsonl` line's `started_at` (the agent's start) | `rescore.started_at` |
| `finished_at` | `task_result.json` `finished_at`, else the `result.jsonl` line's `finished_at` | `rescore.finished_at` |
| `evaluator_version` | `run_metadata.json` `framework.commit` | `rescore.framework.commit` |
| `framework_modified` | `run_metadata.json` `framework.modified` | `rescore.framework.modified` |
| `task_files_sha256` | `null` | `rescore.task_files_sha256` |
| `status` | §3.1 | §3.1 |
| `outcome` | below | below |
| `results` | §3.2 | §3.2 |
| `claims` | §3.3 | §3.3 |

`outcome` of an evaluation:

| `outcome` field | Source |
|-----------------|--------|
| `score` | the oracle file's `score` |
| `expected_score` | the template's `outcome.expected_score`, else as §1.1 |
| `phases` | `{<phases[].phase>: <phases[].status>}`, in the order the phases ran |
| `results_compared` | the template's `outcome.results_compared`, else as §1.1 (the number of entries of `refs/reference-values.json` other than `_generated`) |
| `results_passed` | the number of `result:<id>` checks in the `experiment_runs` entry of `phases[].checks[]` with `status: passed`; `null` when that phase has no checks (it was `pending`, it raised, or the file predates checks) |
| `agent_exit_code` | the `result.jsonl` line's `agent.exit_code` (an integer, else `null`); the same for every evaluation, since a rescore does not rerun the agent |

This replaces the counting rule of the earlier README §8 text: `results_compared` is the number
the task compares, not the number of checks that happened to run. When `experiment_runs` has
checks and `results_compared` differs from the number of distinct `result:<id>` checks in it, the
importer warns `IM-RESULTS-COUNT`; the mismatch is never an error.

### 2.3 `integrity`

From `audit_report.json`; `null` when the file is absent. It belongs to the agent's run, so it is
top-level, not per evaluation.

| Field | Source |
|-------|--------|
| `status` | `status`: `clean`, `review`, or `blocked` |
| `suspicious` | `suspicious` |
| `confidence` | `confidence` |
| `flagged_count` | the length of `flagged_commands` |

`review` or `blocked` adds the warning `IM-AUDIT-FLAGGED`. The audit never changes the score
(Cupola: `score_effect: none`), and the importer MUST NOT change it either.

## 3. Status and verdicts

### 3.1 `status` is not the score

`status` says whether the **evaluation process** finished. The score says how well the agent did.
They are separate fields and MUST NOT be derived from each other.

| Source | `status` |
|--------|----------|
| `task_result.json` `status` or the `result.jsonl` line's `status` is `interrupted` (original run only) | `aborted` |
| the oracle source's `status` is `pending` (the oracle never ran; only `task_result.json` `oracle_result` carries it) | `failed` |
| `status` is `error` and `phases` is empty (the oracle itself broke) | `failed` |
| any other | `completed` |

So a run with score 0, an agent that hit its time limit (exit code 124), or a failed phase is
still `completed`. Rows are tried in order. `aborted` is in the record's status enum (Reader
§7.3); Cupola's models define `interrupted` (`TaskStatus`, `RunStatus`), but at the pinned commit
an interrupted run writes neither `result.jsonl` nor `task_result.json`, so in practice it ends
in `IM-NO-RUN-RESULT` (§5.1) and the row covers later Cupola versions that record it. A phase whose `error` is set raised an exception rather than
failing a check; the importer warns `IM-ORACLE-EXCEPTION` and keeps the phase's status.

### 3.2 Per-result outcome and `basis`

For each top-level key of `refs/reference-values.json` other than `_generated` (else each
`result:<id>` check found), `results.<id>`
is `{status, basis}`:

| `status` | When |
|----------|------|
| `passed` / `failed` | the `result:<id>` check in `experiment_runs` has that status |
| `not-run` | there is no such check: the phase was `pending`, raised, or has no checks |

`basis` says what the compared file came from:

| `basis` | When |
|---------|------|
| `oracle-rerun` | the oracle re-executed the producing experiment in its scratch copy (README §7.4) |
| `agent-workspace` | the producing experiment's `experiment:<slug>:run` check passed with a message starting `not re-executed` (README §7.4); the file is the agent's, guarded only by `WrittenDuringRunCheck` (README §7.5) |
| `null` | `status` is `not-run` |

The producing experiment is the result's `produced_by` (read from `--artifact`). Without it, or
when `produced_by` is `null`, the result's basis is `agent-workspace` only when **every**
`experiment:*:run` check says `not re-executed`, else `oracle-rerun`.

### 3.3 Per-claim verdict

`claims.<id>` is `{verdict, basis, results}`, where `results` lists the result ids linked to the
claim (§3.4). Each claim gets exactly one verdict, decided in this order:

| # | `verdict` | When |
|---|-----------|------|
| 1 | `unverifiable` | no linked result is compared by the task (README §9 item 5) |
| 2 | `unassessable` | linked results are compared, but every one is `not-run`: the oracle never reached `experiment_runs` |
| 3 | `fail` | at least one linked result `failed` |
| 4 | `unverifiable` | every linked result that ran `passed`, and at least one has basis `agent-workspace` |
| 5 | `pass` | every linked result that ran `passed` with basis `oracle-rerun` |

The claim's `basis` is `null` for rows 1–2, `agent-workspace` when any linked result has it, else
`oracle-rerun`.

A verdict is the importer's proposal from the oracle's checks. It is not a judgment of the
claim's truth; the SDK evaluator owns that (SPEC §7).

### 3.4 Links from results to claims

The links are each result's `validates` list (SPEC §2.3), read from `--artifact`. A
writer v2 task does not record them (`refs/reference-values.json` has no `validates`). Without
`--artifact`, every `claims` map is `null` and the importer warns `IM-NO-CLAIM-LINKS`. Every claim
of the artifact appears in `claims`, including claims with no compared result (row 1).

## 4. Provenance checks

The record must name the exact artifact bytes and the exact task the run evaluated.

| # | Check | On failure |
|---|-------|------------|
| P1 | The template's first lines carry the writer's marker (README §10), naming `aebench-writer/v2`. | `IM-NO-TEMPLATE` |
| P2 | The marker's digest equals the template's `artifact.content_digest`. | `IM-DIGEST-MISMATCH` |
| P3 | With `--artifact`: its content digest (Reader §7.1) equals the template's `artifact.content_digest`. | `IM-DIGEST-MISMATCH` |
| P4 | The run's task id (§2.1) equals the template's `evaluator.config.task`, and each rescore's `rescore.task` equals it too. | `IM-TASK-MISMATCH` |
| P5 | `framework.modified` (run or rescore) is not `true`. | warning `IM-FRAMEWORK-MODIFIED`; the entry keeps `framework_modified: true` |
| P6 | Each rescore has `rescore.task_files_sha256`. | warning `IM-NO-TASK-FILES-HASH` |
| P7 | All rescores have the same `task_files_sha256`. | warning `IM-ORACLE-CHANGED`: the oracle or reference values changed between rescores, so their scores are not comparable |

P1 is always an error. A template that exists but whose marker is missing or names another
version (such as `aebench-writer/v1`, which does not run on current Cupola, README §12) fails
with `IM-NO-TEMPLATE` even when `--artifact` is given: the artifact never stands in for a wrong
template. Only when the task directory has **no** template file does `--artifact` stand in; P1,
P2, and P4 are then skipped.

## 5. Failures and writing

### 5.1 Errors

An error means the inputs cannot give a correct record. The importer MUST write nothing and MUST
exit with code 2.

| Code | Meaning |
|------|---------|
| `IM-NO-ORACLE-RESULT` | There is no oracle source (§1): `oracle_result.json` is missing, unreadable, or not a JSON object, and `task_result.json` has no `oracle_result` object. |
| `IM-NO-RUN-RESULT` | Neither `result.jsonl` nor `task_result.json` `runtime_result` holds a run result. |
| `IM-NO-TEMPLATE` | The template exists but is unreadable, has no `artifact` block, or fails P1; or there is no template and no `--artifact`. |
| `IM-DIGEST-MISMATCH` | P2 or P3 failed. |
| `IM-TASK-MISMATCH` | P4 failed. |
| `IM-RECORD-INVALID` | The built record breaks §5.4. |
| `IM-UNSAFE-OUT` | The output directory is inside `--artifact` or the task directory. |
| `IM-EXISTS-DIFFERS` | A record with different bytes exists and `--force` was not given. |

A usage error (unknown option, missing `<run_dir>`, an option naming something that is not a
directory) also exits 2. Any other failure exits 3. Success, including "already up to date",
exits 0.

### 5.2 Warnings

Everything else is a warning: the importer writes the record, lists the warning in `warnings`,
prints it, and exits 0.

| Code | Meaning |
|------|---------|
| `IM-NO-RUN-METADATA` | No readable `run_metadata.json`; `evaluator.version` of the original run is `null`. |
| `IM-RUN-RESULT-TRUNCATED` | The last line of `result.jsonl` is not a complete JSON object; the line before it is used. |
| `IM-FRAMEWORK-MODIFIED` | P5. |
| `IM-NO-TASK-FILES-HASH` | P6. |
| `IM-ORACLE-CHANGED` | P7. |
| `IM-ORACLE-EXCEPTION` | A phase raised an exception (`phases[].error` set) (§3.1). |
| `IM-NO-CHECKS` | `experiment_runs` has no checks, so `results_passed` is `null` and every result is `not-run`. |
| `IM-RESULTS-COUNT` | `results_compared` differs from the number of distinct `result:<id>` checks in an `experiment_runs` phase that has checks (§2.2). |
| `IM-TEMPLATE-INCOMPLETE` | A template key of §1.1 is missing; its fallback was used. |
| `IM-NO-CLAIM-LINKS` | No `--artifact`, so `claims` is `null` (§3.4). |
| `IM-DIGEST-UNCHECKED` | No `--artifact`, so P3 was not done; the digest is the template's. |
| `IM-AUDIT-FLAGGED` | The audit says `review` or `blocked` (§2.3). |

A warning that concerns one rescore names its file in the message.

### 5.3 Writing

1. The importer MUST NOT write inside the artifact (Reader §7.2) or the task directory
   (`IM-UNSAFE-OUT`). The default output, the run directory, is neither.
2. Rendering is deterministic: no import time, keys in the order of §2, every scalar written as
   JSON (which is YAML 1.2). The same inputs give the same bytes.
3. If the file exists with the same bytes, nothing is written (exit 0, "up to date").
4. If it exists with other bytes, the importer stops with `IM-EXISTS-DIFFERS` unless `--force` is
   given. All checks are done before any byte is written.
5. The file is written to a temporary name beside it and renamed, so a reader never sees half a
   record.

### 5.4 Record validity

Before writing, the importer checks the record it built (Bo's V1–V3). A failure is
`IM-RECORD-INVALID`.

1. `status` is `completed`, `failed`, or `aborted`; `artifact.content_digest` is
   `sha256:<64 lowercase hex>`.
2. In each evaluation: `score` and `expected_score` are integers (not booleans),
   `0 ≤ score ≤ expected_score`, and `score` equals the number of phases with status `success`;
   `results_passed` and `results_compared` are integers or `null`; and `results_passed` is at
   most the number of distinct `result:<id>` checks in the `experiment_runs` entry of
   `phases[].checks[]`. `results_passed` is not checked against `results_compared`: a difference
   is the warning `IM-RESULTS-COUNT`.
3. Every path in `outputs` exists, relative to the record's directory.

## 6. Several evaluations

`cupola task oracle --run` rescores a run without rerunning the agent and writes a new
`oracle_rescore_<time>.json`; `oracle_result.json` is never overwritten. One record holds them
all:

1. `evaluations[]` has the original run first, then each rescore. Rescores are ordered by
   `rescore.started_at` as parsed instants, ties by file name (`<time>`, then `_2`, `_3`, …).
2. The **latest** evaluation is the one with the greatest `started_at`, compared as parsed
   instants (§2.1, Times); ties, and times that do not parse, go to the later entry.
   The top-level `evaluator.version`, `started_at`, `finished_at`, `status`, and `outcome` are
   copied from it, so a reader that only knows Reader §7.3 sees the latest verdict.
3. Each evaluation keeps its own `task_files_sha256` and `evaluator_version`. Scores of rescores
   with different `task_files_sha256` were produced by different oracles (P7).
4. A new rescore changes the record. Rerunning the importer then needs `--force` (§5.3).

## 7. Conformance

The fixture is writer W1's task (README §11) and a Cupola run of it at the pinned commit in which
the agent's `run.py` writes the expected `out/r1.json`. `R1` validates `C1`; the artifact also has
a claim `C2` with no result. Unless a row says otherwise, the importer runs with `--artifact`.

| ID | Input | Expected |
|----|-------|----------|
| L1 | The fixture | Exit 0. `evaluation-record.yml` in the run directory, first line `# Generated by aebench-loop/v1 from …`. `status: completed`, `outcome.score: 4`, `results_passed: 1`, `results_compared: 1`. `C1` is `pass` / `oracle-rerun`; `C2` is `unverifiable` / `null`. The artifact's bytes are unchanged. |
| L2 | L1 again | Exit 0, "up to date"; the file's bytes and modification time are unchanged. |
| L3 | The fixture with `"n": 11` (writer W3) | `status: completed`, `score: 3`, `results_passed: 0`, `R1` `failed`, `C1` `fail`. |
| L4 | The oracle run with `--oracle-fail-fast` stopping at `artifact_build` | `status: completed`, `score: 1`; `experiment_runs` is `pending`; `results_passed: null`; `C1` `unassessable`; warning `IM-NO-CHECKS`. |
| L5 | The agent's step fails before the oracle runs: no `oracle_result.json`; `task_result.json` has `oracle_result` `{status: pending, score: 0, phases: []}` | Exit 0. The original evaluation's `source` is `task_result.json#oracle_result`; `status: failed`; the score stays 0. |
| L6 | The agent timed out (exit code 124) and left nothing | `status: completed`, `agent_exit_code: 124`. |
| L7 | `e1` with an `expected_runtime` above the budget, so `experiment:e1:run` says `not re-executed` | `R1` basis `agent-workspace`; `C1` `unverifiable` / `agent-workspace`. |
| L8 | A template whose marker names `aebench-writer/v1`, with `--artifact` | Exit 2, `IM-NO-TEMPLATE`; nothing written. |
| L9 | `--artifact` whose content differs from the task's | Exit 2, `IM-DIGEST-MISMATCH`; nothing written. |
| L10 | The template's `evaluator.config.task` changed to another id | Exit 2, `IM-TASK-MISMATCH`. |
| L11 | `--out` inside `--artifact` | Exit 2, `IM-UNSAFE-OUT`; nothing written. |
| L12 | L1, then the record edited by hand, then L1 again | Exit 2, `IM-EXISTS-DIFFERS`. With `--force`: exit 0 and the record is rewritten. |
| L13 | The fixture plus two rescores (`cupola task oracle --run`), the second after changing a tolerance | `evaluations[]` has 3 entries, original first; top-level fields equal the second rescore's; warning `IM-ORACLE-CHANGED`. |
| L14 | `run_metadata.json` with `framework.modified: true` | Exit 0; warning `IM-FRAMEWORK-MODIFIED`; the original entry has `framework_modified: true`. |
| L15 | Without `--artifact` | Exit 0; every `claims` is `null`; warnings `IM-NO-CLAIM-LINKS` and `IM-DIGEST-UNCHECKED`. |
| L16 | `audit_report.json` with `status: review` | `integrity.status: review`; warning `IM-AUDIT-FLAGGED`; the score is unchanged. |
| L17 | `result.jsonl` whose last line is cut off | Exit 0; the previous line is used; warning `IM-RUN-RESULT-TRUNCATED`. |
| L18 | A template without `outcome.results_compared` | Exit 0; `results_compared` is the number of keys of `refs/reference-values.json` other than `_generated`; warning `IM-TEMPLATE-INCOMPLETE`. |
| L19 | `oracle_rescore_20261215T000047Z.json` with `rescore.started_at: "2026-12-15T00:00:47.123456+00:00"` | That evaluation's `started_at` is `"2026-12-15T00:00:47.123456Z"`. |
| L20 | As L5, but `task_result.json` is missing too | Exit 2, `IM-NO-ORACLE-RESULT`; nothing written. |

## 8. Not covered

- **Traces.** Bo's importer also lists the agent session (`runner_output.log`) and the command
  log (`commands.jsonl`) as SDK traces. `aebench-loop/v1` leaves the monitor directory out.
- **Observed values.** Bo's details file keeps the observed values per result. Cupola keeps only
  the check message (at most 10 mismatches, README §7.4); the record does not parse it.
- **A judgment.** The record proposes verdicts from checks. Accepting or overturning them is the
  judge's and the human's job.

## 9. Origin and mapping of Bo's labels

Bo's code was written against AEBench `9892bd4` and `aebench-writer/v1`. Where it differs from
this document, Cupola changed the files:

| Bo's importer (AEBench `9892bd4`) | `aebench-loop/v1` (Cupola `1cd8f83e`) |
|-----------------------------------|----------------------------------------|
| `case_result.json` | `task_result.json` |
| `oracle-evaluations/<n>/evaluation.json`, or an overwritten `oracle_result.json` | `oracle_rescore_<time>.json`; `oracle_result.json` is never overwritten |
| checks from the side log `aebench-writer-checks.jsonl`, grouped by `oracle_run` | checks from `phases[].checks[]` of each oracle file (README §7) |
| `basis` and `observed` written into the side log (F16) | `basis` derived from the `experiment:<slug>:run` message (§3.2); no observed values (§8) |
| result → claim links from `validates` in `refs/reference-values.json` (F11), else the case brief | from `--artifact` only (§3.4) |
| `evaluator.type: aebench`, `config.case`, `IM-CASE-MISMATCH` | `cupola`, `config.task`, `IM-TASK-MISMATCH` |
| one record per evaluation, each in its own directory, plus `evaluation-details.json` | one record with `evaluations[]` (§6) |
| `IM-CHECKS-MALFORMED`, `IM-CHECKS-DUPLICATED`, `IM-CHECKS-UNMATCHED`, `IM-NO-CHECKS-LOG`, `IM-ORACLE-RESCORED` | gone with the side log and overwritten results; `IM-NO-CHECKS` covers a phase without checks |
| a claim with no compared result is `unassessable` | `unverifiable` (§3.3 row 1); `unassessable` now means the oracle did not reach the phase |

His amendment labels map as follows:

| Label | Subject | Now |
|-------|---------|-----|
| F1–F3 | task manifest for AEBench `9892bd4` (no image tag, no phase targets, no `overlay_artifact`) | README §4, §4.2, §12 |
| F4, F6 | per-result pass conditions in the case brief and `required_evidence` | README §4, §4.1 (`goal.outputs`) |
| F5, F9 | forbidden wording in agent-visible text | README §4.1 |
| F7, F8, F10 | the task file and what it may name | README §5 |
| F11 | `validates` in reference entries | not adopted; §3.4 (open) |
| F12 | the evaluation-record template | README §8 |
| F13 | checks read on the host | README §4.2 (checks run through Cupola's executors) |
| F14 | the scratch copy | README §7.4 |
| F15 | experiments not re-executed | README §7.4, §7.5; §3.2 |
| F16 | per-check `oracle_run`, `basis`, `observed` | §3.2, §6, §8 |
| F17 | not found in the code | — |
| loop §3.1–§3.5, V1–V5 | the import path, its checks and failures | §1–§6; V1–V3 → §5.4, V4 → P2–P3, V5 → P4 |
