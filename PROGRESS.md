# Learning Progress

## Overall status

- Current day: Day 0
- Curriculum days completed: 0/100
- Curriculum progress: 0%
- Learning hours completed: Not recorded
- Current phase: Environment setup
- Understanding assessment: Not started

## Day 0 — Environment setup

- [x] Project structure created
- [x] Hardware configuration identified
- [x] Git installed and repository initialized
- [x] uv installed
- [x] Python 3.12.15 installed
- [x] Virtual environment created and verified
- [x] Project dependencies configured
- [x] Dependency lock file generated
- [x] PyTorch CPU execution verified
- [ ] All remaining dependencies verified
- [ ] VS Code interpreter configured
- [ ] Initial Git commit

## Architectural decisions

### ADR-001 — Native Windows development

Use native Windows instead of WSL2 for local development.

### ADR-002 — Python virtual environment

Use Python's built-in venv for environment creation and uv for dependency management.

### ADR-003 — CPU-first development

Implement and test small models locally. Evaluate cloud GPU requirements during later training and inference phases.

## Resolved blockers

Windows Application Control blocked the uv-generated Python launcher and PyTorch native DLL loading.

A Python-created virtual environment resolved the launcher issue. Disabling Smart App Control resolved the observed PyTorch execution issue, with an associated reduction in system security protection.

## Verified results

- Python: 3.12.15
- PyTorch: 2.15.0+cpu
- CUDA available: False
- Tensor creation: Successful

## Next learning topic

Day 1.1 — Scalars, vectors, matrices and tensors.