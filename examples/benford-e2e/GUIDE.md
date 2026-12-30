# Benford end to end: components and walkthrough

> **Audience**: anyone running the Benford example through AEBench, or wiring a new artifact into
> the same pipeline. **Source of truth for**: how the pieces connect and the commands to run. The
> formats themselves are defined in [`SPEC.md`](../../SPEC.md), the
> [Artifact Reader spec](../../docs/artifact-reader-spec/README.md) and the
> [AEBench writer spec](../../docs/aebench-writer-spec/README.md).

## 1. How the components connect

```mermaid
flowchart LR
    subgraph SDK["universal-artifact-sdk"]
        B["SDK bindings<br/>(npm + Python)<br/>write and validate artifacts"]
        A[("Artifact directory<br/>examples/benford-e2e/artifact")]
        R["Artifact Reader<br/>(spec)<br/>read-only, lenient,<br/>classifies the artifact"]
        W["AEBench writer<br/>(spec)<br/>artifact → AEBench case"]
        C[("AEBench case<br/>examples/benford-e2e/aebench-case")]
    end
    subgraph AEB["AEBench"]
        V["aebench case validate<br/>is the case well-formed?"]
        RUN["aebench case run<br/>agent works in a container"]
        O["aebench case oracle<br/>4 phases → score 0–4"]
    end
    E[("evaluation-record.yml<br/>score tied to the<br/>artifact's content digest")]
    J["Other readers (optional):<br/>judge / reviewer, explorer"]

    B -- "creates / checks" --> A
    A -- "read by" --> R
    R -- "read model + kind" --> W
    W -- "generates" --> C
    C --> V
    C -- "task view<br/>(answers withheld)" --> RUN
    RUN -- "agent's workspace" --> O
    C -- "oracles + reference values" --> O
    O -- "score" --> E
    R -. "also used by" .-> J
```

| Component | What it does | In the Benford example |
|-----------|--------------|------------------------|
| **SDK bindings** | Write an artifact (manifest, claims, results, datasets) and check its structure. | `validate_structure` reports 0 errors, 0 warnings. |
| **Artifact** | A directory: the paper, its claims, the results that back each claim, how to get the data, and how to reproduce each result. | 23 experiments, each a **spec** (`specs/*.md`) instead of code; data via `DATA.md` (URL + SHA-256); original outputs in `reference-outputs/`. |
| **Artifact Reader** (spec) | Opens any artifact read-only, tolerates common mistakes with warnings, rejects only if nothing is evaluable, and classifies it. | Kind `spec-artifact`: "implement these specs, then run them". |
| **AEBench writer** (spec) | Turns the artifact into an AEBench case: the task the agent sees, the oracle checks, and the reference values. | Withholds 16 output files from the agent; compares 18 of 23 results automatically. |
| **AEBench case** | `case.toml` + `artifact/` (task view + `AEBENCH_TASK.md`) + `oracles/` + `refs/`. | Case id `uas_benford_population`. Already generated and committed. |
| **`aebench case run`** | Gives the task view to an agent inside AEBench's Docker image, then runs the oracle. | The agent must implement the specs, download the data, and run the experiments. |
| **`aebench case oracle`** | Grades a workspace in 4 phases (below). Usable on its own to audit a case. | 4/4 on a spec-only implementation; 1/4 on the untouched task view. |
| **Evaluation record** | Ties a score to the exact artifact bytes (content digest), so results never get attached to the wrong version. | `aebench-case/evaluation-record.template.yml`, artifact block pre-filled. |

**The four oracle phases**, with a Benford example of each:

| Phase | Checks | Example |
|-------|--------|---------|
| `env_setup` | The environment works. | `python3` is 3.10 or newer. |
| `artifact_build` | Each experiment's entry script exists and its specified tests pass. | `scripts/analyze_benford.py` exists; `python tests/test_digits.py` exits 0. |
| `benchmark_prep` | Each dataset is in place with the right hash. | `data/population.csv` has SHA-256 `7d2dd6a1…088a`. |
| `experiment_runs` | Deletes the withheld outputs, re-runs every experiment in a clean copy, and compares the regenerated numbers with the reference values. | `results/summary.json` → `/first_digit/mad` must equal 0.007314647983807111 (within 1e-9). |

Because the last phase re-runs everything, an agent that copies numbers out of the paper fails it.
Values that legitimately change on every run (timings, PDF hashes) are declared `volatile` in
`results.yml` and are not compared.

## 2. Processing the Benford example

### 2.1 Prerequisites

- Linux with Docker (for a full `aebench case run`), Python ≥ 3.10, and [`uv`](https://docs.astral.sh/uv/).
- Network access to `raw.githubusercontent.com` (the agent downloads the data).
- An agent login for AEBench (Codex or Claude subscription; see the AEBench README).

```bash
git clone https://github.com/microsoft/universal-artifact-sdk.git
git clone https://github.com/AEBench/AEBench.git
cd AEBench && uv sync && cd ..
```

### 2.2 Look at the artifact (2 minutes)

```bash
cd universal-artifact-sdk/examples/benford-e2e/artifact
grep artifact_kind manifest.yml          # artifact_kind: spec-artifact
ls specs/                                # one spec per script, e.g. analyze_benford.md
sed -n 1,30p DATA.md                     # download URL + SHA-256 of the one input file
```

### 2.3 Check the artifact with the SDK (optional)

```bash
cd universal-artifact-sdk
python -m pip install -e .
python -c "
from universal_artifact_sdk import open_submission, validate_structure
r = validate_structure(open_submission('examples/benford-e2e/artifact'))
print(len(r.errors), 'errors,', len(r.warnings), 'warnings')"
# expected: 0 errors, 0 warnings
```

### 2.4 (Only for a different artifact) generate a case

The Benford case is already in `examples/benford-e2e/aebench-case/`, so skip this step. For a new
artifact, implement the [AEBench writer spec](../../docs/aebench-writer-spec/README.md) (it
reads the artifact as the [Artifact Reader spec](../../docs/artifact-reader-spec/README.md)
describes) and run it with a case id and the paper's URL. The implementation used for Benford
was built from the spec text alone and is not shipped.

### 2.5 Register the case in AEBench

```bash
cp -r universal-artifact-sdk/examples/benford-e2e/aebench-case AEBench/cases/uas_benford_population
cd AEBench
python3 - <<'EOF'
import json
p = "cases.json"; d = json.load(open(p))
d["cases"]["uas_benford_population"] = {"path": "cases/uas_benford_population"}
json.dump(d, open(p, "w"), indent=2); open(p, "a").write("\n")
EOF
PYTHONPATH=src uv run aebench case validate uas_benford_population
# expected: Case bundle is valid
```

### 2.6 Run an agent on it

```bash
uv run aebench agent list                       # available harnesses
uv run aebench case run uas_benford_population \
  --agent claude_non_api --model <model>        # or --agent codex_non_api
```

The agent sees `AEBENCH_TASK.md`: the claims to reproduce, "implement each specification",
where to download the data, and the list of withheld paths. The agent's time budget is 4 hours.

### 2.7 Grade a workspace directly (audit, no agent)

To grade a workspace that someone implemented by hand, run the oracle in the environment where
that implementation's packages are installed (it runs the experiments' `python` commands):

```bash
cd AEBench
PATH=/path/to/workspace/.venv/bin:$PATH PYTHONPATH=src .venv/bin/aebench case oracle \
  uas_benford_population \
  --workspace-dir /path/to/workspace --output-dir /tmp/benford-oracle
```

Use `.venv/bin/aebench` rather than `uv run` here: `uv run` puts AEBench's own Python first on
`PATH`, and the experiments then fail to import numpy and scipy.

### 2.8 Read the result

| Where | What |
|-------|------|
| AEBench's output (`Score: 4/4`) | One point per passing phase. |
| `<output-dir>/aebench-writer-checks.jsonl` | Every individual check, e.g. `{"phase": "experiment_runs", "check": "result:R3", "ok": true, ...}`; a failure lists up to 10 `<key>: observed <x>, reference <y>` mismatches. |
| `cases/uas_benford_population/WRITER-NOTES.md` | What is **not** graded automatically: R2, R11, R15, R17 and R19 (only written reports as evidence). |
| `evaluation-record.template.yml` | Copy to the run's output as `evaluation-record.yml` and fill in `config` and `outcome`. |

Expected outcomes: a correct implementation scores **4/4** (90 of 90 checks); the untouched task
view scores **1/4** (only `env_setup` passes).
