# Repository Guidelines

## Project Structure & Module Organization
The repository centers on six iterative Jupyter notebooks (`01_UNets.ipynb` through `06_Assessment.ipynb`). Keep the numeric prefix to preserve execution order. Place shared Python utilities in a `lib/` package (create it if missing) and import them from notebooks to reduce duplication. Large datasets and intermediate artifacts should live under an ignored `data/` or `outputs/` directory; never commit checkpoints or generated images.

## Environment & Tooling
Work with Python 3.10+ and CUDA-enabled PyTorch when available. Create an isolated environment via `python -m venv .venv` and activate it before working. Track dependencies in `requirements.txt`; update it whenever a new package is introduced.

## Build, Test, and Development Commands
Use `pip install -r requirements.txt` after activating the environment to sync dependencies. Execute notebooks headlessly with `jupyter nbconvert --execute 01_UNets.ipynb` to verify start-to-finish runs. For iterative exploration, launch `jupyter lab` from the repo root; keep kernels tied to `.venv`.

## Coding Style & Naming Conventions
Write helper modules following PEP 8 with 4-space indentation. Name notebooks with two-digit prefixes and Title_Cased topics (`07_NewTopic.ipynb`). When adding Python modules, use snake_case filenames and type-annotated functions. Format notebooks by running `nbqa black notebook.ipynb` to keep JSON diffs clean, and lint Python files with `ruff`.

## Testing Guidelines
Mirror reusable logic into `tests/` using `pytest`; prefer fixture-based tests for diffusion pipelines. Validate notebooks with `pytest --nbmake notebooks/` or the specific file before pushing. Target at least smoke coverage for every notebook cell that launches a training loop; mock GPU-heavy sections when possible.

## Commit & Pull Request Guidelines
Adopt Conventional Commits (e.g., `feat: add classifier-free guidance notebook`). Ensure each commit executes the relevant notebooks or tests locally. Pull requests should link back to experiment tracking or issues, include a summary of output quality, and drop key images in the PR description for reviewers.

## Security & Data Handling
Exclude proprietary datasets and API keys from the repo; store credentials via environment variables referenced inside notebooks. Review generated artifacts for PII before sharing outputs or logs.
