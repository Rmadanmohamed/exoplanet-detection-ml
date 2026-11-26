# Exoplanet Detection Machine Learning

## Overview and problem statement

Investigate binary classification of stellar light curves to identify candidate exoplanet transits and provide a notebook-based visualization prototype.

## Technology stack and prerequisites

Python 3 and a notebook runtime are required (exact version unspecified). [requirements.txt](requirements.txt) declares gradio, keras, lightgbm, matplotlib, numpy, pandas, scikit-learn, seaborn, tensorflow; all versions are unpinned. Additional packages used in notebook sections: imbalanced-learn. Local Jupyter must be installed separately. A GPU may accelerate neural network experiments but is not a confirmed requirement.

## Project structure

- [exoplanet-detection-ml.ipynb](notebooks/exoplanet-detection-ml.ipynb) — notebook source.
- [exoplanet-light-curve-viewer.ipynb](notebooks/exoplanet-light-curve-viewer.ipynb) — notebook source.
- [requirements.txt](requirements.txt) — dependencies.
- [LICENSE](LICENSE) — repository license, separate from dataset rights.

## Dataset and preprocessing

External `exoTrain.csv` and `exoTest.csv` are loaded from `/content/drive/MyDrive/Project/`. Dataset origin and licensing are not verified. The notebook includes flux plotting, label conversion, outlier handling, scaling and random oversampling; the viewer loads an uploaded CSV.

## Models and workflow

Classical experiments use random forest, logistic regression, KNN and LightGBM, with five-fold grid search scored by recall. The CNN experiment uses Keras, Adam with a learning-rate schedule, binary cross-entropy, recall, early stopping, 30 epochs, batch size 64 and a 20% validation split. Predictions are thresholded at 0.5.

## Installation and execution

```bash
git clone https://github.com/Rmadanmohamed/exoplanet-detection-ml.git
cd exoplanet-detection-ml
python -m venv .venv
```

Activate with `source .venv/bin/activate` (Linux/macOS) or `.venv\Scripts\Activate.ps1` (Windows PowerShell).

```bash
python -m pip install -r requirements.txt
python -m pip install jupyter imbalanced-learn
jupyter notebook notebooks/exoplanet-detection-ml.ipynb
```

Alternatively, open the notebooks in Google Colab or the original Kaggle environment where applicable. For local execution, adjust environment-specific data paths in a local working copy. Exact compatible dependency versions and an end-to-end run have not been verified.

## Environment variables

No environment variables are required by the reviewed notebook sections. Dataset paths and model options are defined in cells.

## Usage, results and limitations

Run the detection notebook with both files, then inspect its confusion matrix, accuracy, precision, recall and F1 calculations. In the viewer notebook, the first `demo.launch()` starts a CSV plotting interface; later examples return static/generated images and should be run independently. No verified saved metrics or deployment. Class imbalance and possible overfitting require careful independent validation; classifications are not confirmed discoveries.

## Testing and validation

No automated test suite is included. Run relevant cells with the required data and inspect generated evaluation outputs. No training or tests were executed in this documentation audit.

## Screenshots and demo

No standalone screenshots or verified live demo are included. Generate relevant charts by running the notebooks.

## Author

**Ramadan Mohamed Hassan** — AI Engineer | AI Researcher | AI Automation | LLM & RAG Systems | Machine Learning

[Portfolio](https://ramadan-ai-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/ramadan-mohamed-89085a366/) · [GitHub](https://github.com/Rmadanmohamed) · [Email](mailto:ramadanmohameddd3@gmail.com)
