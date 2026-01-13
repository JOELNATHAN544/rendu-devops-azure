# Backend - Azure Functions (Python)

Ce dossier contient le code source de l'API backend, réalisée avec Azure Functions et Python 3.10.

## 🏗️ Architecture

- **Technologie** : Azure Functions (Python 3.10)
- **Base de données** : Azure Cosmos DB (Binding natif)
- **Authentification** : Anonyme (publique)
- **Sécurité** : Hachage des mots de passe avec bcrypt

## 🔌 Endpoints API

L'API expose les endpoints suivants :

- `POST /postUser` : Inscription d'un utilisateur.
- `POST /postVote` : Enregistrement d'un vote (unique par utilisateur).
- `GET /getVote` : Récupération des résultats et statistiques.

Pour plus de détails sur les formats JSON, consultez la [documentation principale](../docs/README.md#endpoints).

## 🚀 Installation et Démarrage

### Prérequis
- Python 3.10+
- Azure Functions Core Tools (`npm install -g azure-functions-core-tools@4`)
- Un compte Azure Cosmos DB

### Configuration
1. Installez les dépendances :
   ```bash
   pip install -r requirements.txt
   ```
2. Configurez les variables d'environnement :
   ```bash
   cp local.settings.json.example local.settings.json
   ```
3. Éditez `local.settings.json` avec votre chaîne de connexion Cosmos DB (`COSMOS_CONN_STRING`).

### Démarrage local
```bash
func start
```
L'API sera accessible sur `http://localhost:7071`.

## 🧪 Tests

### Tests automatisés
```bash
pip install pytest
pytest tests/
```

### Tests manuels (cURL)
Exemple pour récupérer les votes :
```bash
curl http://localhost:7071/api/getVote
```
