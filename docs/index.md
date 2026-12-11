# orders-pipeline

<!-- TP1 : complétez chaque section à partir du code (app/main.py, app/transform.py) et de Swagger (/docs). -->

## Contrat de données
<!-- Tableau : champ, type, règle. Source : classes OrderIn et Item dans app/main.py -->

### `Item`

| Champ        | Type    | Valeur par défaut | Règles / Format                               |
|--------------|---------|-------------------|-----------------------------------------------|
| `sku`        | `str`   | Requis (`None`)   | Format attendu : `SKU-001`                    |
| `qty`        | `int`   | Requis (`None`)   | Entier strictement positif (`qty > 0`)        |
| `unit_price` | `float` | Requis (`None`)   | Nombre positif ou nul (`unit_price >= 0`)     |

### `OrderIn`

| Champ         | Type         | Valeur par défaut | Règles / Format                                                    |
|---------------|--------------|-------------------|--------------------------------------------------------------------|
| `order_id`    | `str`        | Requis (`None`)   | Format attendu : `ORD-1001`                                        |
| `customer_id` | `str`        | Requis (`None`)   | Format attendu : `CUST-42`                                         |
| `currency`    | `str`        | `"EUR"`           | Devise parmi `SUPPORTED_CURRENCIES` (`"EUR"`, `"USD"`, `"XOF"`)    |
| `items`       | `list[Item]` | Requis (`None`)   | Liste non vide d'objets `Item`                             |               


## Exemple de requête
<!-- Commande curl d'une commande valide. Source : Swagger, POST /orders, "Try it out" -->
```bash
curl -X 'POST' \
  '[https://symmetrical-spoon-pvx6pq5vgj5f764q-8000.app.github.dev/orders](https://symmetrical-spoon-pvx6pq5vgj5f764q-8000.app.github.dev/orders)' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "order_id": "ORD-1001",
  "customer_id": "CUST-42",
  "currency": "EUR",
  "items": [
    {
      "sku": "SKU-001",
      "qty": 2,
      "unit_price": 19.9
    }
  ]
}'
```

## Réponses
<!-- Codes 201, 422, 503 et leur signification. Source : fonction ingest() dans app/main.py -->

`201` : Requete accéptée  
`422` : Commande invalide rejetée : Contrat de données non respecté  
`503` : Pipeline en pause. Commande refusée

## Règles de rejet
<!-- Une ligne par règle. Source : fonction clean_order() dans app/transform.py -->

Règle 1 : une commande contient au moins une ligne  
Règle 2 : chaque ligne a une quantité positive et un prix positif ou nul  
Règle 3 : la devise doit faire partie des devises acceptées