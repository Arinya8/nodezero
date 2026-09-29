NodeZero is an intelligent packaging recommendation engine designed to determine optimal food packaging materials based on regulatory compliance and physics barrier rules. The system features a modular Python backend that normalizes material properties, evaluates constraint groups, and scores viable packaging options. An interactive web dashboard and Vercel/Render deployment handlers provide an intuitive interface for exploring recommendations and audit trails.

- Dashboard: https://poshanpotli.vercel.app
- API: https://ml-private.onrender.com/api/health

## How it works

1. **Food profile.** Name, water %, fat %, moisture class, risk profile and packaging category, read from `backend/data/raw/food_ctegory/index.csv` (542 foods).
2. **Requirement bounds.** Each category carries an OTR range (cm³/m²/day) and a WVTR range (g/m²/day) from `backend/data/raw/packaging_materials/food_requirements.csv` (9 categories).
3. **Physics and formulation rules.** Thresholds live in `backend/configs/rule_config.yaml`:
   - `high_fat`: fat above 15 % requires OTR ≤ 10
   - `hygroscopic`: moisture above 10 % or water activity above 0.3 requires WVTR ≤ 1
   - `fresh_produce`: OTR between 10,000 and 100,000
   - `acidic_liquid`: pH at or below 4.5 with moisture above 60 %
   - `pan_masala`: prohibited and permitted material lists
   - `thickness`: minimum 50 µm, restricted formats
4. **Regulatory layer** (`backend/src/rule_engine/rules/regulatory.py`): recycled plastic and food-contact rules, rPET decontamination proof, IS 17088 compostability, migration test data, ink safety.
5. **Scoring and explanation.** Every material gets a verdict, a score and a written reason (`scoring.py`, `explain.py`); candidates can be clustered and cut to `top_k`.

## Repository layout

| Path | What it holds |
| --- | --- |
| `backend/src/rule_engine/` | Rule engine, rules (`physics.py`, `regulatory.py`), scoring, normalisation, explanation, and the JSON API in `app.py` |
| `backend/src/database/` | SQLite schema, models, repositories |
| `backend/src/preprocessing/` | Scripts that build the food risk profiles, category map and material data |
| `backend/data/raw/` | Source CSVs for foods and packaging materials |
| `backend/configs/rule_config.yaml` | Rule thresholds and category bounds |
| `backend/notebooks/` | EDA notebooks and a rule-engine demo |
| `backend/scripts/run_recommendation.py` | CLI that prints a data-quality report and a sample recommendation |
| `backend/tests/` | pytest suite for the engine, normalisation and rule groups |
| `frontend/` | Static dashboard: search a food, see its barrier fit, materials and reasoning |
| `render.yaml` | Render blueprint for the API service |
| `DEPLOYMENT.txt` | Deploy notes for Vercel (frontend) and Render (backend) |

## Run the API

```sh
cd backend
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python -m src.rule_engine.app          # PORT env var, 8000 by default
```

Endpoints:

| Method | Path | Returns |
| --- | --- | --- |
| GET | `/`, `/api`, `/api/health` | `{"ok": true, "service": "packaging-rule-engine", "database_exists": false}` |
| GET | `/api/foods` | every food profile and its category |
| GET | `/api/categories` | the packaging categories with their OTR/WVTR bounds |
| POST | `/api/recommend` | ranked materials for one food |

```sh
curl -X POST http://localhost:8000/api/recommend \
  -H 'Content-Type: application/json' \
  -d '{"food_code":"A001","top_k":3}'
```

The body takes `food_code`, or `manual_food` (`name`, `food_category`, `water_pct`, `fat_pct`) for a food that is not in the list, plus optional `materials`, `barrier_limits`, `context`, `top_k` and `use_clustering`.

## Build the SQLite database (optional)

The API reads the CSVs directly when they are present; the database is only needed for the CLI report.

```sh
cd backend
python database/init_db.py
python database/seed_db.py
python scripts/run_recommendation.py
```

## Tests

```sh
cd backend
pip install pytest
pytest
```

## Run the dashboard

```sh
cd frontend
python -m http.server 5173     # then open http://localhost:5173
```

`frontend/config.js` sets `window.API_BASE`; point it at the running API.

## Deploy

`render.yaml` defines the `poshanpotli-api` web service with `backend` as its root directory. `DEPLOYMENT.txt` walks through the Vercel project for the frontend and the Render service for the API, including the `frontend/config.js` step after the API is live.

Note: `*.md` is gitignored in this repository, so a new markdown file has to be added with `git add -f`.
