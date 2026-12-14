# qcircuit-sim

[![CI](https://github.com/Akonwar1/qcircuit-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/Akonwar1/qcircuit-sim/actions/workflows/ci.yml)

A quantum circuit simulator and optimizing compiler, built from scratch in Python.

**Status:** early development.

## Roadmap
- [ ] State-vector simulator (NumPy), validated against Qiskit
- [ ] GPU backend and scaling benchmarks
- [ ] Compiler passes: gate cancellation, rewriting to a native gate set, qubit routing
- [ ] Running compiled circuits on real IBM quantum hardware

## Development
```bash
uv sync          # create the environment and install dependencies
uv run pytest    # run the tests
```
