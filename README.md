# Orders — microservice de gestion des commandes

Projet MSOA, Master Big Data & Data Science · **Douae Moussaoui**

Orders crée et suit les commandes d'une plateforme e-commerce. Il fait partie du projet d'équipe [MSOA-E-com-Microservices](https://github.com/DOUAEM449/MSOA-E-com-Microservices), où se trouvent les autres services, l'API Gateway et le frontend.

**Technologies** : Python 3.12, FastAPI, PostgreSQL, gRPC, Kafka, Docker, Kubernetes.

## Lancer

Il faut seulement Docker.

```bash
docker compose up -d --build --wait orders
```

Documentation interactive : <http://localhost:8084/docs>

Pour copier les données SQLite de départ dans PostgreSQL (Python 3.12 sur le PC) :

```bash
pip install -r requirements.txt
python migrate_sqlite_to_postgres.py
```

## API

| Méthode | Adresse | Rôle |
|---|---|---|
| `GET` | `/api/orders?userId=<id>` | Commandes d'un client |
| `GET` | `/api/orders/{id}` | Une commande et ses articles |
| `POST` | `/api/orders` | Créer une commande |
| `PATCH` | `/api/orders/{id}/status` | Avancer : `PENDING_PAYMENT` → `PAID` → `SHIPPED` → `DELIVERED` |
| `POST` | `/api/orders/{id}/cancel` | Annuler et rendre le stock |
| `GET` | `/health` | État du service |

Contrat complet : [API_CONTRACT.md](API_CONTRACT.md).

Exemple :

```bash
curl -X POST http://localhost:8084/api/orders -H "Content-Type: application/json" \
  -d '{"userId":"user-1","customer":{"name":"Test","address":"1 rue","city":"Casablanca"},"items":[{"productId":4,"quantity":1}]}'
```

## Communication avec les autres services

| Service | Moyen | Pourquoi |
|---|---|---|
| Catalog | REST | Lire le nom et le prix |
| Inventory | gRPC ([`proto/inventory.proto`](proto/inventory.proto)) | Vérifier, réserver et rendre le stock |
| Analytics, Dashboard | Événements Kafka | `OrderCreated`, `OrderStatusChanged` |

## Où trouver le travail de chaque lab

| Lab | Contenu | Fichiers |
|---|---|---|
| 1 à 3 | API REST et contrat | [main.py](main.py), [service.py](service.py), [API_CONTRACT.md](API_CONTRACT.md) |
| 4 | gRPC et Kafka | [inventory_client.py](inventory_client.py), [outbox.py](outbox.py) |
| 6 | Conteneur | [Dockerfile](Dockerfile), [compose.yaml](compose.yaml) |
| 7 | Kubernetes, NGINX, tolérance aux pannes | [k8s/](k8s/), [réponses](docs/lab7-orders-answers.md), [preuves](docs/lab7-evidence/) |
| 8 | PostgreSQL, Saga, événements | [database.py](database.py), [saga.py](saga.py), [outbox.py](outbox.py), [réponses](docs/lab8-orders-answers.md) |

Le lab 5 (API Gateway) est dans le [dépôt de l'équipe](https://github.com/DOUAEM449/MSOA-E-com-Microservices/tree/main/services/api-gateway).

## Tests

```bash
docker compose up -d --wait orders-db
pip install -r requirements-dev.txt
pytest
```

## Limites connues

- Les fichiers Kubernetes sont ceux du Lab 7 : ils utilisent l'image 1.0, avec SQLite.
- `compose.yaml` utilise la dernière image publiée d'Inventory (Lab 6), qui ne connaît pas encore `orderId`. La Saga complète a été testée avec la version Lab 8 d'Inventory.
- Annuler une commande déjà payée rend le stock, mais ne rembourse pas le paiement.

## Contributions

L'historique Git est celui du dépôt d'équipe. Youssef a écrit le premier client gRPC, Amal les premiers événements Kafka et la première version de la Saga, et Salma le premier Dockerfile.
