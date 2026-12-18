# Release Notes

## v0.9.0dev — [unreleased]

Rubric v8: scores are not comparable with rubric v7.

- New minor Y7: what a `meta.yml` description says about a file's content (columns, fields, units, coordinate basis) matches a real output of the tool, or its source or documentation when there is none at hand. nf-core/modules#14558 scored 10.00/10 with a wrong BED column description (#6)

## v0.8.0 — [2026/12/14]

The rubric stays at v7, but Y3, Y4 and T8 verdicts can differ from v0.7.0.

- `review.py check` false negative: Y3 and Y4 now count tools whose name is quoted (`- "foo":`) or contains `/` or a space. Before, such a tool was not counted, so a missing `identifier` or `args_id` passed. Expect new Y3 and Y4 hits, so overall scores can drop (#4)
- `review.py check` false positive: T8 no longer fails the line that copies `System.getenv('NXF_MODULES_TESTDATA_BASE') ?: '<default>'` from `tests/config/nf-test.config`. Tests that unpack an archive with `extract()` in `setup` need it, because `params` is null there. It failed 5 times on nf-core/modules#13909 and 3 times on #13908, and both reviewers overturned it by hand. Any other URL on that line still fails

## v0.7.0 — [2026/11/06]

Rubric v7: scores are not comparable with rubric v5 or v6 (v6 was used on dev only).

- T2 accepts the result fields picked from a log line as a check back, and fails a snapshotted line or value that keeps timings, paths or values derived from CPUs or memory (threads, batches, task splits), since those differ on CI. It also fails a pattern part that matches nothing in the snapshot, and a separate `assert` that repeats a value the snapshot already holds
- New minor M16: when the tool has a temp/scratch option that defaults to the system temp, the script points it at the task work directory before `${args}`, so `ext.args` can override it. Node temp can be small on HPC
- New minor Y6: an input `pattern` covers every compression the tool reads, with both forms and the GZIP ontology when it accepts gzipped input
- New minor C3: the PR body describes the final diff — changes made in review listed, stale notes dropped, Docker and Conda boxes ticked once CI passed on them
- T7 fails a `tests/nextflow.config` that only wires `ext.args` to `params.module_args` when no test sets a non-empty `module_args`. The config, its `config` line and the empty `params { module_args = '' }` blocks do nothing and should be dropped

## v0.6.0 — [2026/11/06]

Rubric v5: scores are not comparable with rubric v4.

- New minor E3: the container directive keeps the nf-core layout, with the `?` and `:` branches indented. nf-core tools older than 4.2.0 wrote them at column 0, and 268 modules on nf-core/modules master still have that layout

## v0.5.0 — [2026/10/25]

Rubric v4: scores are not comparable with rubric v3.

- New blocker M15: the module exposes every file input and output its tool or subcommand offers, optional ones included. The reviewer now checks the tool's manual or `--help` and names each missing file input or output
- New major E2: GPU-capable modules follow the nf-core GPU modules guide (dual containers chosen by `task.accelerator`, exact lowest `cuda-version` pin, CUDA build glob, CUDA version on the versions topic, a `gpu`-tagged `main.gpu.nf.test` with real and stub tests, and `nextflow.gpu.config` setting `accelerator = 1` and `maxForks = 1`). For GPU components, G2 needs both `confirm-pass-nf-test` and `confirm-pass-gpu`
- `review.py check` runs the test rules on every test file, so `main.gpu.nf.test` is checked too, and T3 asks for a stub test in each file. T7 reads every `tests/nextflow*.config`, including `nextflow.gpu.config` and older per-test configs that hardcode `ext.args`
- `review.py check` false positives: T8 no longer counts `main.gpu.nf.test` and its snapshot as local fixture files, and Y1 accepts `ontologies: []` on `type: directory` entries, which have no EDAM format

## v0.4.0 — [2026/10/24]

Rubric v3: scores are not comparable with rubric v2.

- E1 is `na` for modules without an `environment.yml`: their tool has no Conda package, so a custom container is the only option. These modules used to fail E1 as a blocker
- `review.py check`: T8 no longer counts a URL in a comment, such as a TODO linking a test-datasets issue, as hardcoded test data. T11 reads test `script` paths written from the repo root, instead of asking for nonsense tags like `bcl2fastq/tests/modules/nf-core/bcl2fastq`
- Reviews of several PRs can run at once: each PR is fetched into its own ref and its head commit checked. Parallel reviews used to overwrite each other's fetch and could review the wrong PR
- When a PR's CI never ran, only the `confirm-pass-*` and lint jobs count as CI (a green Graphite check does not), and a non-member author is asked to request an invitation in the nf-core Slack #github-invitations channel
- Local gates: when nf-test cannot download its plugins, they are copied from the main clone; `nf-core modules lint` is time-boxed and marked `na` if it hangs
- Posted reviews no longer leave rule IDs such as `(M12)` in the body

## v0.3.0 — [2026/10/20]

Rubric v2: scores are not comparable with rubric v1.

- T4 now follows the nf-core template: a bare `assert process.success` (or `workflow.success`) comes before `assertAll(...)`, which holds the snapshot. Rubric v1 required the opposite. T4 is now a nit (0 points) instead of a major
- `review.py check` matches `assertAll (` written with a space; T4 used to fail every test written that way

## v0.2.0 — [2026/10/20]

- PR reviews read G1 (nf-core lint) and G2 (nf-test) from the PR's CI checks instead of running them locally. CI covers the conda, docker and singularity profiles; pending or missing checks, infrastructure failures and components skipped on every profile in `.github/skip_nf_test.json` fall back to a local run or `na`
- G3 (strict `nextflow lint`) still runs locally, since it takes seconds and CI's pre-commit hook may not be as strict
- Local-branch reviews run all three gates locally, as before

## v0.1.0 — [2026/10/20]

First release, for calibration: rubric v1 is not frozen yet.

- `vagkaratzas-review` skill: reviews and scores nf-core/modules PRs (modules and subworkflows), or a local branch, against rubric v1: 3 gates (nf-core lint, nf-test with callers, strict `nextflow lint`) and 36 rules worth 3 (blocker), 2 (major), 1 (minor) or 0 (nit) points
- Two scores out of 10: Diff (what the PR changed) and Overall (the whole component). A failing gate multiplies the score by 0.4
- Review drafted to `~/nf-core-reviews/<name>.md` with inline comments and suggestion blocks; posted with `gh` only on request, never as an approval
- `review.py check` runs the 20 script rules; `review.py score` computes scores, the review event and the footer from the rubric
- Gates run with the Nextflow version nf-core/modules CI pins (`NXF_VER`)
