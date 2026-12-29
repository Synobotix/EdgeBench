# EdgeBench

### Reproducible AI Inference Benchmarking for Edge Systems

**Measure. Compare. Optimize. Deploy.**

EdgeBench is an open-source benchmarking framework designed to evaluate AI inference performance across edge computing environments.

It aims to provide a consistent and reproducible way to measure inference performance, resource consumption, and model efficiency across different runtimes, configurations, and hardware platforms.

Whether you are evaluating an ONNX model, comparing inference backends, or preparing an AI workload for deployment on an edge device, EdgeBench provides the foundation for evidence-based engineering decisions.

---

## Why EdgeBench?

Deploying AI models on edge devices involves more than measuring raw inference speed.

Real-world constraints include:

- **Latency:** How long does each inference take?
- **Throughput:** How many inferences can the system process per second?
- **Memory:** What is the actual RAM consumption?
- **CPU utilization:** How much computational capacity does inference require?
- **Model efficiency:** What is the trade-off between model size, performance, and accuracy?
- **Reproducibility:** Can the same benchmark be repeated under comparable conditions?

EdgeBench aims to bring these measurements together in a unified benchmarking workflow.

The objective is simple: replace assumptions and marketing claims with measurable, reproducible results.

## Core Objectives

| Objective | Description |
|---|---|
| Performance benchmarking | Measure inference latency and throughput. |
| Resource monitoring | Track CPU and memory consumption. |
| Runtime comparison | Evaluate different inference backends. |
| Model optimization | Compare model formats and optimization strategies. |
| Reproducibility | Standardize benchmark execution and reporting. |
| Reporting | Generate structured results for analysis and comparison. |

## Documentation

Explore the documentation to understand the project and its technical foundations.

### Development

| File | Usage |
|---|---|
| [Development Setup](../DEV.md) | Prepare your local development environment. |
| [Testing](../DEV.md#test) | Run and extend the test suite. |
| [Contributing](../CONTRIBUTING.md) | Learn how to contribute. |

*Documentation sections are progressively developed as the corresponding features become available.*

---

## Technical Scope

EdgeBench is being developed around a modular architecture.

Its planned technical foundations include:

|Tech|Usage in EdgeBench|
|---|---|
| **Python** | Core framework and benchmark orchestration. |
| ONNX Runtime** | Initial inference backend. |
| NumPy and OpenCV** | Input processing and data handling. |
| psutil** | System resource monitoring. |
| Typer and Rich** | Command-line interface. |
| Matplotlib** | Benchmark visualization. |
| pytest** | Automated testing. |

The architecture is intended to support additional runtimes and hardware platforms over time.

## Engineering Philosophy

EdgeBench follows a measurement-driven engineering approach.

Every benchmark should aim to be:

- **Reproducible:** Identical conditions should produce comparable measurements.
- **Transparent:** Measurement methodology and system constraints should be documented.
- **Modular:** Runtimes, metrics, inputs, and reporting should remain independent components.
- **Extensible:** New hardware platforms and inference backends should be integrable.
- **Practical:** Results should help engineers make real deployment decisions.

Performance should never be evaluated in isolation. Latency, throughput, memory consumption, computational requirements, and model quality must be considered together.

**EdgeBench: Benchmark with evidence, optimize with confidence.**
