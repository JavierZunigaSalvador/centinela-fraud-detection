# Centinela · Detección de fraude con tarjeta de punta a punta (MLOps)

[![ci](https://github.com/JavierZunigaSalvador/centinela-fraud-detection/actions/workflows/ci.yml/badge.svg)](https://github.com/JavierZunigaSalvador/centinela-fraud-detection/actions/workflows/ci.yml)
[![Licencia: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

*English version: [README.md](README.md)*

Centinela puntúa cada transacción con tarjeta **en el momento de la autorización** y decide si **aprobarla**,
**verificarla** con el cliente o **retenerla** para un analista, en reemplazo de las reglas fijas de un banco (monto
alto, compra nocturna, comercio lejano). Cubre todo el ciclo de vida: pipeline de datos, experimentación, registro de
modelos, API de inferencia online, CI/CD, simulación de producción con monitoreo y alertas de deriva, reentrenamiento
con aprobación humana, rollback y tablero.

## Resultados clave

- **Pérdida neta −93 % frente a las reglas fijas** en los 24 lotes semanales etiquetados de una simulación de producción
  de 26 lotes (USD 33.340 frente a USD 473.566).
- **AUC-PR de 0,9655 en la prueba hold-out**, con un recall del 97,4 % y el 0,287 % de las compras legítimas alertadas.
- **338.152 predicciones servidas por la API**, con latencia p95 ≤ 17 ms y 0 errores.

🎥 **Video de la demostración:** https://youtu.be/qiJWg3I9YaM ·
📄 [Documento técnico](proyecto_final/docs/PSet4_memo_Zuniga_Salvador.pdf) ·
📊 [Presentación ejecutiva](proyecto_final/docs/PSet4_presentacion_Zuniga_Salvador.pdf)

## Arquitectura

![Arquitectura](proyecto_final/docs/arquitectura.png)

**Kaggle → Kestra → Snowflake RAW → dbt (BRONZE → SILVER → GOLD, star schema) → Spark (One Big Table) → experimentación
→ Model Registry de MLflow → FastAPI (online) → simulación de producción → monitoreo y alertas → reentrenamiento con
aprobación humana → rollback.** Todo se levanta con un solo `docker compose up -d` (Kestra, Spark, MLflow, API y tablero).

- **Ingesta (Kestra):** una sola ejecución encadena la carga a RAW (idempotente por día, con reintentos y backfill) →
  `dbt build` (67 tests) → la OBT en Spark → la validación en SQL de las ventanas de comportamiento.
- **Variables sin fuga de información:** monto relativo al historial del cliente, transacciones y gasto en la última hora
  y en las últimas 24 h, tiempo desde la transacción anterior, distancia haversine, edad, hora y categoría. Todas se
  calculan solo con el pasado.
- **Servicio:** la API resuelve `models:/centinela-modelo@champion` cada 30 s, así que promover o revertir un modelo no
  reconstruye la imagen. Si el modelo no carga (o se enciende el interruptor), responde con las reglas fijas.

## Resultados

Todas las cifras salen de ejecuciones reales; la evidencia está en `proyecto_final/docs/`
([resumen de cifras clave](proyecto_final/docs/resumen_cifras.md)).

| Qué | Resultado |
|---|---|
| Datos | 1.852.394 transacciones simuladas (Sparkov, ene-2019 a dic-2020), 0,521 % de fraude; partición temporal: entrenamiento de ene-2019 a jun-2020 y prueba de jul a dic de 2020 |
| Selección del modelo (CV temporal, AUC-PR) | **HistGradientBoosting 0,9612 ± 0,0163**; random forest 0,9406; MLP 0,9177; regresión logística regularizada 0,4960; reglas fijas 0,0123 |
| Prueba hold-out (jul a dic de 2020) | AUC-PR **0,9655**; recall del 97,4 % con el 0,287 % de las compras legítimas alertadas; pérdida neta de **USD 14.649 frente a USD 779.426 de las reglas fijas (−98,1 %)** |
| Umbrales de decisión | verificar desde 0,2400 (minimiza la pérdida neta = fraude no detectado + USD 5 por falsa alarma); retener desde 0,8493 (precisión del 90 % en las predicciones fuera de pliegue) |
| Simulación de producción | 26 lotes semanales y 338.152 predicciones por la API; latencia p50 ≈ 10 ms y p95 ≤ 17 ms; 0 errores |
| Detección de deriva | **0 alertas de severidad media o mayor en los lotes sin alterar**; la deriva de datos inducida se detectó por PSI (categoría de 0,28 a 0,33); la deriva conceptual inducida bajó la AUC-PR a 0,54–0,72 y disparó 3 reentrenamientos (2 promovidos con aprobación humana) |
| Resultado de negocio (lotes etiquetados 0 a 23) | pérdida neta de **USD 33.340**, frente a USD 473.566 de las reglas fijas (**−93,0 %**) y USD 870.612 sin modelo (−96,2 %) |
| Auditoría de equidad | el champion alerta las compras legítimas de mujeres 1,30 veces más que las de hombres (p = 0,003); el género no es una entrada del modelo. Queda documentado como hallazgo abierto |

## Stack tecnológico

Python 3.11 · Kestra 2.0 · Snowflake (autenticación por par de llaves) · dbt Core 1.11 · Apache Spark 3.5 · pandas ·
scikit-learn 1.5 · MLflow 2.17 (tracking y Model Registry) · FastAPI + Pydantic · Docker Compose · GitHub Actions +
GitHub Container Registry · Streamlit · pytest

## Estructura del repositorio

| Carpeta | Fase | Contenido |
|---|---|---|
| [`pset_2/`](pset_2/) | Pipeline de datos | Kaggle → Kestra → Snowflake RAW → dbt BRONZE / SILVER / GOLD (star schema) → OBT en Spark; diagnóstico de calidad de datos y evidencia en `docs/` |
| [`pset_3/`](pset_3/) | Experimentación | EDA, variables, `Pipeline` + `ColumnTransformer` sin fuga, líneas base (dummy y reglas fijas), 5 familias de modelos, tuning (≥ 30 configuraciones por modelo), selección y Model Registry de MLflow |
| [`proyecto_final/`](proyecto_final/) | Despliegue y MLOps | Proyecto autocontenido de punta a punta: compose único, ingesta corregida, API online con respaldo, pruebas y CI/CD, simulación de producción con deriva inducida, monitoreo, alertas, reentrenamiento con aprobación, rollback, tablero, evaluación de equidad y de negocio, notebooks 01 a 07 |

`proyecto_final/README.md` documenta cada fase y el orden completo para reproducirlo desde cero;
`proyecto_final/docs/cambios.md` registra cómo se atendieron las observaciones a las fases anteriores.

## Cómo levantarlo

**Inicio rápido (sin credenciales):** sirve el champion exportado y puntúa una transacción.

```bash
cd proyecto_final
docker build -t centinela-api api
docker run --rm -p 8000:8000 -v "$PWD/tests/fixtures:/fixtures:ro" \
  -e MODELO_URI=/fixtures/modelo_champion -e REGISTRO_SNOWFLAKE=false centinela-api
# en otra terminal
curl -s -X POST localhost:8000/predecir -H 'Content-Type: application/json' -d @docs/api/ejemplo_solicitud.json
```

**Pruebas:** `cd proyecto_final && pip install -r requirements.txt && python -m pytest -q tests`

**Stack completo** (requiere Docker, una cuenta de Snowflake y un token de la API de Kaggle):

```bash
cd proyecto_final
cp .env.example .env                       # completa tus valores (nunca subas .env)
# en Snowflake, como ACCOUNTADMIN: ejecuta snowflake/01_setup.sql con tu llave pública; la privada va en secrets/
bash scripts/generar_secretos_kestra.sh    # secretos de Kestra a partir de .env
docker build -t centinela-ingesta:2.0 kestra/ingesta && docker compose build dbt ml
docker compose up -d                       # Kestra :8080 · Spark :8081 · MLflow :5055 · API :8000 · tablero :8501
bash kestra/desplegar_flows.sh             # luego ejecuta el flujo "ingesta" en Kestra (2019-01-01 a 2020-12-31)
```

**Datos que no están en el repositorio:**
- El dataset crudo no se redistribuye. Kestra lo descarga con la API de Kaggle desde
  [`kartik2112/fraud-detection`](https://www.kaggle.com/datasets/kartik2112/fraud-detection) (CC0).
- El snapshot de la OBT con el que se entrenó el champion (`data/obt_snapshot.parquet`, 189 MB) se regenera después de
  la ingesta con `python src/datos.py`. Referencia: SHA-256 del archivo `9be410f73fb8c090e7647fc27559665c28431d29a0652548d16d8b932d9e9bce`
  y huella canónica de contenido `0af7a5e9487e73e25d0e9f57906dad38abf69a750fff32edc38b602a7f797a9b`
  (`python scripts/huella_obt.py parquet --ruta data/obt_snapshot.parquet`).
- El registro de MLflow vive en volúmenes de Docker; `pset_3` lo reconstruye (notebooks 03 a 05). La simulación de
  producción (`proyecto_final/README.md`, fase 4) regenera la tabla completa de predicciones; `docs/predicciones.csv` es
  una muestra trazable.

## Limitaciones

- **Datos simulados (Sparkov):** los patrones de fraude son los del generador (por ejemplo, ningún fraude supera USD 1.376
  en el entrenamiento y no hay fraudes después del 2020-12-22). Las cifras de negocio valen para estos datos, no para un banco real.
- **Deriva inducida:** las derivas se diseñaron para ser detectadas; una deriva real puede ser más gradual o mezclada.
  Después de dos reentrenamientos, el fraude camuflado se recupera solo en parte (AUC-PR de 0,75 a 0,79).
- **Equidad:** la mezcla de categorías no explica la brecha de falsas alarmas por género; su causa sigue abierta.
- **Infraestructura:** un solo nodo (Codespace de 4 núcleos y 16 GB), backend de MLflow en SQLite y alertas solo en el
  log de Kestra; usa una cuenta de prueba de Snowflake.
- Más detalle: [`proyecto_final/docs/limitaciones.md`](proyecto_final/docs/limitaciones.md).

Las entregas originales se desarrollaron en el repositorio del curso; los memos en PDF se conservan tal como se entregaron y pueden contener enlaces a él.

## Autor

**Javier Zúñiga Salvador** · [LinkedIn](https://www.linkedin.com/in/javierzunigas) · [GitHub](https://github.com/JavierZunigaSalvador)

Proyecto desarrollado en la materia Ciencia de Datos de la Maestría en Ciencia de Datos de la USFQ (2026).

Licencia [MIT](LICENSE).
