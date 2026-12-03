# Nautilus — Deployment-ready version

Nautilus is an educational underwater-vehicle design and mission-simulation prototype with a React/Vite frontend and Flask API. Its calculations, assumptions, datasets, and serialized ML models are illustrative and have not been validated for real-world or safety-critical engineering.

## Free deployment architecture

- **Backend API:** Render Web Service, using the `backend/` directory as the Root Directory.
- **Frontend:** Netlify, using the included `netlify.toml` (base directory `frontend`).
- Deploy the backend first. Copy its public URL, then set `VITE_API_URL` in Netlify to that URL (no trailing slash), then deploy/redeploy the frontend.

## Backend — Render

- Root Directory: `backend`
- Build Command: `pip install -r requirements.txt`
- Start Command: `gunicorn app:app --workers 1 --threads 4 --timeout 180`
- Health Check Path: `/health`
- Runtime: Python 3.11

The model files `rf_model.pkl` and `gb_model.pkl` are loaded by `advisor_ml.py` relative to the backend working directory. Keep both files in `backend/`. `model.pkl` is also retained from the source project.

## Frontend — Netlify

The repository root contains `netlify.toml`. Netlify should detect it automatically. Set this environment variable in Site configuration → Environment variables:

- `VITE_API_URL` = the Render backend URL, for example `https://your-service.onrender.com` (replace with your actual URL).

Trigger a new deploy after setting/changing the variable.

## Local development

Backend (from `backend/`):

```bash
pip install -r requirements.txt
python app.py
```

Frontend (from `frontend/`):

```bash
npm ci
npm run dev
```

For local development, the frontend falls back to `http://127.0.0.1:5000` if `VITE_API_URL` is not set.

## Limitations

- Render free services may sleep when idle and have limited memory/CPU; model loading and optimization requests may be slow or exceed free-tier resources.
- The supplied model files record scikit-learn version 1.8.0; the deployment requirements pin scikit-learn 1.8.0 and compatible scientific Python dependencies. If model loading still fails, inspect the original training environment rather than retraining or replacing models blindly.
- The API currently allows cross-origin requests broadly. Add origin restrictions and request validation before treating this as a production service.
- Outputs are for demonstration/education only, not real-world engineering decisions.
