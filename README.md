# TalentLens: Resume Screening & Job Recommendation System

NLP resume screening and job recommendation system that parses PDF/DOCX/TXT resumes and ranks candidates using TF-IDF, cosine similarity and a transparent, configurable score.
Built with Python, scikit-learn, NLTK and Streamlit, with fairness safeguards, 141 tests and an evaluation framework (P@K, R@K, MRR, nDCG).

![Ranking](docs/screenshots/ranking.png)

> All sample resumes and job descriptions are fictional. Scores are match scores, not hiring probabilities. A human recruiter makes the final decision.

## Run it

```bash
python3 -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
python -m pip install -r requirements-dev.txt
python -m streamlit run app.py       # opens http://localhost:8501 → click "Load samples"
```

## Other commands

```bash
pytest -q                                   # run the 141 tests
python evaluation/run_evaluation.py         # evaluation metrics → evaluation/results/
```

Requires Python 3.11 or newer (tested on 3.13). For details on the architecture, NLP pipeline, scoring, evaluation and limitations, see [docs/PROJECT_DETAILS.md](docs/PROJECT_DETAILS.md).
