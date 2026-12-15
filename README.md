# Qamomile-National-Quantum-Fest-2026

This repository contains the materials for the Qamomile lecture at [National Quantum Fest 2026](https://nationalquantumfest.com/).

Visit the [lecture website](https://jij-inc.github.io/Qamomile-National-Quantum-Fest-2026/) for the date, the agenda and the materials.

> **Version note:** This lecture is based on **Qamomile v0.17.0**. Qamomile is under active development, and future releases may introduce breaking changes that require updates to the code in this lecture.

## Local Setup

Use Python 3.11 or later and [uv](https://docs.astral.sh/uv/getting-started/installation/) to install the dependencies for both the notebook and the website.

```bash
git clone https://github.com/Jij-Inc/Qamomile-National-Quantum-Fest-2026.git
cd Qamomile-National-Quantum-Fest-2026
uv sync --locked
```

## Notebook

Open the [graph-partition notebook](docs/graph_partition_qaoa.ipynb) in your browser to explore the lecture example, optional experiments and saved results.

```bash
uv run --locked jupyter notebook docs/graph_partition_qaoa.ipynb
```

After `uv sync --locked`, you can skip the first `%pip install` cell. If you downloaded only the notebook, run that cell once before running the examples.

## Build the Website Locally

Run these commands from the repository root after the [local setup](#local-setup).

```bash
cd docs
uv run --locked jupyter book build --html
```

The website is written to `docs/_build/html/`.

## References

- [Qamomile GitHub repository](https://github.com/Jij-Inc/Qamomile)
- [Qamomile documentation](https://jij-inc-qamomile.readthedocs-hosted.com/latest/en/)
