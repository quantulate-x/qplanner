# Quantulate-X QPlanner

QPlanner is the execution-planning component of Quantulate-X.

It analyzes a QCI circuit, evaluates QSim backend capabilities against the caller's requested execution mode, and returns an explainable execution plan. It does not execute circuits or implement simulation backends.

## Responsibilities

- Build a reusable, read-only circuit profile from validated QCI.
- Support explicit backend selection and deterministic automatic selection as separate policies.
- Filter candidates using QSim's side-effect-free request compatibility API (a required QSim prerequisite that is not implemented yet).
- Preserve the caller's execution request without changing mode, shot count, output shape, seed, or exactness.
- Explain the selected backend and rejected candidates with stable reason codes.

## Non-responsibilities

QPlanner does not own circuit semantics, execution, gate implementations, optimization, shrinking, proof checking, GPU kernels, job scheduling, CLI interaction, report formatting, or benchmark harnesses.

## Dependencies

- QCI: canonical circuit model and validation.
- QSim: backend identities, execution modes, capability declarations, and request preflight.

QSim must not depend on QPlanner. QPlanner returns a plan; the caller dispatches that plan through QSim.

## Initial scope

The first planner is deterministic and capability-based. It does not predict runtime or memory, reserve resources, or choose approximate execution. Resource-aware ranking is deferred until QSim exposes comparable resource descriptors and Benchmarks provides calibration data.

See the [QPlanner specification](https://github.com/quantulate-x/docs/blob/main/specifications/qplanner.md) for the normative contract.

**Implementation status:** Initial Rust planner is implemented with QCI circuit profiling, explicit backend selection, deterministic built-in automatic selection, request-level preflight, and rejection explanations. CI is configured; verify the latest workflow result before treating the implementation as complete.
