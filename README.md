# 🛡️ Phishing Website Detection with ML + PSO-Optimized SVM

Detect phishing websites using classical machine learning models and a **Particle Swarm Optimization (PSO)**–tuned **RBF-SVM**.  
This repo focuses on **tabular phishing-website features** (UCI-style dataset) and compares multiple baselines against an optimized SVM.

---

## ✨ Highlights

- ✅ Clean, reproducible ML pipeline (train/test split, reports, confusion matrices)
- ✅ Multiple baseline classifiers (Decision Tree, KNN, Random Forest, Logistic Regression, MLP, SVM variants)
- ✅ **PSO-based hyperparameter optimization** for **RBF-SVM**
- ✅ Research-style report included (`Detect phishing attacks with artificial intelligence.pdf`)
- ✅ Easy to run in Jupyter / Colab-like environments

---

## 📌 Project Goal

Phishing is a social-engineering attack aiming to trick users into sharing sensitive data. This project builds **supervised classifiers** to detect phishing websites and explores **feature selection** and **optimization** to improve model quality and reduce training cost.

---

## 📂 Dataset

- Source: UCI-style phishing website dataset
- Size: **11,055** websites
- Labels: **phishing vs legitimate**
- Features: **30 extracted features** (mostly integer / binary)

> If you publish this repository, make sure you have the right to share the dataset publicly.  
> Otherwise, keep it under `data/` and exclude it via `.gitignore`.

---

## 🧠 Models

Baselines:
- Decision Tree (Gini/Entropy variants)
- KNN
- Random Forest
- Logistic Regression
- MLP (Neural Network)
- SVM (Poly / Linear / Sigmoid / RBF)

Optimized:
- **PSO_RBF_SVM**: RBF-SVM optimized using Particle Swarm Optimization (PSO)

---

## 🧪 How It Works (Pipeline)

1. **Load data** from CSV (or convert ARFF → CSV if needed)
2. **Split** into train/test
3. Train baseline models and compute:
   - Accuracy
   - Classification report (precision / recall / F1)
   - Confusion matrix
4. Run **PSO** to optimize RBF-SVM parameters
5. Compare results side-by-side in a score DataFrame

---

## 📦 Suggested Repository Structure

```text
.
├── notebooks/
│   └── phishing_fiale.ipynb
├── data/
│   └── Training Dataset.csv
├── reports/
│   └── Detect phishing attacks with artificial intelligence.pdf
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/Mac: source .venv/bin/activate

pip install -U pip
pip install -r requirements.txt
```

### `requirements.txt` (suggested)

```txt
pandas
numpy
scikit-learn
matplotlib
seaborn
```

---

## ▶️ Usage

1) Open the notebook:

- `notebooks/phishing_fiale.ipynb`

2) Update file paths if needed  
If the notebook has hardcoded local paths (e.g., `D:/project/...`), replace them with your local structure (recommended: `data/Training Dataset.csv`).

3) Run all cells to reproduce:
- Baseline model training + evaluation
- PSO-optimized RBF-SVM training
- Score comparison plots

---

## 📊 Results

The notebook prints metrics and plots confusion matrices for each model, then builds a comparison table (`score_df`) for baseline vs PSO-optimized RBF-SVM.

> Tip: If you want a cleaner “results section” in the README, export the final `score_df` to a CSV and add a small table here.

---

## 🔒 Notes for Production Use

This repo is a research / educational implementation. For a production-grade detector, consider:
- Robust data validation + feature extraction pipeline
- Model versioning (MLflow / DVC)
- Calibration, threshold tuning, and drift monitoring
- Serving (FastAPI) + CI/CD

---

## 📜 License

Choose one:
- MIT (recommended for open source)
- Apache-2.0
- Proprietary

---

## 📬 Contact

**Pouria Shirali**  
Backend (Python/Django/DRF) & Flutter Developer  
- LinkedIn: https://linkedin.com/in/pouriashiralipour  
- Instagram: https://instagram.com/pouria.shirali
