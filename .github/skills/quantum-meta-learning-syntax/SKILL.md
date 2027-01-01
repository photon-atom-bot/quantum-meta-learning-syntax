---
name: quantum-meta-learning-syntax
description: Use when changing or reviewing this repository's Q# meta-learning syntax-validation workflow, upstream source/ref, or validation documentation.
---

# Quantum meta-learning syntax consumer

This repository is a consumer of a reusable syntax validator for Q# meta-learning utilities in Windows AI Quantum Agent. Its README identifies `WINDOWS-AI-QUANTUM-AGENT/AutoML/meta/MetaLearning.qs` at commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9` as the upstream source. The documented check is intended to use the QDK to load/compile Q# syntactically in an isolated project; it does **not** execute operations or validate Azure Quantum, a QPU, or hardware. The README also says the caller is limited to `workflow_dispatch`, and that `@main` is provisional pending publication of an updated suite version with 15 IDs. Treat these as repository documentation, not proof of current Actions success.

## Workflow

1. Read `README.md` and the relevant file under `.github/workflows/` before changing anything. Confirm the intended upstream file, pinned commit, reusable-suite reference, trigger, and status from the current checked-in files; do not assume README statements remain current.
2. Make the smallest change that serves the requested consumer-side syntax-check purpose. Keep upstream Q# implementation changes out of scope unless explicitly requested. Do not invent validator inputs, outputs, package APIs, or suite behavior; inspect the existing workflow and referenced documentation for its actual contract.
3. For syntax-only requests, limit verification to static checks: inspect the diff, validate workflow YAML with an available parser/linter if present, and check documentation/reference consistency. Do not run Q# operations or represent static checks as QDK compilation. Run the documented isolated QDK syntax check only when the current workflow/suite configuration and available environment support it; record exactly what ran and its outcome.
4. For benchmark or performance requests, first clarify the intended metric and workload from repository evidence. Avoid expensive, long-running, cloud, or hardware-affecting workloads unless explicitly asked and authorized. A syntax validator is not a performance benchmark.
5. Report changed paths, commands/checks and results, and any unavailable or unverified checks. Separate syntax/static evidence from QDK compilation, runtime execution, quantum-result, and hardware evidence; never claim the latter from the former.

## Boundaries

Do not imply that a successful syntax check demonstrates correct quantum behavior, performance, Azure Quantum compatibility, or hardware execution. Do not claim the reusable suite version or workflow has passed Actions unless you actually verify that run. Treat `@main` as provisional when the checked-in README says so; do not silently promote it to a stable release reference. The npm package associated with this repository is `@alexandrepedrosaai/quantum-meta-learning-syntax`; do not assume registry publication or package APIs without checking repository evidence.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
