# AMR Predictor

Machine learning prediction of antibiotic resistance in *Klebsiella pneumoniae* from genome k-mer features, trained on lab-tested AMR phenotypes from BV-BRC.


## Setup

**Environment:** WSL2 (Ubuntu 24.04), Python 3.12.3.

The project is run from WSL because Windows Smart App Control blocks the compiled files in scikit-learn, shap and biopython.

Recreate the virtual environment from the pinned `requirements.txt`:

```bash
python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -r requirements.txt
```

Then activate it with `source .venv/bin/activate`.
