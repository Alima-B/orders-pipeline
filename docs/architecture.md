# Architecture

```mermaid
flowchart LR
  C[Clients] -->|POST /orders| A[API]
  A -->|Commandes valides| S[(Stockage en mémoire)]
  A -->|Journaux JSON| L[Logs]
  %% TP1 : ajoutez 2 lignes : le stockage des commandes valides et les journaux JSON.
```


# Exploitation
<!-- TP1 : démarrer l'API, vérifier sa santé, que faire si elle répond 503 (pipeline en pause). -->
```mermaid
flowchart TD
  Start[Démarrer l'API] --> Health[Vérifier la santé : GET /health]
  Health --> Check(Réponse /health)
  Check -->|status ok / paused false| Ready[API prête : POST /orders accepté]
  Check -->|Réponse 503 : pipeline en pause| Unpause[Désactiver la pause : POST /admin/pause/false]
  Unpause --> Health
```

# Traitement batch

Un job Spark applique aux commandes d'un fichier JSONL les mêmes règles métier que l'API
(`app/transform.py`). Il s'exécute sur un cluster Spark standalone décrit dans `docker-compose.yml`.

## Schéma du cluster

```mermaid
flowchart LR
  subgraph Client["Poste client"]
    Job["jobs/orders_batch.py"]
    Zip["build/orders_app.zip<br/>(règles métier)"]
    Data[("data/orders.jsonl")]
  end

  Driver["Driver<br/>spark-submit"]

  subgraph Cluster["Cluster Spark (docker compose)"]
    Master["spark-master<br/>:7077 / UI :8080"]
    subgraph Workers["Workers"]
      W1["spark-worker-1<br/>1 cœur, 1 Go"]
      W2["spark-worker-2<br/>1 cœur, 1 Go"]
    end
  end

  Job --> Driver
  Zip --> Driver
  Data --> Driver
  Driver -->|soumet l'application| Master
  Master -->|attribue les tâches| W1
  Master -->|attribue les tâches| W2
  W1 --> Driver
  W2 --> Driver
  Driver -->|ligne RESULT| Logs[Journaux]
```

- Le **driver** découpe le job en tâches, une par partition.
- Le **master** attribue les tâches aux workers.
- Les **workers** exécutent les tâches avec le code de `orders_app.zip`.
- Si un worker disparaît, ses tâches sont relancées sur l'autre : le résultat est identique,
  seulement plus lent. Le driver et le master ne sont pas protégés.

## Préparation

```bash
# Démarrage du cluster
docker compose up -d spark-master spark-worker-1 spark-worker-2

# Packager la logique métier et générer 200 000 commandes
mkdir -p build && python -m zipfile -c build/orders_app.zip app
python scripts/gen_batch.py --n 200000
```

## Commande de soumission

```bash
docker compose exec spark-master /opt/spark/bin/spark-submit \
  --master spark://spark-master:7077 \
  --py-files /build/orders_app.zip \
  /jobs/orders_batch.py --input /data/orders.jsonl --job-id tp2
```

| Élément | Rôle |
|---|---|
| `docker compose exec spark-master` | exécute la commande dans le conteneur du master |
| `--master` | adresse du cluster |
| `--py-files` | artefact distribué aux workers |
| `/build`, `/jobs`, `/data` | dossiers du poste, montés en volumes dans le conteneur |
| `--input` / `--job-id` | options du script : fichier JSONL et identifiant (nom d'application `orders-batch-tp2`) |

### Résultat attendu

Une ligne unique dans la sortie, à retrouver avec `| grep RESULT` :

```text
RESULT {"job_id": "tp2", "total": 200000, "valid": ~180000, "rejected": {...}, "amount_eur": ...}
```
