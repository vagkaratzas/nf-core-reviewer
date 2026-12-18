# vagkaratzas-review rubric v8

Bump the version in this title whenever a rule, severity or weight changes: scores are only comparable within one rubric version.

## Scoring

| Severity | Points | Review effect |
|----------|--------|---------------|
| gate | — | A failing gate multiplies the score by 0.4 |
| blocker | 3 | Fails → REQUEST_CHANGES |
| major | 2 | Fails → REQUEST_CHANGES |
| minor | 1 | Comment only |
| nit | 0 | Comment only, no score impact |

`score = 10 × points of passed rules ÷ points of applicable rules`, two decimals, ×0.4 when any gate fails. A column with no applicable rules scores 10.00.

Every rule gets two verdicts (`pass`, `fail` or `na`):

- **Diff**: judge only what the PR adds or changes. The rule is `na` when the PR touches nothing it governs (a test-only PR gets `na` for E1).
- **Overall**: judge the whole component as it stands after the PR.

Gates get the same verdict in both columns. A gate that could not be run is `na`, never `pass`.

**Check** says who decides: `script` = `scripts/review.py check` (its verdict stands; overturn a hit only as a false positive, with the reason written in the review), `judgment` = read the code, `command` = run it.

Test rules (T1–T11) apply to every test file: `main.nf.test` and variants such as `main.gpu.nf.test`.

## Gates

| ID | Severity | Check | Rule |
|----|----------|-------|------|
| G1 | gate | command | `nf-core modules lint <tool/sub>` (or `nf-core subworkflows lint <name>`) reports no failures. Warnings are fine. |
| G2 | gate | command | `nf-test test <component>/main.nf --related-tests --follow-dependencies --profile=+singularity` passes with the committed snapshots: the component's own tests and every caller's. |
| G3 | gate | command | `nextflow lint` (strict syntax) reports no errors on the component's `main.nf` and `*.config` files. |

For a PR, G1 and G2 are read from its CI checks (`SKILL.md` step 2 says how). CI runs G2 on the conda, docker and singularity profiles. G3 always runs locally.

## Containers and environment

| ID | Severity | Check | Rule |
|----|----------|-------|------|
| E1 | blocker | script | Containers are Seqera Wave builds from `nf-core modules containers create`: the directive points at `community-cr-prod.seqera.io` / `community.wave.seqera.io`, `meta.yml` has a `containers:` block, `.conda-lock/` holds the lock files. No `quay.io/biocontainers` or `depot.galaxyproject.org`. A version bump on a legacy module must port it. NA when the module has no `environment.yml`: the tool has no Conda package, so a custom container (often from a `Dockerfile`) is the only option. |
| E2 | major | judgment | GPU-capable modules follow the nf-core GPU modules guide. The module reads `task.accelerator` and never sets `accelerator` itself. A GPU build much larger than the CPU one gets the dual-container pattern: `environment.gpu.yml` and GPU Wave URLs for Docker and Singularity, chosen by `task.accelerator`. `cuda-version` is pinned exactly, at the lowest version the GPU package supports. GPU Python backends carry a CUDA build glob (`jaxlib=0.4.25=*cuda*`). The CUDA version is emitted on the versions topic, with a descriptive string (`no CUDA available`) on CPU. `tests/main.gpu.nf.test` is tagged `gpu` (or `gpu_highmem`), holds a real and a stub test, and uses `tests/nextflow.gpu.config` with `accelerator = 1` and `maxForks = 1`. NA for CPU-only modules. |
| E3 | minor | script | The container directive keeps the nf-core layout: the `?` and `:` branches are indented under the `container` line, never at column 0. nf-core tools older than 4.2.0 wrote them at column 0; rebuild or reformat. |

## main.nf

| ID | Severity | Check | Rule |
|----|----------|-------|------|
| M1 | blocker | script | Versions are `topic: versions` tuples with `eval(...)` (or `val('x.y.z')` under the standard `// WARN: Version information not provided by tool on CLI` comment). No `versions.yml` heredoc, except template modules. |
| M2 | major | script | Every package in `environment.yml` has its own `versions_<tool>` emit. `python` always counts. Generic utilities (`pip`, `gzip`, `pigz`, `coreutils`, `procps-ng`, `gawk`, `sed`, `grep`, `tar`, `bzip2`, `findutils`, `unzip`) are optional. |
| M3 | minor | judgment | Emitted versions are bare (`1.2.3`): no `v` prefix, tool name or hash. Check the snapshot. |
| M4 | major | judgment | One tuple per sample's files (`tuple val(meta), path(reads), path(index)`). Shared reference data (databases, indexes, genomes) gets its own `tuple val(meta2), path(db)`. Separate channels only where a tuple is impossible. |
| M5 | major | judgment | No `val` input that could be a meta field or an `ext.args` flag. A mode `val` is allowed only when the tool has no default for it and fails without it (flye: one of `--nano-raw`, `--pacbio-hifi`, ... is required). When the tool falls back to a default mode (myloasm), the mode goes through `ext.args`. Modes that need different inputs or outputs belong in separate modules. |
| M6 | major | judgment | No hardcoded tool arguments or thread counts: `task.cpus`, `task.ext.args`, `args2`... Every file input comes through an input channel, never through `ext.args`. |
| M7 | minor | script | Forced redirection `2>\|`, never plain `2>` (nf-core sets noclobber). |
| M8 | major | judgment | Output paths are `"${prefix}.ext"` whenever the name is predictable. Globs only when the tool's naming cannot be predicted. |
| M9 | blocker | judgment | No output or intermediate file can take the name of a staged input under the default prefix (it truncates the upstream file through the symlink). |
| M10 | minor | judgment | Interpolated paths and values that may contain spaces are quoted. |
| M11 | minor | script | Exactly one resource label, from the seven standard ones. |
| M12 | major | judgment | The stub creates exactly what a real run creates for the same inputs: names, input-dependent branches, cardinality, optional outputs. Gzipped outputs via `echo "" \| gzip > x.gz`, never `touch x.gz`. |
| M13 | minor | judgment | Inline scripts over ~20 lines move to `templates/`. |
| M14 | major | judgment | A module-root `nextflow.config` exists only when the module cannot run correctly without it, and the PR says why. Present without need and needed but missing both fail. |
| M15 | blocker | judgment | Every file the tool or subcommand can read, optional ones included (indexes, references, databases, configs), comes in through an input channel, and every file it can write, optional ones included, is emitted (`optional: true` when not always produced). Check against the tool's online documentation (or `--help` when the docs fall short) (step 4 of `SKILL.md`), not only against what the module already wires. Each missing input or output is its own finding. |
| M16 | minor | judgment | When the tool has a temp/scratch option that defaults to the system temp (`$TMPDIR`, `/tmp`), the script points it at the task work directory (`--tmp_dir .`, `-T .`) before `${args}`, so `ext.args` can override it. This is not a hardcoded argument under M6. `na` when the tool has no such option. |

## Tests

| ID | Severity | Check | Rule |
|----|----------|-------|------|
| T1 | blocker | script | Every test, stub included, asserts `snapshot(sanitizeOutput(process.out ...))` (`workflow.out` for subworkflows): `sanitizeOutput` inside `snapshot(...)`, never raw `.out`, no separate versions assertion. |
| T2 | major | judgment | `unstableKeys` lists only channels whose content truly changes between runs, and each exempted channel gets the strongest stable check back in the same `snapshot(...)`: line count, else `.contains()` on a line the tool always writes, or the result fields picked from such a line. A snapshotted line or value keeps no timings, paths or values derived from CPUs or memory (threads, batches, task splits), which differ on CI. Every part of a pattern matches something in that test's snapshot, and no separate `assert` repeats a value the snapshot already holds. Hand-picking channels instead of `unstableKeys` fails. |
| T3 | blocker | script | At least one `options "-stub"` test in every test file. |
| T4 | nit | script | As in the nf-core template: a bare `assert process.success` (`workflow.success` for subworkflows) comes first, then `assertAll(...)` holds the snapshot. |
| T5 | major | script | Test names follow `<organism> - <inputs> - <outputs/config>`, e.g. `sarscov2 - [ cram, crai ] - fasta - fai`. Stub tests end with ` - stub`. |
| T6 | nit | script | Sentence-style names (`Should search ... and return ...`) are nf-core-valid but not preferred; grouped inputs are written `[ bam, bai ]`, with spaces. |
| T7 | major | script | Modules: every `tests/nextflow*.config` (`nextflow.gpu.config` included) takes arguments as `ext.args = { params.module_args ?: '' }` (fixed flags may precede it), and tests that need arguments set `params { module_args = '...' }` in their `when` block. When no test sets a non-empty `module_args`, the config and the empty `module_args` blocks are dead code: drop `tests/nextflow.config`, its `config` line and the blocks. |
| T8 | blocker | script | Test data only from the `modules` branch of nf-core/test-datasets, through `params.modules_testdata_base_path` with `checkIfExists: true`, or tiny files generated in Groovy inside the test. No local fixture files, `projectDir` paths, hardcoded URLs or pipeline-branch data. A `setup` that unpacks an archive with `extract()` may copy the env var and default of `modules_testdata_base_path` from `tests/config/nf-test.config`, since `params` is null there; that default is not a hardcoded URL. |
| T9 | major | script | No empty-file md5 (`d41d8cd98f00b204e9800998ecf8427e`) in non-stub snapshots. |
| T10 | major | script | Every non-stub snapshot differs from every other one, so each test can fail when its feature is removed. Every input branch (compressed and plain, each format, optional inputs given and empty) is covered: judge that part. |
| T11 | major | script | Tags: `modules`, `modules_nfcore`, `<tool>`, `<tool>/<sub>` (subworkflows: `subworkflows`, `subworkflows_nfcore`, `subworkflows/<name>`), plus `<tool>` and `<tool>/<sub>` for every component run in a `setup` block or included by the subworkflow. |
| T12 | minor | judgment | A file-level `setup` block only when every test needs it; otherwise it goes inside each test that does. |
| T13 | minor | judgment | The smallest test data that still gives a meaningful result (sarscov2 first). |

## meta.yml

| ID | Severity | Check | Rule |
|----|----------|-------|------|
| Y1 | minor | script | Every file entry has EDAM `ontologies`, one per format its `pattern` accepts, each URL followed by its format name comment (`# FASTQ`). `ontologies: []` only when no term exists, as for every `type: directory` entry. |
| Y2 | minor | judgment | `keywords` cover research domain, data type and function, not only the tool name. Multi-tool modules add `multi-tool`. |
| Y3 | minor | script | `doi` is omitted when there is none (never `""` or `null`). Every tool has `identifier` (`""` when not on bio.tools). |
| Y4 | minor | script | Every tool has an `args_id` matching its `$args` variable. |
| Y5 | minor | judgment | Descriptions are one short line. Optional inputs and outputs say "Optional". |
| Y6 | minor | judgment | An input `pattern` covers every compression the tool reads: when it accepts gzipped input, both forms (`*.{fa,fa.gz}`) and the GZIP ontology. |
| Y7 | minor | judgment | What a description says about a file's content (columns and their order, fields, units, coordinate basis) matches a real output of the tool, or its source or documentation when a real output cannot be had. A snapshot md5 is not evidence. `na` when no description makes such a claim. |

## Subworkflows

| ID | Severity | Check | Rule |
|----|----------|-------|------|
| S1 | major | script | `meta.yml` `components:` lists every included module and subworkflow. |

## General

| ID | Severity | Check | Rule |
|----|----------|-------|------|
| C1 | minor | judgment | Comments only explain why, in as few words as possible. A comment that restates the code fails. |
| C2 | minor | script | Lowercase `channel` (`Channel` is the class) and named closure parameters, never the implicit `it`. |
| C3 | minor | judgment | The PR body describes the final diff: changes made during review are listed, notes that no longer hold are gone, and the Docker and Conda boxes are ticked once CI has passed on them. |
