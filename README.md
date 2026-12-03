# Centinela · End-to-end credit card fraud detection (MLOps)

[![ci](https://github.com/JavierZunigaSalvador/centinela-fraud-detection/actions/workflows/ci.yml/badge.svg)](https://github.com/JavierZunigaSalvador/centinela-fraud-detection/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

*Versión en español: [README.es.md](README.es.md)*

Centinela scores every card transaction **at authorization time** and decides whether to **approve**, **verify** with
the customer, or **hold** it for an analyst, replacing a bank's fixed rules (high amount, night-time purchase, distant
merchant). It covers the whole lifecycle: data pipeline, experimentation, model registry, an online inference API,
CI/CD, production simulation with monitoring and drift alerts, human-approved retraining, rollback, and a dashboard.

## Key results

- **Net loss −93 % vs. the fixed rules** over the 24 labeled weekly batches of a 26-batch production simulation
  (USD 33,340 vs USD 473,566).
- **Hold-out AUC-PR 0.9655** with 97.4 % recall and 0.287 % of legitimate purchases flagged.
- **338,152 predictions served by the API** with p95 latency ≤ 17 ms and 0 errors.

🎥 **Demo video:** https://youtu.be/qiJWg3I9YaM ·
📄 [Technical memo (Spanish)](proyecto_final/docs/PSet4_memo_Zuniga_Salvador.pdf) ·
📊 [Executive presentation (Spanish)](proyecto_final/docs/PSet4_presentacion_Zuniga_Salvador.pdf)

## Architecture

![Architecture](proyecto_final/docs/arquitectura.png)

**Kaggle → Kestra → Snowflake RAW → dbt (BRONZE → SILVER → GOLD star schema) → Spark (One Big Table) → experimentation
→ MLflow Model Registry → FastAPI (online) → production simulation → monitoring and alerts → retraining with human
approval → rollback.** Everything runs with a single `docker compose up -d` (Kestra, Spark, MLflow, API, dashboard).

- **Ingestion (Kestra):** one execution chains load to RAW (idempotent per day, retries, backfill) → `dbt build`
  (67 tests) → Spark OBT → SQL validation of the behavioral windows.
- **Features without leakage:** amount relative to the customer's history, transactions and spend in the last hour and
  24 h, time since the previous transaction, haversine distance, age, hour and category — all computed only from the past.
- **Serving:** the API resolves `models:/centinela-modelo@champion` every 30 s, so promoting or rolling back a model
  never rebuilds the image. If the model cannot be loaded (or a kill switch is turned on) it falls back to the fixed rules.

## Results

All figures come from real runs; the files under `proyecto_final/docs/` hold the evidence
([summary of key figures](proyecto_final/docs/resumen_cifras.md)).

| What | Result |
|---|---|
| Data | 1,852,394 simulated transactions (Sparkov, Jan 2019 – Dec 2020), 0.521 % fraud; temporal split: train Jan 2019 – Jun 2020, test Jul – Dec 2020 |
| Model selection (temporal CV, AUC-PR) | **HistGradientBoosting 0.9612 ± 0.0163**; random forest 0.9406; MLP 0.9177; regularized logistic regression 0.4960; fixed rules 0.0123 |
| Hold-out test (Jul – Dec 2020) | AUC-PR **0.9655**; recall 97.4 % with 0.287 % of legitimate purchases flagged; net loss **USD 14,649 vs USD 779,426 for the fixed rules (−98.1 %)** |
| Decision thresholds | verify ≥ 0.2400 (minimizes net loss = undetected fraud + USD 5 per false alarm); hold ≥ 0.8493 (90 % precision on out-of-fold predictions) |
| Production simulation | 26 weekly batches, 338,152 predictions through the API; latency p50 ≈ 10 ms, p95 ≤ 17 ms; 0 errors |
| Drift detection | **0 medium-or-higher alerts on the unaltered batches**; induced data drift detected by PSI (category 0.28 – 0.33); induced concept drift dropped AUC-PR to 0.54 – 0.72 and triggered 3 retrainings (2 promoted after human approval) |
| Business result (labeled batches 0 – 23) | net loss **USD 33,340** vs USD 473,566 for the fixed rules (**−93.0 %**) and USD 870,612 with no model (−96.2 %) |
| Fairness audit | the champion flags legitimate purchases by women 1.30× more often than by men (p = 0.003); gender is not a model input. Documented as an open finding |

## Tech stack

Python 3.11 · Kestra 2.0 · Snowflake (key-pair auth) · dbt Core 1.11 · Apache Spark 3.5 · pandas · scikit-learn 1.5 ·
MLflow 2.17 (tracking + Model Registry) · FastAPI + Pydantic · Docker Compose · GitHub Actions + GitHub Container
Registry · Streamlit · pytest

## Repository structure

| Folder | Phase | Contents |
|---|---|---|
| [`pset_2/`](pset_2/) | Data pipeline | Kaggle → Kestra → Snowflake RAW → dbt BRONZE / SILVER / GOLD (star schema) → Spark OBT; data-quality diagnosis and evidence in `docs/` |
| [`pset_3/`](pset_3/) | Experimentation | EDA, features, leakage-free `Pipeline` + `ColumnTransformer`, baselines (dummy and fixed rules), 5 model families, tuning (≥ 30 configurations per model), selection and MLflow Model Registry |
| [`proyecto_final/`](proyecto_final/) | Deployment and MLOps | Self-contained end-to-end project: single compose, corrected ingestion, online API with fallback, tests and CI/CD, production simulation with induced drift, monitoring, alerts, retraining with approval, rollback, dashboard, fairness and business evaluation, notebooks 01 – 07 |

`proyecto_final/README.md` (Spanish) documents every phase and the full from-scratch order;
`proyecto_final/docs/cambios.md` lists how the reviewer's feedback on earlier phases was addressed.

## Getting started

**Quick start (no credentials):** serve the exported champion and score a transaction.

```bash
cd proyecto_final
docker build -t centinela-api api
docker run --rm -p 8000:8000 -v "$PWD/tests/fixtures:/fixtures:ro" \
  -e MODELO_URI=/fixtures/modelo_champion -e REGISTRO_SNOWFLAKE=false centinela-api
# in another terminal
curl -s -X POST localhost:8000/predecir -H 'Content-Type: application/json' -d @docs/api/ejemplo_solicitud.json
```

**Tests:** `cd proyecto_final && pip install -r requirements.txt && python -m pytest -q tests`

**Full stack** (needs Docker, a Snowflake account and a Kaggle API token):

```bash
cd proyecto_final
cp .env.example .env                       # fill in your values (never commit .env)
# in Snowflake, as ACCOUNTADMIN: run snowflake/01_setup.sql with your public key; private key in secrets/
bash scripts/generar_secretos_kestra.sh    # Kestra secrets from .env
docker build -t centinela-ingesta:2.0 kestra/ingesta && docker compose build dbt ml
docker compose up -d                       # Kestra :8080 · Spark :8081 · MLflow :5055 · API :8000 · dashboard :8501
bash kestra/desplegar_flows.sh             # then run the "ingesta" flow in Kestra (2019-01-01 to 2020-12-31)
```

**Data that is not in the repository:**
- The raw dataset is not redistributed. Kestra downloads it with the Kaggle API from
  [`kartik2112/fraud-detection`](https://www.kaggle.com/datasets/kartik2112/fraud-detection) (CC0).
- The OBT snapshot used to train the champion (`data/obt_snapshot.parquet`, 189 MB) is regenerated after the ingestion
  with `python src/datos.py`. Reference: file SHA-256 `9be410f73fb8c090e7647fc27559665c28431d29a0652548d16d8b932d9e9bce`
  and canonical content hash `0af7a5e9487e73e25d0e9f57906dad38abf69a750fff32edc38b602a7f797a9b`
  (`python scripts/huella_obt.py parquet --ruta data/obt_snapshot.parquet`).
- The MLflow registry lives in Docker volumes; `pset_3` rebuilds it (notebooks 03 – 05). The production simulation
  (`proyecto_final/README.md`, phase 4) regenerates the full prediction table; `docs/predicciones.csv` is a traceable sample.

## Limitations

- **Simulated data (Sparkov):** fraud patterns come from the generator (e.g., no fraud above USD 1,376 in training, no
  fraud after 2020-12-22). Business figures hold for this data, not for a real bank.
- **Induced drift:** the drifts were designed to be detected; real drift can be more gradual or mixed. After two
  retrainings the camouflaged fraud is only partly recovered (AUC-PR 0.75 – 0.79).
- **Fairness:** the gender gap in false alarms is not explained by the category mix; its root cause is still open.
- **Infrastructure:** single node (Codespace, 4 cores, 16 GB), SQLite backend for MLflow, alerts in the Kestra log only;
  runs on a Snowflake trial account.
- More detail: [`proyecto_final/docs/limitaciones.md`](proyecto_final/docs/limitaciones.md) (Spanish).

The original submissions were developed in the course repository; the PDF memos are kept as delivered and may contain links to it.

## Author

**Javier Zúñiga Salvador** · [LinkedIn](https://www.linkedin.com/in/javierzunigas) · [GitHub](https://github.com/JavierZunigaSalvador)

Project developed for the Data Science course of the Master's in Data Science at USFQ (2026).

Licensed under the [MIT License](LICENSE).
