# AMR Predictor

Machine learning prediction of antibiotic resistance in *Klebsiella pneumoniae* from genome k-mer features, trained on lab-tested AMR phenotypes from BV-BRC.


## Setup

**Environment:** WSL2 (Ubuntu 24.04), Python 3.12.3.

The project is run from WSL because Windows Smart App Control blocks the compiled files in scikit-learn, shap and biopython.

There are two requirements files:

- `requirements.txt`: the full `pip freeze` with every package pinned, including transitive dependencies. Use it to reproduce the environment exactly.
- `requirements-core.txt`: only the ten direct dependencies, pinned. Use it when updating dependencies or installing on a different platform. pip then resolves the sub-dependencies itself.

This is a CPU-only project, so both files use `xgboost-cpu` rather than `xgboost`. The import name is still `import xgboost`, but the CPU build skips the ~200 MB NVIDIA NCCL (CUDA) dependency that the standard `xgboost` package pulls in on Linux. Don't install both packages into the same environment, because they overwrite each other's files.

Recreate the virtual environment from the pinned `requirements.txt` (or swap in `requirements-core.txt`):

```bash
python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -r requirements.txt
```

Then activate it with `source .venv/bin/activate`.
