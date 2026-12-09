# Qamomile-National-Quantum-Fest-2026

This repository contains the materials for the Qamomile lecture at [National Quantum Fest 2026](https://nationalquantumfest.com/).

Visit the [lecture website](https://jij-inc.github.io/Qamomile-National-Quantum-Fest-2026/) for the date, the agenda and the materials.

> **Version note:** This lecture is based on **Qamomile v0.17.0**. Qamomile is under active development, and future releases may introduce breaking changes that require updates to the code in this lecture.

## Build the Website Locally

Use Python 3.11 or later and [uv](https://docs.astral.sh/uv/getting-started/installation/):

```bash
git clone https://github.com/Jij-Inc/Qamomile-National-Quantum-Fest-2026.git
cd Qamomile-National-Quantum-Fest-2026
uv sync --locked
cd docs
uv run jupyter book build --html
```

The website is written to `docs/_build/html/`.

## References

- [Qamomile GitHub repository](https://github.com/Jij-Inc/Qamomile)
- [Qamomile documentation](https://jij-inc-qamomile.readthedocs-hosted.com/latest/en/)
