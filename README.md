<a id="readme-top"></a>
<br />

[![Tech][tech-shield]][tech-url]
[![project_license][license-shield]][license-url]
[![Contributors][contributors-shield]][contributors-url]


<div align="center">
  <a href="https://github.com/synobotix/EdgeBench">
    <img src="docs/assets/pictures/logo.png" alt="Synobotix EdgeBench logo" width="80" height="80">
  </a>

  <h3 align="center">Synobotix EdgeBench</h3>

  <p align="center">
    Reproducible benchmarking framework for AI inference, focused on performance,
    resource usage and deployment constraints relevant to edge and robotic systems.
    <br />
    <a href="docs/"><strong>Explore the documentation »</strong></a>
    <br />
    <br />
    <a href="https://github.com/synobotix/EdgeBench/issues">Report a bug</a>
    ·
    <a href="https://github.com/synobotix/EdgeBench/issues">Request a feature</a>
  </p>
</div>

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#project-goals">Project Goals</a></li>
        <li><a href="#planned-capabilities">Planned Capabilities</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li><a href="#project-status">Project Status</a></li>
    <li><a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#first-run">First Run</a></li>
      </ul>
    </li>
    <li><a href="#benchmark-methodology">Benchmark Methodology</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

---

## About The Project

**Synobotix EdgeBench** is an open-source Python framework for benchmarking machine-learning inference workloads.

Its purpose is to make performance measurements easier to run, compare and reproduce. The first version focuses on running ONNX models on a CPU and collecting execution metrics. The architecture is intended to support additional inference backends and hardware targets later.

EdgeBench is designed around a practical engineering question:

> What does it cost to run a model on a given system, and what performance can be measured under clearly documented conditions?

The project separates model execution, benchmark orchestration, system monitoring and report generation. This separation should make it possible to add new runtimes without rewriting the benchmark engine.

### Project Goals

- **Reproducible benchmarks**: record the model, runtime, configuration and environment used for each run.
- **Inference measurements**: measure per-inference latency and throughput after a configurable warm-up.
- **Resource monitoring**: collect CPU and memory information during execution.
- **Comparable reports**: export structured results that can be inspected or processed by other tools.
- **Extensible runtime architecture**: keep the benchmark engine independent from a specific inference provider.
- **Edge AI preparation**: establish a reliable measurement foundation before investigating model optimization or embedded deployment.

### Planned Capabilities

The initial scope is deliberately limited:

- Load and execute an ONNX model with ONNX Runtime on CPU.
- Accept a repeatable input, initially a video or a sequence of prepared inputs.
- Separate model loading, warm-up and measured inference.
- Record latency samples and calculate P50, P95, P99 and maximum observed latency.
- Measure throughput and collect CPU and RAM statistics.
- Export results to JSON.

The following capabilities are future extensions, not current features:

- CUDA and TensorRT execution providers.
- Quantization and model optimization experiments.
- Power and energy measurements on supported hardware.
- ROS 2 integration and live robot sensor streams.
- Embedded hardware benchmarking, including NVIDIA Jetson platforms.

### Built With

- [![Python][Python]][Python-url]
- [![ONNX Runtime][ONNXRuntime]][ONNXRuntime-url]
- [![OpenCV][OpenCV]][OpenCV-url]
- [![NumPy][NumPy]][NumPy-url]
- [![Poetry][Poetry]][Poetry-url]
- [![Pytest][Pytest]][Pytest-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Project Status

**Current stage: initial infrastructure development.**

The project is being built incrementally. The first milestone is to establish the Python package, the ONNX Runtime CPU adapter and a minimal inference path.

No optimization results, embedded-hardware results or performance claims should be inferred from the roadmap. They will be published only after the corresponding experiments have been implemented and measured.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

Follow these steps to set up a local development copy.

### Prerequisites

| Tool | Version | Why |
|---|---|---|
| Python | 3.10–3.12 | Supported project runtime for the initial setup |
| Poetry | Current stable release | Dependency and virtual-environment management |
| Git | Recent version | Version control |
| Operating system | Linux recommended initially | Primary development environment |
| ONNX model | Compatible with ONNX Runtime | Input for inference experiments |

A GPU is **not required** for the initial CPU-based milestone.

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/synobotix/EdgeBench.git
   cd EdgeBench
   ```

2. **Configure Poetry to create the virtual environment inside the repository**

   ```bash
   poetry config virtualenvs.in-project true --local
   ```

3. **Install the project and its dependencies**

   ```bash
   poetry install
   ```

4. **Activate the environment when needed**

   ```bash
   poetry env activate
   ```

   Alternatively, run commands directly through Poetry:

   ```bash
   poetry run python --version
   ```

Poetry uses `pyproject.toml` to declare dependencies and `poetry.lock` to keep installations reproducible. Commit both files to version control.

### First Run

The first milestone will provide a command-line entry point once the CLI has been implemented. Until then, verify that the environment can import the main dependencies:

```bash
poetry run python -c "import cv2, numpy, onnxruntime, psutil; print('Environment OK')"
```

To inspect the available ONNX Runtime execution providers:

```bash
poetry run python -c "import onnxruntime as ort; print(ort.get_available_providers())"
```

The initial target is `CPUExecutionProvider`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Benchmark Methodology

A benchmark is meaningful only when its conditions are documented.

Each run should record, where applicable:

- Model identifier, file checksum, input shape and input data reference.
- ONNX Runtime version and execution provider.
- Python version, operating system and CPU information.
- Benchmark configuration, including warm-up count and measured iterations.
- Model loading time, reported separately from inference latency.
- Individual latency samples and summary statistics.
- CPU and RAM measurements, with the sampling method documented.

### Metrics

| Metric | Meaning |
|---|---|
| P50 latency | Median measured inference latency |
| P95 latency | 95th percentile measured latency |
| P99 latency | 99th percentile measured latency |
| Maximum observed latency | Highest latency observed in this run; not a worst-case guarantee |
| Throughput | Number of processed inputs per second, under the stated measurement method |
| CPU usage | Process or system CPU utilization, clearly identified |
| RAM usage | Process memory usage, with the measurement definition stated |

Comparisons must use the same inputs and equivalent conditions. Results from different machines or execution providers must not be presented as directly comparable without explaining the differences.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

The roadmap is subject to change as implementation and experiments progress.

| Milestone | Scope | Status |
|---|---|---|
| M0 | Repository and Poetry project setup | In progress |
| M1 | ONNX Runtime CPU adapter and first inference | Planned |
| M2 | Benchmark engine and latency statistics | Planned |
| M3 | CPU/RAM monitoring and JSON reports | Planned |
| M4 | CLI, tests and reproducible benchmark examples | Planned |
| M5 | Additional execution providers and hardware support | Future |
| M6 | Model optimization experiments | Future |

The optimization phase will begin only after the benchmark infrastructure produces reliable baseline measurements.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Contributions, bug reports and technical feedback are welcome.

Before opening a pull request:

1. Check the existing issues.
2. Create a focused branch.
3. Add or update tests for behavior changes.
4. Run the test and lint checks.
5. Update the documentation when commands, interfaces or behavior change.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the detailed workflow once it is available.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the MIT License. See [`LICENSE`](./LICENSE) for details.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

**Synobotix**

[Rémi Boivin](https://www.linkedin.com/in/remi-boivin-embedded-edge-ai-engineer/) - [contact@synobotix.com](mailto:contact@synobotix.com) - [EdgeBench](https://github.com/synobotix/EdgeBench)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[tech-shield]: https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54
[tech-url]: https://www.python.org/
[contributors-shield]: https://img.shields.io/github/contributors/synobotix/EdgeBench.svg?style=for-the-badge
[contributors-url]: https://github.com/synobotix/EdgeBench/graphs/contributors
[stars-shield]: https://img.shields.io/github/stars/synobotix/EdgeBench.svg?style=for-the-badge
[stars-url]: https://github.com/synobotix/EdgeBench/stargazers
[license-shield]: https://img.shields.io/github/license/synobotix/EdgeBench.svg?style=for-the-badge
[license-url]: https://github.com/synobotix/EdgeBench/blob/main/LICENSE

[Python]: https://img.shields.io/badge/python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://python.org/
[ONNXRuntime]: https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white
[ONNXRuntime-url]: https://onnxruntime.ai/
[OpenCV]: https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white
[OpenCV-url]: https://opencv.org/
[NumPy]: https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white
[NumPy-url]: https://numpy.org/
[Poetry]: https://img.shields.io/badge/Poetry-60A5FA?style=for-the-badge&logo=poetry&logoColor=white
[Poetry-url]: https://python-poetry.org/
[Pytest]: https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white
[Pytest-url]: https://docs.pytest.org/
