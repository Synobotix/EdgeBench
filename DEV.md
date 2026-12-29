# Developer Guide

Everything you need to set up, run, test and contribute to **Synobotix EdgeBench**.

> **Audience:** this document is for people developing or modifying EdgeBench.
> If you only want to understand the project and install it, start with [README.md](./README.md).

> **Project status:** EdgeBench is at the beginning of its implementation. The initial target is a working ONNX Runtime CPU inference path. The directory layout and commands below describe the intended structure; update this document as each component is implemented.

---

## Table of contents

1. [Repository layout](#repository-layout)
2. [Prerequisites](#prerequisites)
3. [Set up](#set-up)
4. [Architecture overview](#architecture-overview)
5. [Benchmark lifecycle](#benchmark-lifecycle)
6. [Test](#test)
7. [Workflow](#workflow)
8. [Conventions](#conventions)
9. [Where to make changes](#where-to-make-changes)
10. [Reproducibility and data management](#reproducibility-and-data-management)
11. [Security](#security)
12. [Troubleshooting](#troubleshooting)

---

## Repository layout

Target layout. Directories should be created when the milestone that needs them is implemented.

```text
EdgeBench/
├── src/
│   └── edgebench/
│       ├── __init__.py
│       ├── core/                 # Benchmark orchestration and shared interfaces
│       ├── runtimes/             # ONNX Runtime adapter and future backends
│       ├── inputs/               # Video and prepared-input readers
│       ├── monitoring/           # CPU, RAM and future hardware monitoring
│       ├── metrics/              # Latency, throughput and summary statistics
│       ├── reports/              # JSON and future report exporters
│       └── cli.py                # Command-line interface
├── configs/                      # Benchmark configuration files
├── models/                       # Local model files; not committed by default
├── datasets/                     # Local input data; not committed by default
├── results/                      # Local benchmark outputs; not committed by default
├── tests/
│   ├── unit/
│   └── integration/
├── docs/                         # Project documentation
├── .github/                      # Issue and pull-request templates / CI
├── pyproject.toml                # Poetry project and dependency configuration
├── poetry.lock                   # Locked dependency versions
├── README.md
├── CONTRIBUTING.md
├── LICENSE
└── DEV.md                        # This document
```

Keep the package under `src/` and install it in editable mode through Poetry. Do not add modules before there is a concrete implementation need.

---

## Prerequisites

| Tool | Version | Why |
|---|---|---|
| Python | 3.10–3.12 | Initial supported Python range |
| Poetry | Current stable release | Dependency and environment management |
| Git | Recent version | Version control |
| ONNX Runtime | Managed by Poetry | Initial CPU inference backend |
| OpenCV | Managed by Poetry | Video input |
| Linux | Recommended | Initial development target |

A CUDA-capable GPU is not required for the initial milestone. CUDA and TensorRT are future extensions and must not be assumed available.

---

## Set up

### 1. Clone the repository

```bash
git clone https://github.com/synobotix/EdgeBench.git
cd EdgeBench
```

### 2. Configure Poetry

Create the virtual environment inside the repository:

```bash
poetry config virtualenvs.in-project true --local
```

Install the dependencies declared in `pyproject.toml`:

```bash
poetry install
```

Run commands inside the environment with:

```bash
poetry run <command>
```

For example:

```bash
poetry run python --version
poetry run pytest
```

The exact environment activation command depends on the Poetry version. `poetry run` is the preferred version-independent workflow.

### 3. Dependency management

Add runtime dependencies with:

```bash
poetry add <package>
```

Add development dependencies with:

```bash
poetry add --group dev <package>
```

Remove dependencies with:

```bash
poetry remove <package>
```

After changing dependencies, commit both `pyproject.toml` and `poetry.lock`.

Do not use ad-hoc `pip install` commands to manage project dependencies. Use Poetry so that the project configuration remains the source of truth.

### 4. Verify the environment

Once the initial dependencies have been added:

```bash
poetry run python -c "import cv2, numpy, onnxruntime, psutil; print('Environment OK')"
poetry run python -c "import onnxruntime as ort; print(ort.get_available_providers())"
```

The first implementation should use `CPUExecutionProvider`.

---

## Architecture overview

EdgeBench is organized around distinct responsibilities:

- **Input layer:** provides repeatable inputs to the inference runtime.
- **Runtime adapter:** loads a model and executes inference through a specific backend.
- **Benchmark core:** controls warm-up, measured iterations and run lifecycle.
- **Monitoring:** collects system and process resource measurements.
- **Metrics:** computes latency and throughput statistics from raw samples.
- **Report layer:** exports measurements and metadata in a machine-readable format.
- **CLI:** exposes benchmark configuration and execution to the user.

The benchmark core should not depend directly on ONNX Runtime. Runtime-specific behavior belongs in the adapter.

### Initial data flow

```mermaid
flowchart TD
    A["Benchmark configuration"] --> B["Input reader"]
    B --> C["Benchmark engine"]
    C --> D["Runtime interface"]
    D --> E["ONNX Runtime CPU adapter"]
    E --> F["Inference outputs"]
    C --> G["System monitor"]
    C --> H["Latency samples"]
    F --> I["Run results"]
    G --> I
    H --> I
    I --> J["Metrics and summary"]
    J --> K["JSON report"]
```

This diagram describes the target flow. Components become implemented only when their corresponding milestone is complete.

---

## Benchmark lifecycle

A benchmark run should follow a consistent sequence:

1. **Validate configuration:** check model path, input shape, runtime options and iteration counts.
2. **Record environment:** collect software versions, operating system and available hardware information.
3. **Load model:** initialize the selected runtime and record loading time separately.
4. **Prepare input:** validate and preprocess the input according to the model contract.
5. **Warm up:** execute a configurable number of inferences that are excluded from latency statistics.
6. **Measure:** execute the configured number of measured iterations and record individual latency samples.
7. **Monitor:** collect CPU and memory measurements using a documented sampling method.
8. **Compute metrics:** calculate P50, P95, P99, maximum observed latency and throughput.
9. **Export:** write raw samples, summary metrics and run metadata to the result directory.

### Measurement rules

- Use a monotonic high-resolution timer such as `time.perf_counter()` for elapsed time.
- Keep model loading and warm-up outside the measured inference interval.
- Record individual samples; do not retain only averages.
- Clearly define whether preprocessing and postprocessing are included in latency.
- State whether throughput is measured per frame, batch or request.
- Do not compare runs with different inputs or materially different configurations without documenting the difference.
- A maximum observed latency is not a formal worst-case execution-time guarantee.
- CPU and RAM sampling overhead should be considered and documented.

---

## Test

Run the test suite:

```bash
poetry run pytest
```

Run a specific test directory:

```bash
poetry run pytest tests/unit
```

Run tests with coverage when the development dependency is configured:

```bash
poetry run pytest --cov=edgebench --cov-report=term-missing
```

### Testing rules

- Unit-test metric calculations, configuration validation and runtime-adapter behavior.
- Use small deterministic inputs for tests.
- Mock expensive or hardware-dependent operations in unit tests.
- Integration tests may require a small, redistributable ONNX test model.
- Tests must not require a GPU.
- Mark hardware-specific tests explicitly and skip them by default when the required hardware is unavailable.
- Do not make tests depend on local files in `models/` or `datasets/` unless the test fixture downloads or creates them deterministically.

---

## Workflow

The detailed contribution policy will be maintained in [CONTRIBUTING.md](./CONTRIBUTING.md). Until then:

- Create a focused branch for each change.
- Keep pull requests small and tied to a clear issue or milestone.
- Add tests for behavior changes.
- Update documentation when commands, interfaces or behavior change.
- Do not commit generated benchmark outputs, large models or datasets.
- Include the test results and a short explanation of the change in the pull request.

### Suggested branch prefixes

| Prefix | Use |
|---|---|
| `feat/` | New capability |
| `fix/` | Bug fix |
| `docs/` | Documentation |
| `test/` | Test-only change |
| `refactor/` | Internal restructuring |
| `spike/` | Time-boxed technical investigation |

---

## Conventions

### Python

- Follow PEP 8 and use Ruff for formatting and linting when configured.
- Add type hints to public functions and interfaces.
- Add docstrings to public modules, classes and functions.
- Use `pathlib` for filesystem paths.
- Avoid hard-coded machine-specific paths.
- Keep runtime-specific code inside `runtimes/`.
- Keep metric calculations independent from the runtime implementation.
- Use explicit configuration values for warm-up and measured iteration counts.
- Handle inference errors explicitly; do not silently discard failed iterations.

### Benchmark results

- Store raw latency samples as well as summary statistics.
- Include enough metadata to reproduce the run.
- Use stable, documented field names in JSON reports.
- Distinguish measured values from derived values.
- Never fabricate or manually adjust benchmark results.
- Record failures and incomplete runs rather than presenting them as successful measurements.

### Documentation

- Keep the README focused on users and project scope.
- Keep this guide focused on development and maintenance.
- Document benchmark methodology and metric definitions.
- Update documentation in the same pull request as the behavior it describes.

---

## Where to make changes

| You want to… | Touch |
|---|---|
| Add a new inference backend | `src/edgebench/runtimes/` |
| Change benchmark orchestration | `src/edgebench/core/` |
| Add a video or input source | `src/edgebench/inputs/` |
| Add CPU or memory monitoring | `src/edgebench/monitoring/` |
| Add or change a metric | `src/edgebench/metrics/` and its unit tests |
| Change report structure | `src/edgebench/reports/` and report tests |
| Add a CLI command | `src/edgebench/cli.py` |
| Add benchmark defaults | `configs/` |
| Add a unit or integration test | `tests/` |
| Change installation or dependencies | `pyproject.toml` and `poetry.lock` |
| Add documentation | `docs/`, `README.md` or this file |

---

## Reproducibility and data management

Model files, datasets and benchmark outputs can be large. Keep them out of Git unless there is a specific, justified reason to version a small test fixture.

Recommended local directories:

- `models/`: model files used for local experiments.
- `datasets/`: input videos and prepared data.
- `results/`: benchmark reports and raw measurements.

Add these directories or their contents to `.gitignore` as appropriate. Keep small, legally redistributable test fixtures under `tests/fixtures/`.

For every published benchmark, record:

- Git commit hash.
- Model name and checksum.
- Input dataset or video identifier and checksum when possible.
- Runtime and dependency versions.
- Hardware and operating-system details.
- Benchmark configuration.
- Raw measurements and generated report.

Do not publish model weights or datasets unless their licenses permit redistribution.

---

## Security

Treat model files and input media as external data. Validate file paths and configuration values before use.

- Do not load untrusted serialized Python objects.
- Prefer standard ONNX model loading through the declared runtime.
- Do not execute code contained in datasets, model metadata or input files.
- Do not commit access tokens, credentials or private data.
- Keep dependencies updated and review security advisories.
- Document the origin and license of test models and datasets.

Report security vulnerabilities privately to the project maintainers rather than publishing exploit details in a public issue.

---

## Troubleshooting

| Symptom | First thing to check |
|---|---|
| `poetry: command not found` | Check the Poetry installation and ensure its binary directory is on `PATH`. |
| Poetry selects an unexpected Python version | Run `poetry env use /path/to/python3.12`, then `poetry install`. |
| ONNX Runtime import fails | Reinstall the environment with `poetry install` and check Python compatibility. |
| No `CPUExecutionProvider` listed | Verify the installed ONNX Runtime package and its installation. |
| Model input shape mismatch | Inspect the model's declared input names, dimensions and data types. |
| Inference results vary between runs | Check input determinism, runtime settings, threading and measurement methodology. |
| Latency is unexpectedly high | Separate preprocessing, inference and postprocessing timings; check CPU load and warm-up. |
| Memory usage appears inconsistent | Confirm whether the metric is process RSS, system memory or another measure. |

<p align="right">(<a href="#readme-top">back to top</a>)</p>
