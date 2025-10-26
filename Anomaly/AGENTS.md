# Repository Guidelines

## Project Structure & Module Organization
The repository currently consists of four Jupyter notebooks at the root, each documenting a distinct approach to network anomaly detection: GANs, GPU-accelerated XGBoost, autoencoders, and the capstone Final Assessment. Supporting datasets and serialized models are intentionally kept outside version control; store them under a local `data/` and `artifacts/` directory and reference with relative paths from the notebooks. Shared utilities such as `assessment.py` should live alongside the notebooks so they can be imported with a simple relative import.

## Build, Test, and Development Commands
Create an isolated environment before running the notebooks: `python -m venv .venv && source .venv/bin/activate`. Install the core dependencies used throughout the notebooks with `pip install numpy pandas scikit-learn tensorflow xgboost matplotlib tqdm`. Launch the notebooks via `jupyter lab` (preferred for multi-notebook workflows) or `jupyter notebook` from the repository root so relative paths resolve correctly. Use `jupyter nbconvert --execute <notebook.ipynb>` to run notebooks non-interactively when validating changes.

## Coding Style & Naming Conventions
Keep Python code in notebooks PEP 8 compliant: 4-space indentation, `snake_case` for variables and helper functions, and capitalized class names. Group related cells with Markdown headings so reviewers can locate preprocessing, model training, and evaluation quickly. Persist reusable logic into lightweight modules (e.g., `assessment.py`) instead of duplicating long cells.

## Testing Guidelines
Each notebook should end with evaluation cells that compute key metrics (ROC AUC, confusion matrices). Re-run these cells after any code or data update and record metric deltas in Markdown. When adding helper modules, accompany them with unit tests under a new `tests/` directory and run `pytest` before submitting. Validate that saved models in `artifacts/` can be reloaded and reproduce the documented metrics.

## Commit & Pull Request Guidelines
The repository ships without an existing git history, so adopt conventional commits (`feat:`, `fix:`, `docs:`) written in the imperative mood. PRs should summarize the modelling change, link supporting experiments, and include screenshots or tables of before/after metrics. Note any data dependencies and confirm you executed the notebook end-to-end using the commands above.
