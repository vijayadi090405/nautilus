<div align="center">

# Nautilus

**An interactive underwater-vehicle mission simulation and design decision-support prototype.**

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![Three.js](https://img.shields.io/badge/3D-Three.js-black?logo=threedotjs)

[Demo](#demo) · [Setup](#getting-started) · [Modules](#simulation-and-advisor-modules)

</div>

## Overview

Nautilus is a simulation-oriented application for exploring underwater-vehicle design choices and mission scenarios. It combines an interactive React interface with a Flask backend containing calculation modules, mission simulation, optimisation routines, risk analysis, and an AI/ML-assisted advisor.

Users can explore design inputs, compare candidate configurations, inspect simulated metrics, and review recommendations and trade-offs across mission cases.

> **Engineering disclaimer:** Nautilus is an educational decision-support prototype. Its formulas, assumptions, datasets, and model outputs have not been independently validated for real-world naval engineering, safety-critical design, or operational use. Treat outputs as illustrative until every relevant model is verified by qualified domain experts.

## Features

- Interactive design and advisor modes.
- Underwater-vehicle parameter exploration.
- Mission simulation endpoints.
- Design optimisation and alternative comparison.
- Monte Carlo-style risk analysis.
- Hydrodynamic, acoustic, sonar, structural, propulsion, energy, and signature-related calculation modules.
- AI/ML-assisted recommendations and explanatory reasoning.
- Interactive visual components for metrics, sonar, and 3D scene presentation.

## Technology stack

**Frontend:** React, Vite, React Router, Tailwind CSS, Three.js / React Three Fiber, Plotly, Framer Motion, Axios, Lucide React.

**Backend:** Python, Flask, Flask-CORS, NumPy, pandas, SciPy, scikit-learn.

**Model/data assets:** the backend archive includes serialized model files and a CSV dataset. Include only assets that are required by the application and that you have permission to redistribute; document their origin and licence.

## Demo

- **Live demo:** `<!-- Add frontend URL after deployment -->`
- **Walkthrough:** `<!-- Add video URL -->`
- **Screenshots:** add to `assets/screenshots/`.

## Architecture

```text
React + Vite frontend
        |
        | HTTP requests (Axios / fetch)
        v
Flask backend API
  ├── design calculations
  ├── mission simulation
  ├── optimisation
  ├── risk analysis
  └── advisor / ML reasoning
```

The frontend and backend are separate processes. Configure the API base URL and CORS policy appropriately when deploying them to different origins.

## Repository structure

```text
nautilus/
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   ├── advisor*.py
│   ├── mission_simulator.py
│   ├── optimizer.py
│   ├── physics.py
│   ├── sonar.py
│   ├── structure.py
│   ├── ...
│   ├── models/                 # only required, redistributable model assets
│   └── data/                   # documented, licensed sample data
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   └── src/
├── docs/
│   ├── assumptions-and-models.md
│   └── screenshots/
├── README.md
└── .gitignore
```

## Getting started

### Prerequisites

- Python 3.10+.
- Node.js and npm (use a current LTS release compatible with the Vite version in `frontend/package.json`).
- Git.

### 1. Clone the repository

```bash
git clone https://github.com/vijayadi090405/nautilus.git
cd nautilus
```

### 2. Start the backend

```bash
cd backend
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install and run:

```bash
pip install -r requirements.txt
python app.py
```

The supplied backend starts Flask in debug mode from `app.py`; change this to a production WSGI server and disable debug mode before any public deployment. The default local API is expected at `http://127.0.0.1:5000` unless the source is configured otherwise.

### 3. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). Keep the backend running in the first terminal.

### 4. Build the frontend

```bash
npm run build
```

## Simulation and advisor modules

The backend is organised into focused modules for physical/mission calculations, optimisation, acoustic and sonar analysis, structural checks, energy estimates, signature estimates, and advisor reasoning. The Flask API exposes routes for simulation, advisor recommendations, mission runs, optimisation, and risk analysis.

Document the assumptions and units for each model in `docs/assumptions-and-models.md`. If a model is trained or loaded from a serialized file, record the dataset source, training procedure, evaluation metrics, and model-file provenance.

## Validation status

Do not describe model outputs as accurate merely because the UI renders them. Before presenting this as an engineering tool, validate equations, units, boundary conditions, and representative cases against trusted references or independently computed benchmarks. Record the known limitations openly.

## Roadmap

- [ ] Add API tests for valid, invalid, and boundary inputs.
- [ ] Add frontend/backend environment configuration for deployment.
- [ ] Document formulas, assumptions, units, and sources.
- [ ] Add model evaluation metrics and dataset provenance.
- [ ] Validate calculations with domain-reviewed benchmark cases.
- [ ] Add demo screenshots and a narrated walkthrough.
