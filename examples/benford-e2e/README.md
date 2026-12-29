# Benford end-to-end example: artifact → Cupola evaluation

> **Audience**: anyone running an automated reproduction of an SDK artifact with
> [Cupola](https://github.com/cupola-org/cupola), the successor of AEBench. **Source of truth for**: what this example
> contains and how to run it. The artifact format is defined in [`SPEC.md`](../../SPEC.md).
> This example also uses a few fields that a follow-up change adds to the specification:
> `artifact_kind` (manifest), `implementation` (experiments), and `output_path` and `volatile`
> (results). The same change adds the Artifact Reader and AEBench writer specifications that
> produced `aebench-task/`.

The research question is small and concrete: do the leading digits of the World Bank's
country-by-year population figures follow Benford's Law? The paper (`artifact/paper.pdf`)
answers it with 17,195 population values: the first-digit mean absolute deviation (MAD) is
0.0073, which is "acceptable conformity" by Nigrini's bands, while a deliberately non-Benford
control is rejected.

This example takes that study through the whole path:

1. **Artifact.** `artifact/` is an SDK artifact of kind `spec-artifact`. It ships **no code**:
   each of its 23 experiments has a specification in `artifact/specs/` that says exactly what the
   code must compute and which files it must write. Data is not shipped either; `artifact/DATA.md`
   gives the download URL and SHA-256 of the one input file. The original outputs are kept in
   `artifact/reference-outputs/` as evidence.
2. **Reader.** An Artifact Reader opens the directory read-only and classifies it
   (`spec-artifact`, evaluable, 0 warnings).
3. **Writer.** The AEBench writer ([`aebench-writer/v2`](../../docs/aebench-writer-spec/README.md))
   turns it into the Cupola task in `aebench-task/`. The task the agent sees
   (`aebench-task/artifact/`) is the artifact **minus** the 16 reference output files that the
   oracle compares against; `aebench-task/artifact/AEBENCH_TASK.md` is the task statement, and
   the `[goal]` block of `aebench-task/task.toml` states the claim and the expected outputs.
4. **Agent.** An agent implements the specifications, downloads the data, and runs the
   experiments.
5. **Oracle.** Cupola's four oracle phases grade the workspace. The last phase deletes every
   compared output, re-runs every experiment in a clean copy, and compares the regenerated
   numbers with the reference values, so numbers copied from the paper cannot pass.

For how the SDK is used during research, a diagram of how the components connect, and step-by-step commands, see [`GUIDE.md`](GUIDE.md).

## Layout

| Path | What it is |
|------|------------|
| `artifact/` | The SDK artifact (paper, claims, results, datasets, specs, reference outputs). |
| `artifact/NOTES.md` | How the artifact was prepared, every number in the paper traced to its source file. |
| `aebench-task/` | Generated Cupola task (`task.toml`, task view, oracles, reference values). |
| `aebench-task/WRITER-NOTES.md` | What the writer could not decide; for the task author to refine. |

## Running it

From a Cupola checkout (after `uv sync`):

```bash
# Is the task well-formed?
uv run cupola task validate path/to/examples/benford-e2e/aebench-task

# Grade a workspace in which an agent (or a person) has implemented the specs:
uv run cupola task oracle path/to/examples/benford-e2e/aebench-task \
  --workspace-dir path/to/workspace --output-dir path/to/oracle-out
```

The oracle runs the experiments' commands with whatever `python3` is first on `PATH`, so run it
in the environment where the implementation's packages are installed (in a full Cupola run,
that is the agent's container). Every individual check is in `oracle-out/oracle_result.json`
under `phases[].checks[]`, e.g.
`{"name": "result:R3", "status": "passed", "optional": false, "message": ...}`.

## What has been verified

- The reader and the writer were each implemented twice from their specifications alone, by
  implementers who saw no other implementation; both passed every conformance test the
  specifications define.
- A separate implementer that saw only the task view (`aebench-task/artifact/`) implemented all
  23 experiments. Its first-digit MAD (0.007314647983807111), second-digit MAD
  (0.004058150935433028) and chi-square statistic (100.16554215204238) equal the reference values
  exactly. `cupola task oracle` (Cupola commit `1cd8f83e`) on that workspace scores **4/4** (all
  92 checks pass); on the unimplemented task view it scores 1/4 (only the environment phase
  passes); with one reference value altered it scores 3/4 and names the mismatching value.
  `cupola task validate` accepts the task.
- Not yet run: a full Cupola run with an agent in Cupola's container (`agent-env:latest`).

## Known gaps

- **Five results are not graded automatically.** R2, R11, R15, R17 and R19 have only a written
  report as evidence, so their claims need hand-written checks (listed in `WRITER-NOTES.md`).
- **Paper URL.** `task.toml` points at
  `https://raw.githubusercontent.com/microsoft/universal-artifact-sdk/main/examples/benford-e2e/artifact/paper.pdf`,
  which serves the same bytes as `artifact/paper.pdf` (SHA-256 checked).
- **Request for Cupola** that would tighten the setup (the two earlier requests, removing
  withheld paths from an `upstream` fetch and per-check results in the oracle report, are met by
  Cupola's `run.prepare.remove` and `phases[].checks[]`): emitting an `evaluation-record.yml`
  (defined in the Artifact Reader specification) after a run, so the result is tied to the exact
  artifact bytes; the writer leaves `evaluation-record.template.yml` for this.
