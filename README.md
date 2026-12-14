# Qamomile-National-Quantum-Fest-2026

This repository contains the materials for the Qamomile lecture at [National Quantum Fest 2026](https://nationalquantumfest.com/).

Visit the [lecture website](https://jij-inc.github.io/Qamomile-National-Quantum-Fest-2026/) for the date, the agenda and the materials.

> **Version note:** This lecture is based on **Qamomile v0.17.0**. Qamomile is under active development, and future releases may introduce breaking changes that require updates to the code in this lecture.

## Notebook

The [graph-partition notebook](docs/graph_partition_qaoa.ipynb) contains the lecture example and optional experiments, with saved results. It uses Qamomile 0.17.0. Run the installation cell in your own environment before running the examples.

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
