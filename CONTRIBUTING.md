# Contributing to TinkerVerse

Contributions, bug reports, documentation improvements, and focused test additions are welcome across all `tinkerverse-dev` repositories.

## Engineering Principles

1. **Zero unvetted dependencies**: Projects rely on language standard libraries or official toolchains. Python ML and computer vision modules additionally use vetted scientific packages (`NumPy`, `scikit-learn`, `OpenCV`) declared explicitly in repository manifests. New external packages require explicit maintainer approval.
2. **Clean-room implementations**: Keep implementations independent, readable, and properly attributed via `LICENSE` and `NOTICE` files where specifications or reference algorithms apply.
3. **Reproducible checks**: Every change must keep the repository build and test suite green on `ubuntu-latest` CI.
4. **Minimal, surgical diffs**: Prefer small, focused pull requests over broad unrelated refactors.

## Running Tests Locally

Each repository documents its exact build and test commands in its `README.md`. Common conventions:

- **Python (`3.11+`)**: `pytest` or `python3 -m unittest`
- **Go (`1.24`)**: `gofmt -l .`, `go vet ./...`, `go test -count=1 -race ./...`
- **Rust**: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`
- **C / C++**: `make test` (sanitizers enabled where supported)
- **JavaScript (Node.js ESM)**: `npm test`
- **Java (21 LTS)**: `make clean all test`
- **Verilog HDL**: `verilator --lint-only` and `iverilog` testbenches via `make test`
- **Bare-metal OS kernels**: `make test` with QEMU

## Pull Request Workflow

1. Fork the target repository and create a descriptive feature branch from `main`.
2. Add or update unit tests covering the behavior change.
3. Verify formatting, linting, and tests pass locally.
4. Open a pull request against `main` using the PR template and ensure GitHub Actions CI passes.
