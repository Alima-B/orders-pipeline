# orders-pipeline (Beaumont Lorine)

<!-- TP1 : complétez chaque section en répondant à la question posée. -->

## 1. Objectif et responsable
<!-- Que fait ce pipeline, en une phrase ? Qui contacter en cas de problème ? -->
Ce pipeline expose une API FastAPI qui ingère, valide, nettoie et stock des commandes clients.  
En cas de problème contacter un administrateur.

## 2. Sources, destinations, fréquence
<!-- D'où viennent les données ? Où vont-elles ? À quel rythme ? -->
**Source :** requêtes HTTP `POST /orders` envoyées par les clients (format JSON).

**Destinations :**
  - Stockage en mémoire (`STORE` dans `app/main.py`).
  - Journaux d'événements au format JSON. 

**Fréquence :** traitement en temps réel (à chaque appel client)


## 3. Contrat de données et règles qualité
<!-- Quels champs sont attendus ? Pourquoi une commande est-elle rejetée ? Renvoyer vers docs/index.md -->

L'API attend une commande (`OrderIn`) contenant un `order_id`, un `customer_id`, une `currency` et une liste d'articles (`items`).  
Une commande est rejetée (`422`) si elle ne respecte pas le contrat de données ou les règles métier.  
  
Pour le détail complet du contrat de données et des règles, voir [docs/index.md](docs/index.md).


## 4. Lancer, tester, déployer
<!-- Quelles commandes pour démarrer l'API, lancer les tests, construire la documentation ? -->
#### Démarrage de l'API : 
``` bash 
uvicorn app.main:app--reload
```    
#### Santé de l'API : 
```bash 
curl -s http://localhost:8000/health  # vérifier l'état de santé

curl -s -X POST http://localhost:8000/admin/pause/true   # simuler un arrêt du pipeline
```
#### Documentation et tests Swagger UI :
accessible à l'adresse ```/docs``` une fois l'API lancée

#### Documentation mkdocs : 
```  
mkdocs serve-a 0.0.0.0:8001  # portail mkdocs
mkdocs build--strict   # état santé mkdocs
```


## 5. Exploitation
<!-- Comment vérifier que tout va bien ? Que faire si une alerte se déclenche ? Renvoyer vers docs/architecture.md -->
##### Vérifier l'état de santé 
```bash 
curl -s http://localhost:8000/health
```
##### Commande en cas de pipeline en pause (code 503)
```bash 
curl -s -X POST http://localhost:8000/admin/pause/false
```
Schéma dans [docs/architecture.md](docs/architecture.md).
