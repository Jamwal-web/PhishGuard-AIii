# PhishGuard AI — Intelligent Phishing URL Detection System

Academic AI/ML MDC project with a Next.js dashboard and a separately hosted Python ML inference API. It trains real scikit-learn classifiers on a labeled URL dataset; predictions are never randomly generated or hardcoded.

## Architecture
- `web/`: Next.js 14, React, TypeScript, Tailwind, Framer Motion, Lucide, Recharts dashboard and API proxy.
- `ml-service/`: FastAPI URL feature extractor, training pipeline, model comparison/evaluation, persisted pipeline and inference.
- `ml-service/data/urls.csv`: user-supplied dataset (`url,label`, where label is 0=legitimate, 1=phishing). Do not commit large or license-restricted datasets.
- Scan history: browser local storage in the demo web client; for production multi-user history, connect a managed database (Supabase/Postgres) and add authentication.
- Deployment: Vercel for Next.js; Render/Railway/Fly.io or another Python ASGI host for FastAPI. Vercel does not run a persistent Flask server.

## Run locally
### 1. Train and run ML service
```bash
cd ml-service
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
# Obtain a properly licensed labeled phishing URL dataset and place as data/urls.csv
python train.py --data data/urls.csv
uvicorn app:app --host 0.0.0.0 --port 8000
```
Without a dataset, `/health` works but `/predict` returns a clear model-not-trained error. This avoids fabricated performance figures.

### 2. Run web dashboard
```bash
cd web
npm install
cp .env.example .env.local
# Set ML_API_URL=http://localhost:8000
npm run dev
```
Open http://localhost:3000.

## Dataset
Use a reputable publicly available labeled URL dataset (for example, a Kaggle phishing URL dataset or a UCI/academic dataset) only after checking its license, label convention, and citation. Convert it to CSV columns `url,label`; labels must be `0` legitimate and `1` phishing. Keep a source/attribution note in `ml-service/data/DATASET_README.md`. Never use active malicious links for demos; sample library uses reserved `.example` domains and benign public URLs.

## Training & evaluation
- Deduplicates and validates rows, stratified train/test split, training-only preprocessing.
- Compares Logistic Regression, Decision Tree, Random Forest, Gradient Boosting using accuracy, precision, recall, F1, ROC-AUC and confusion matrix.
- Selects the winner by validation F1, then evaluates it on a held-out test set.
- Stores the fitted pipeline and report in `artifacts/`.
- URL-level probability is a model estimate, not certainty or a verified threat verdict. Model metrics are dataset-specific and not equivalent to probability for one URL.

## Deploy
1. Deploy `ml-service` to a Python ASGI host. Set `MODEL_PATH` if needed and ensure the trained `artifacts/model.joblib` is available in the service image/storage.
2. Set its allowed origins (`CORS_ORIGINS`) to your Vercel site.
3. Deploy `web` to Vercel, set `ML_API_URL` to the HTTPS inference service URL.
4. Add the environment variable in Vercel Project Settings → Environment Variables, redeploy.
5. Do not expose credentials or put secrets in `NEXT_PUBLIC_*`.

## GitHub
```bash
git init
git add .
git commit -m "Initial PhishGuard AI project"
gh repo create phishguard-ai --public --source=. --remote=origin --push
```
The GitHub CLI command requires your own authenticated GitHub account. This package is generated here; it has not been pushed to GitHub or deployed to Vercel.
