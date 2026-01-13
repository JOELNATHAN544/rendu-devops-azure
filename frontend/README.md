# Frontend - Voting App (Vue.js)

Ce dossier contient le code source de l'interface utilisateur, réalisée avec Vue.js 3 et Vite.

## 🏗️ Architecture

- **Framework** : Vue.js 3 (Composition API)
- **Build Tool** : Vite
- **Routing** : Vue Router 4
- **HTTP Client** : Axios
- **Gestion d'état** : Local Storage

## 🚀 Installation et Démarrage

### Prérequis
- Node.js 18+
- pnpm

### Configuration
1. Installez les dépendances :
   ```bash
   pnpm install
   ```
2. (Optionnel) Configurez l'URL de l'API si elle n'est pas sur `localhost:7071` :
   ```bash
   echo "VITE_APP_API_BASE_URL=http://votre-api-url" > .env.local
   ```

### Démarrage local
```bash
pnpm run dev
```
L'application sera accessible sur `http://localhost:5173`.

## 🧪 Utilisation

1. Ouvrez `http://localhost:5173` dans votre navigateur.
2. Créez un compte ou connectez-vous.
3. Votez et consultez les résultats en temps réel.
