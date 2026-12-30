# Orders — microservice de gestion des commandes

Projet MSOA, Master Big Data & Data Science · **Douae Moussaoui**

Orders crée et suit les commandes d'une plateforme e-commerce. Il fait partie du projet d'équipe [MSOA-E-com-Microservices](https://github.com/DOUAEM449/MSOA-E-com-Microservices), où se trouvent les autres services, l'API Gateway et le frontend.

**Technologies** : Python 3.12, FastAPI, PostgreSQL, gRPC, Kafka, JWT, mTLS, Docker, Kubernetes.

**Image Docker** : [douaemoussaoui1/orders-service](https://hub.docker.com/r/douaemoussaoui1/orders-service)

## Lancer

Il faut Docker et Git Bash.

```bash
bash scripts/make_secrets.sh          # une fois : clés JWT et autorité de certification
bash scripts/make_service_certs.sh    # une fois : certificats mTLS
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

Toutes les adresses `/api/orders` demandent un JWT d'Auth. Un client voit et modifie seulement ses commandes ; changer un statut est réservé à un ADMIN, à Payments et à Shipping.

Exemple (le compte est créé dans Auth, sur le port 8081) :

```bash
A=http://localhost:8081/api/auth; J='Content-Type: application/json'
curl -s -X POST $A/register -H "$J" -d '{"name":"Test","email":"test@example.com","password":"Test-2026"}'
curl -s -X POST $A/login    -H "$J" -d '{"email":"test@example.com","password":"Test-2026"}'
# copier "token" et "user.id" de la réponse
curl -X POST http://localhost:8084/api/orders -H "$J" -H "Authorization: Bearer <token>" \
  -d '{"userId":"<user.id>","customer":{"name":"Test","address":"1 rue","city":"Casablanca"},"items":[{"productId":4,"quantity":1}]}'
```

## Communication avec les autres services

| Service | Moyen | Pourquoi |
|---|---|---|
| Catalog | REST | Lire le nom et le prix |
| Inventory | gRPC en mTLS ([`proto/inventory.proto`](proto/inventory.proto)) | Vérifier, réserver et rendre le stock |
| Payments, Shipping | mTLS, port 8444 ([serve.py](serve.py)) | Lire une commande et changer son statut |
| Analytics, Dashboard | Événements Kafka | `OrderCreated`, `OrderStatusChanged` |

## Où trouver le travail de chaque lab

| Lab | Contenu | Fichiers |
|---|---|---|
| 1 à 3 | API REST et contrat | [main.py](main.py), [service.py](service.py), [API_CONTRACT.md](API_CONTRACT.md) |
| 4 | gRPC et Kafka | [inventory_client.py](inventory_client.py), [outbox.py](outbox.py) |
| 6 | Conteneur | [Dockerfile](Dockerfile), [compose.yaml](compose.yaml) |
| 7 | Kubernetes, NGINX, tolérance aux pannes | [k8s/](k8s/), [réponses](docs/lab7-orders-answers.md), [preuves](docs/lab7-evidence/) |
| 8 | PostgreSQL, Saga, événements | [database.py](database.py), [saga.py](saga.py), [outbox.py](outbox.py), [réponses](docs/lab8-orders-answers.md) |
| 9 | Autoscaling, JWT, mTLS, OAuth 2.0 | [security.py](security.py), [serve.py](serve.py), [refunds.py](refunds.py), [k8s/hpa.yaml](k8s/hpa.yaml), [réponses](docs/lab9-answers.md), [preuves](docs/lab9-evidence/douae/) |

Le lab 5 (API Gateway) est dans le [dépôt de l'équipe](https://github.com/DOUAEM449/msoa-api-gateway).

## Tests

```bash
docker compose up -d --wait orders-db
pip install -r requirements-dev.txt
pytest
```

## Limites connues

- Un JWT volé reste valable jusqu'à 30 minutes.
- Le remboursement d'une commande annulée demande `PAYMENTS_REFUND_URL` ; sans cette variable, la demande attend dans la base.
- Une seule instance PostgreSQL : la réplication n'est pas déployée.

## Contributions

L'historique Git est celui du dépôt d'équipe. Youssef a écrit le premier client gRPC, Amal les premiers événements Kafka et la première version de la Saga, et Salma le premier Dockerfile.
