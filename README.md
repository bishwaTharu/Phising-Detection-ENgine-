# Phishing Detection Engine using NLP and Machine Learning
**Capstone Project II — Group 12**

A working prototype that classifies websites as **phishing** or **legitimate**
using machine learning, built following the Week 1–6 plan in
`Weekly_Progress_Update_Group_12.docx`.

---

## 1. Dataset

- **Source:** UCI Machine Learning Repository — *Phishing Websites*
  (Mohammad, Thabtah & McCluskey), built from real PhishTank phishing reports
  and Alexa-ranked legitimate sites.
- **Size:** 2,456 real websites, 30 features + 1 label.
- **Features:** lexical (URL structure), host-based (domain age, DNS,
  SSL state), and page-based (anchors, forms, iframes, pop-ups) signals.
- **Class balance:** 55.5% phishing / 44.5% legitimate — mild imbalance,
  handled with stratified train/test splitting.
- File: `data/phishing_raw.csv` (original) → `data/phishing_clean.csv`
  (column names attached, target recoded to 1 = phishing, 0 = legitimate).

> Note on "NLP": the published dataset ships pre-extracted numeric features
> rather than raw page text, so the core classifier is trained on those
> structured features (this is standard practice for this well-known
> dataset — see `src/prepare_data.py`). The NLP angle is implemented in
> `src/demo_predict.py`, which parses a **raw URL string** with regex/text
> heuristics (shortening-service detection, subdomain counting, `@`/`//`
> anomalies, HTTPS-token spoofing, etc.) to turn free text into the same
> feature space the model expects — this is the "text-to-feature" pipeline
> you'd extend with real page-scraping/NLP in Weeks 7–10.

## 2. Project structure

```
project/
├── data/
│   ├── phishing_raw.csv          # original UCI-derived data (no header)
│   └── phishing_clean.csv        # cleaned, labeled version used by the pipeline
├── src/
│   ├── prepare_data.py           # Week 1-2: load + clean + label
│   ├── eda.py                    # Week 2: exploratory data analysis
│   ├── train_models.py           # Week 3-5: baselines, tuning, comparison
│   └── demo_predict.py           # Week 6: URL -> phishing/legitimate demo
├── outputs/
│   ├── figures/                  # all charts (class balance, ROC, importance...)
│   ├── models/best_model.joblib  # trained model + scaler, ready to load
│   ├── metrics_summary.csv       # all model scores
│   └── run_summary.json          # best model + tuned hyperparameters
└── README.md
```

## 3. How to run

```bash
pip install pandas scikit-learn matplotlib seaborn joblib requests

python src/prepare_data.py      # Week 1-2: clean the data
python src/eda.py               # Week 2: generate EDA charts
python src/train_models.py      # Week 3-5: train, tune, compare, save best model
python src/demo_predict.py "http://paypal-secure-login.verify-account.tk"
```

## 4. Results (Week 3–5)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Random Forest (tuned)** | **0.970** | 0.974 | **0.971** | **0.972** | 0.994 |
| Gradient Boosting (tuned) | 0.961 | **0.974** | 0.956 | 0.965 | **0.994** |
| Logistic Regression | 0.939 | 0.935 | 0.956 | 0.946 | 0.985 |
| Naive Bayes | 0.917 | 0.943 | 0.905 | 0.923 | 0.970 |

- **Best model:** selected automatically by ROC-AUC (currently Gradient
  Boosting, with Random Forest effectively tied — both ~0.994 AUC).
- **Strongest predictors:** SSL certificate state, anomalous anchor URLs,
  prefix/suffix in domain, and web traffic rank — consistent with what
  domain experts flag as classic phishing tells.
- **Hyperparameter tuning:** 5-fold cross-validated grid search on both
  ensemble models (`n_estimators`, `max_depth`, `learning_rate`,
  `min_samples_split`).

Figures saved to `outputs/figures/`:
`class_balance.png`, `correlation_heatmap.png`, `top_correlated_features.png`,
`confusion_matrix_*.png` (one per model), `roc_curves_all_models.png`,
`model_comparison.png`, `feature_importance.png`.

## 5. Demo (Week 6)

`src/demo_predict.py` takes a raw URL and returns a phishing/legitimate
verdict with a probability score. It layers three feature groups:

1. **Lexical** (always available offline): IP-address hosts, URL length,
   link-shortening services, `@` symbols, `//` redirects, prefix/suffix,
   subdomain depth, HTTPS-token spoofing.
2. **Page content** (best-effort live fetch via `requests`): mailto forms,
   pop-ups, iframes, mouse-over/right-click tricks — falls back to neutral
   values if the page can't be reached.
3. **Reputation** (domain age, DNS, traffic rank, page rank, Google index):
   currently neutral placeholders, since these need paid/rate-limited
   third-party APIs (WHOIS, Alexa/Tranco, OpenPageRank, Google Safe
   Browsing). **This is the natural Week 7–10 extension** — wiring in one
   or two of these APIs would meaningfully sharpen real-world accuracy,
   since the correlation analysis shows they're some of the strongest
   predictors.

## 6. Known limitations / next steps (for Weeks 7–10)

- Reputation features are the model's most powerful signals but aren't
  available without live API access — integrate at least one (e.g. a free
  WHOIS lookup for domain age) to make the demo realistic end-to-end.
- Dataset is a snapshot from ~2015; phishing tactics evolve, so a refresh
  with more recent PhishTank data (or the newer PhiUSIIL dataset, ~235k
  URLs) would strengthen generalisation claims in the final report.
- Could add a lightweight browser-extension or web front-end wrapping
  `demo_predict.py` for a more compelling final demo.
