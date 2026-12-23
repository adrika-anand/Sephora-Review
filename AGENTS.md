# Sephora Review Intelligence — AI contributor instructions

## Goal
Build a five-hour MVP for skincare review intelligence with Python, scikit-learn, VADER and Streamlit. Start with one category (preferably moisturizers) and a reproducible sample of up to 30,000 reviews.

## Workflow
1. Inspect the actual dataset schema and implement preprocessing in src/preprocess.py.
2. Explore data in notebooks/01_eda.ipynb.
3. Train and evaluate recommendation prediction in src/train_model.py.
4. Implement review sentiment in src/sentiment.py and aspect-level heuristics in src/aspect_analysis.py.
5. Aggregate complaints, hidden complaints, skin-type segments and evidence in src/insights.py.
6. Build app.py and test in tests/. Record measured results in reports/.

## Rules
- Implement only the assigned phase; inspect existing files before editing.
- Use simple modular Python; avoid unnecessary dependencies and paid APIs.
- Keep raw data, credentials and generated model binaries out of Git.
- Validate joins on product_id, preserve negation and punctuation for VADER, and deduplicate before splitting.
- Use review_text only for recommendation prediction; target is is_recommended. Exclude rating and other target-revealing fields. Fit TF-IDF on training data only. Use a fixed random seed and compare to a majority-class baseline; report macro F1 and per-class metrics.
- Recommendation prediction is not sentiment classification. Evaluate aspect and complaint heuristics separately with manually labelled examples, including mixed sentiment and negation.
- Hidden complaints are negative aspect mentions in 4- or 5-star reviews. Count unique reviews, use explicit denominators, and show sample sizes; avoid ranking products with fewer than 50 reviews by default.
- Do not present review associations as medical or causal conclusions. Never fabricate metrics, reviews or results.
- Smoke-test on 1,000 reviews before scaling. Preserve working features and report changed files, commands, actual test results and limitations.
- Codex implements; ChatGPT mentors; Claude reviews; Gemini independently checks results. The project owner approves scope changes.

## Acceptance criteria
Working Streamlit dashboard, reproducible preprocessing, evaluated recommendation model, manually audited aspect/complaint extraction, evidence-backed insights and updated README. All starter placeholders must be implemented before claiming completion.
