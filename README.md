# Open AI Benchmark Lab

### A reproducible research framework for benchmarking, fine-tuning, and optimizing open-weight AI models

**Research proposal** · **Independent student research** · **12-month roadmap**

**Scope:** LLMs · VLMs · OCR | **Target compute:** NVIDIA A100 · H100

> **Making AI model evaluation more transparent, reproducible, and accessible.**
>
> Building a practical bridge between open-weight AI research and real-world document intelligence, one measurable experiment at a time.

**Project status:** Research proposal / pre-implementation. This repository outlines an independent student research initiative. The architecture, experiments, funding request, and milestones below are planned, not completed. No benchmark results or GPU sponsorship are claimed at this stage.

[Vision](#vision) · [Research objectives](#research-objectives) · [Architecture](#proposed-architecture) · [Methodology](#research-methodology) · [GPU strategy](#compute-and-modal-integration) · [Roadmap](#research-roadmap) · [Deliverables](#planned-deliverables)

---

## Vision

Open-weight AI models are advancing rapidly, but selecting the right model for a particular task remains difficult. Public benchmark scores rarely capture the complete picture of real-world deployment: accuracy, latency, memory usage, cost, reliability, and the potential gains from domain-specific fine-tuning.

**Open AI Benchmark Lab** is a proposed open-source research platform designed to investigate these trade-offs systematically. The project will focus on large language models (LLMs), vision-language models (VLMs), and optical character recognition (OCR), with a particular emphasis on multilingual documents, engineering drawings, and technical information extraction.

Rather than pursuing a single leaderboard, the research will explore how different models behave under comparable conditions, how they can be adapted efficiently, and how their performance can be measured and reproduced by others.

The long-term ambition is to create a useful experimental foundation for students, researchers, and developers who want to evaluate AI models without relying solely on marketing claims or isolated benchmark scores.

## Research objectives

| Research pillar | Objective |
| --- | --- |
| Model benchmarking | Compare open-weight models across consistent datasets, hardware, and inference settings. |
| Parameter-efficient fine-tuning | Investigate LoRA and QLoRA for domain-specific adaptation while limiting training resource requirements. |
| Document intelligence | Evaluate text recognition, structured extraction, layout understanding, and interpretation of technical documents. |
| Multilingual understanding | Investigate recognition and extraction quality for English, Japanese, and Vietnamese documents, subject to dataset availability. |
| Inference optimization | Study quantization, batching, context length, and inference backends to balance performance and resource use. |
| Compute efficiency | Measure GPU memory, latency, throughput, GPU-hours, and estimated operational cost. |
| Reproducibility | Publish experiment configurations, evaluation scripts, methodology, and appropriately licensed artifacts. |

## Research questions

1. Which model architectures provide the strongest accuracy-to-compute trade-off for document understanding and technical information extraction?
2. How much can LoRA and QLoRA improve domain-specific performance compared with the original model?
3. How do A100 and H100 GPUs differ in throughput, memory utilization, and cost for comparable workloads?
4. What accuracy and latency trade-offs arise from quantization, batching, and alternative inference settings?
5. How reliably do models extract text, dimensions, tables, and other structured information from challenging technical documents?
6. Can a standardized evaluation pipeline make experiments easier to reproduce across hardware and software environments?

## Proposed scope

| Model category | Planned tasks |
| --- | --- |
| Large language models | Reasoning, structured extraction, summarization, and domain adaptation. |
| Vision-language models | Document visual reasoning, diagram understanding, and image-to-structured-data extraction. |
| OCR models and pipelines | Text detection and recognition, multilingual transcription, layout-aware extraction, and reading order. |

Candidate models will be selected based on task suitability, hardware requirements, availability of weights, and applicable licenses. The initial study will prioritize a manageable set of models rather than attempt to benchmark every available model. Fine-tuning will be performed only where the architecture, tooling, and license permit it.

Planned document types include public or synthetic scanned documents, tables, forms, technical specifications, and engineering-style drawings. The project will use public, licensed, or self-generated datasets; private or proprietary material will not be uploaded or published without authorization.

## Proposed architecture

The platform is intended to separate dataset preparation, experiment execution, evaluation, and reporting so that new models and hardware configurations can be introduced without redesigning the entire workflow.

```text
                  Public / synthetic datasets
                               |
                    Preprocessing & validation
                               |
                    Versioned dataset splits
                               |
  Model registry ------> Experiment orchestrator
                        /                     \
               Baseline inference       LoRA / QLoRA fine-tuning
                        |                     |
                        |               Adapter artifacts
                        |                     |
                        |               Fine-tuned inference
                        \                     /
                      Evaluation & profiling
                               |
                   Metrics & experiment tracking
                               |
                     Reports & visualization
                               |
                 Reproducible research artifacts
```

### Planned technology stack

| Layer | Candidate technologies |
| --- | --- |
| Programming | Python, YAML, JSON |
| Model execution | PyTorch, Hugging Face Transformers, task-specific OCR libraries |
| Fine-tuning | PEFT, LoRA, QLoRA, bitsandbytes where supported |
| Inference | Transformers and compatible optimized inference engines such as vLLM |
| GPU infrastructure | Modal, NVIDIA A100 and H100 |
| Experiment tracking | MLflow or a lightweight versioned experiment registry |
| Data processing | Pillow, OpenCV, NumPy, pandas |
| Reporting | Jupyter, Markdown, CSV/JSON, interactive visualizations as needed |
| Version control and quality | Git, GitHub, automated tests, pinned dependency versions |

The stack is provisional and will be adjusted based on compatibility, licensing, and experimental requirements.

## Research methodology

### 1. Baseline evaluation

Establish a controlled reference point for each selected model using documented prompts, dataset versions, input resolutions, decoding parameters, and hardware configurations. Measure output quality and resource consumption before performing any fine-tuning.

### 2. Domain-specific dataset preparation

Prepare and validate representative samples for multilingual document processing and technical extraction tasks. Record dataset provenance and licensing, define task-specific schemas, and separate training, validation, and held-out test data. Prevent duplicate or near-duplicate documents from leaking between splits where practical.

### 3. Parameter-efficient fine-tuning

Use compatible open-weight models to investigate LoRA and QLoRA adaptation. Planned experiments include adapter rank, learning rate, batch size, training steps, and quantization settings. Compare adapted models with their original baselines under the same evaluation protocol. Full-model training from scratch is outside the initial scope.

### 4. Inference and resource optimization

Investigate supported precision formats, quantization, batching, and inference configurations. Use warm-up runs and repeated measurements to distinguish startup overhead from steady-state performance. Record model revision, software versions, hardware, and configuration for each run.

### 5. Comparative analysis

Evaluate accuracy, latency, throughput, memory use, training stability, and estimated cost. Report trade-offs and failure cases, not only the best-performing configuration. Where feasible, repeat experiments with multiple seeds and report variability. Keep the held-out test set separate from hyperparameter selection.

### Evaluation metrics

| Dimension | Candidate metrics |
| --- | --- |
| OCR quality | Character Error Rate (CER), Word Error Rate (WER) where appropriate |
| Structured extraction | Exact match, field-level precision, recall, F1, schema validity |
| Visual understanding | Task accuracy, extraction correctness, categorized failure analysis |
| Inference performance | End-to-end latency, time to first token and tokens/second where applicable, p50/p95 latency |
| Training performance | Training loss, validation metrics, convergence, peak VRAM, training time |
| Compute efficiency | GPU-hours, peak GPU memory, throughput per dollar, estimated cost per experiment |
| Reliability | Failure rate, invalid outputs, sensitivity to image quality and input variations |

Metrics will be chosen for each task rather than applied indiscriminately across different model categories. GPU comparisons will use matched workloads and settings where feasible, with any differences explicitly documented.

## Compute and Modal integration

Access to high-performance GPUs is a major practical constraint for this independent student research project. Modal is the proposed compute platform for running workloads that exceed the capabilities of local hardware.

The intended workflow is to develop and validate small experiments locally, package reproducible GPU environments, and execute larger inference and fine-tuning workloads remotely. Modal would support controlled access to A100 and H100 GPU instances, repeatable experiment execution, and storage of model adapters and evaluation artifacts.

### Proposed compute grant request

**Requested compute credit: USD 1,000**

| Resource | Initial planning allocation |
| --- | ---: |
| H100 GPU experiments | $400 |
| A100 GPU experiments | $450 |
| CPU, memory, storage, and contingency | $150 |
| **Total** | **$1,000** |

The initial workload target is approximately 100 H100 GPU-hours and 180 A100 GPU-hours, subject to the GPU variants selected, actual Modal rates, resource overhead, and available credit. These are planning targets, not guaranteed runtime or verified price quotes. The allocation will be revised after pilot measurements using the applicable pricing and credit terms.

The credit would support baseline inference, parameter-efficient fine-tuning, limited hyperparameter searches, repeated evaluation runs, and GPU performance profiling. The proposed research does not depend on training a foundation model from scratch.

### Responsible compute strategy

- Start with small datasets, smaller models, and short pilot runs before scaling.
- Use parameter-efficient adaptation instead of full fine-tuning where appropriate.
- Set per-experiment timeouts, concurrency limits, and explicit resource budgets.
- Cache reusable artifacts and avoid redundant training or evaluation runs.
- Record actual resource usage and review remaining budget before launching additional experiments.
- Treat the requested grant as a limited initial resource, not as guaranteed funding for the entire 12-month program.

If grant funding is unavailable, the project will begin with a smaller experiment scope using locally available hardware or other affordable compute resources.

## Research roadmap

**Total planned research duration: 12 months (approximately 52 weeks).**

The first public milestone is targeted for **week 12**, followed by incremental releases throughout the research period, subject to compute availability and progress.

| Phase | Timeline | Planned outcomes |
| --- | --- | --- |
| Phase 01 — Foundations | Weeks 1–4 | Literature and model review, dataset selection, evaluation design, local prototype. |
| Phase 02 — Baseline experiments | Weeks 5–12 | Initial benchmark pipeline, pilot GPU experiments, first public technical report and prototype. |
| Phase 03 — Domain adaptation | Weeks 13–24 | LoRA/QLoRA experiments, validation, baseline versus adapted model comparisons. |
| Phase 04 — Performance optimization | Weeks 25–36 | Quantization and inference tuning, matched GPU comparisons, cost and memory profiling. |
| Phase 05 — Consolidation and release | Weeks 37–52 | Expanded evaluation where feasible, reproducibility review, documentation, and final research report. |

```text
Weeks 01-04  | Foundations
Weeks 05-12  | Baseline benchmarking    [First public milestone]
Weeks 13-24  | Domain adaptation / LoRA / QLoRA
Weeks 25-36  | Inference & resource optimization
Weeks 37-52  | Consolidation & final research release
```

The timeline is an intended research plan rather than a guarantee. The scope of later stages will depend on available compute, data, and initial findings.

## Proposed repository structure

```text
open-ai-benchmark-lab/
├── README.md
├── configs/                 # Model, dataset, hardware, and experiment configurations
├── datasets/                # Dataset manifests, schemas, and preparation utilities
├── models/                  # Model adapters and loading interfaces
├── benchmarks/              # Baseline and comparative evaluation workflows
├── finetuning/              # LoRA / QLoRA training workflows
├── inference/               # Inference runners and optimization experiments
├── evaluation/              # Metrics, validation, and error analysis
├── infrastructure/          # Planned Modal execution environments
├── experiments/             # Versioned experiment definitions and metadata
├── reports/                 # Public benchmark and research reports
├── notebooks/               # Exploratory and reproducible analysis
├── tests/                   # Automated correctness and regression tests
└── docs/                    # Methodology, reproducibility, and usage guides
```

This is the intended structure. At the proposal stage, implementation files may not yet exist.

## Planned deliverables

- A modular benchmark framework with documented experiment configurations.
- A curated set of dataset manifests and legally shareable evaluation samples or generation scripts.
- Baseline and fine-tuned model comparisons, with metrics and limitations.
- Reproducible LoRA/QLoRA configurations and shareable adapters where licenses allow.
- GPU performance, memory, and cost-efficiency analysis.
- A public technical report at the initial milestone and a consolidated research report by the end of the project.
- Documentation enabling other students and researchers to replicate selected experiments.

## Open research and reproducibility

The project aims to share useful results regardless of whether an experiment improves performance. Negative findings, observed limitations, and reproducibility challenges are part of the research output.

Each published experiment should, where practical, include the model identifier and revision, dataset version and split, configuration, hardware and software environment, random seed, evaluation method, measured results, and relevant limitations.

The planned research code will be released under an appropriate open-source license once selected. Third-party models, datasets, and derived artifacts remain subject to their own licenses. No assumption is made that every open-weight model can be redistributed or used without restrictions.

## Current progress

- [x] Define the initial research concept and scope.
- [x] Draft the proposed methodology and 12-month roadmap.
- [ ] Select initial models and datasets.
- [ ] Establish the local development environment.
- [ ] Implement the baseline evaluation pipeline.
- [ ] Validate GPU execution and resource estimates.
- [ ] Conduct parameter-efficient fine-tuning experiments.
- [ ] Publish the first benchmark report.
- [ ] Release the consolidated research findings.

## Support and collaboration

This is an independent student-led research initiative, currently at the planning stage. Feedback on experimental design, dataset selection, evaluation metrics, and reproducibility is welcome.

Compute support would help make the proposed GPU experiments feasible and accelerate the transition from research concept to working prototype. Modal is a proposed infrastructure provider; no grant approval, sponsorship, affiliation, or endorsement is implied.

## Long-term vision

The ambition of Open AI Benchmark Lab is not simply to identify the fastest or largest model. It is to develop a structured way to understand **which model works best, under which conditions, at what computational cost, and with what limitations**.

By combining benchmarking, domain adaptation, and reproducible experimentation, the project aims to help make advanced AI research more practical and accessible to independent researchers and the wider open-source community.

---

**Open AI Benchmark Lab** · Independent student research · Research proposal

*Measure rigorously. Adapt efficiently. Share transparently.*
