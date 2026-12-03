<div align="center">

# 🌊 Nautilus

**An interactive 3D simulator for underwater-vehicle design. You tune a design, then a physics engine, a multi-objective optimiser and ML advisors tell you how it performs and how to improve it.**

![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-R3F-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?style=flat-square&logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pymoo](https://img.shields.io/badge/pymoo-NSGA--II-2E7D32?style=flat-square)

### [🌐 Live demo](https://nautilus-v.netlify.app) · [Quick start](#-quick-start) · [Modules](#-simulation-modules) · [API](#-api)

</div>

---

## 💡 What it is

Designing an underwater vehicle means trading off **range, speed, stealth and depth** against each other. Nautilus makes those trade-offs visible. It has two modes:

| 🛠️ **Design Mode** | 🧭 **Advisor Mode** |
|---|---|
| Set diameter, length, speed, hull material (steel / titanium / composite), propulsion and coating, and see a live **3D model**, sonar view and performance metrics update. | Describe the mission (type, range, stealth, depth) and get a **recommended design**, alternative options, trade-off explanations and a risk analysis. |

## ✨ Features

- 🧊 **3D vehicle scene** built with React Three Fiber
- 📡 **Sonar panel** and **metrics dashboard** with Plotly charts
- ⚛️ **Physics engine** covering drag, hydrodynamics, cavitation, structure, energy and acoustic/magnetic/thermal signatures
- 🧬 **Multi-objective optimisation** with **NSGA-II** (pymoo, population 150) to find Pareto-optimal designs
- 🎲 **Monte Carlo risk analysis** (500 randomised runs per design)
- 🤖 **ML advisor**: Random Forest and Gradient Boosting surrogate models that predict good designs straight from mission requirements
- 💬 **Explainable recommendations**: a reasoning layer explains *why* a design was suggested
- ✨ Glassmorphism UI with Framer Motion animations

## 🚀 Quick start

**Prerequisites:** Python 3.10+ (3.11 recommended), Node.js 20+ and Git.

```bash
git clone https://github.com/vijayadi090405/nautilus.git
cd nautilus
```

**Terminal 1: backend**

```bash
cd backend
python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
python app.py                  # → http://127.0.0.1:5000
```

> [!IMPORTANT]
> Run `python app.py` **from inside `backend/`**, because the ML models (`rf_model.pkl`, `gb_model.pkl`) are loaded by relative path.

**Terminal 2: frontend**

```bash
cd frontend
npm install
npm run dev                    # → http://localhost:5173
```

The frontend calls `http://127.0.0.1:5000` by default. To point it elsewhere, create `frontend/.env.local`:

```env
VITE_API_URL=https://your-backend.example.com
```

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Frontend [React + Vite]
      L[Landing] --> D[Design Mode]
      L --> A[Advisor Mode]
      D --> T[3D Scene · Sonar · Metrics]
    end
    Frontend -- Axios --> API[Flask API]
    API --> P[Physics modules]
    API --> O[NSGA-II optimiser]
    API --> M[Monte Carlo risk]
    API --> ML[RF + GB surrogate models]
```

## 🔬 Simulation modules

| Module | What it models |
|---|---|
| `physics.py` · `hull.py` | Drag force and hydrodynamic report |
| `cavitation.py` | Cavitation onset vs. speed and depth |
| `structure.py` · `materials.py` | Hull stress and material properties |
| `energy.py` · `environment.py` | Energy budget, range and operating environment |
| `acoustics.py` · `sonar.py` · `signatures.py` | Acoustic, magnetic and thermal signatures; sonar detection |
| `mission_simulator.py` · `mission_profiles.py` | End-to-end mission runs |
| `optimizer.py` · `nsga_optimizer.py` | Single- and multi-objective design optimisation |
| `monte_carlo.py` | Risk and uncertainty analysis |
| `advisor*.py` · `explainer.py` · `tradeoff.py` | Recommendations, reasoning and trade-off explanations |
| `train_model.py` | Retrains the surrogate models |

**About the ML models:** `train_model.py` combines 5 reference designs (`naval_dataset.csv`) with **300 optimiser-generated designs** to train surrogate models. The advisor can then suggest a design instantly instead of running the full optimiser every time.

## 🛰️ API

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/simulate` | Full physics report for a design |
| `POST` | `/advisor` | Recommended design for mission requirements |
| `POST` | `/mission` | Run a mission simulation |
| `POST` | `/optimize` | NSGA-II design optimisation |
| `POST` | `/risk-analysis` | Monte Carlo risk analysis |

## 📁 Project structure

```text
nautilus/
├── backend/
│   ├── app.py               # Flask API
│   ├── *.py                 # physics, optimisation, advisor modules
│   ├── rf_model.pkl · gb_model.pkl
│   ├── naval_dataset.csv
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── pages/           # Landing, DesignMode, AdvisorMode
    │   ├── components/      # 3D scene, SonarPanel, MetricsPanel
    │   └── api.js           # API base URL
    └── package.json
```

## ☁️ Deploy your own

| | Backend → **Render** | Frontend → **Netlify** |
|---|---|---|
| Root / base dir | `backend` | `frontend` |
| Build | `pip install -r requirements.txt` | `npm ci && npm run build` |
| Start / publish | `gunicorn app:app --workers 1 --threads 4 --timeout 180` | `dist` |
| Env vars | – | `VITE_API_URL=https://<your-render-app>.onrender.com` |

## ⚠️ Disclaimer

Nautilus is an **educational** project. The physics models are simplified and haven't been validated against real engineering data, so treat the outputs as illustrative.

## 🗺️ Roadmap

- [ ] Document the equations, units and assumptions behind each module
- [ ] API tests for edge-case inputs
- [ ] Larger reference dataset and reported model accuracy
