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