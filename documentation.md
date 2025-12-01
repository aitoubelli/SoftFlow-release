# 📚 Documentation – Gestionnaire de Production Logicielle

## 🛠️ Stack Technique

L’application est construite avec les technologies suivantes :

### Backend
- **Langage** : Node.js (v18+)
- **Framework** : Express.js
- **Base de données** : MongoDB (via Mongoose)
- **Authentification** : JWT + bcrypt
- **Tests** : Jest + Supertest

### Frontend
- **Framework** : Next.js (React)
- **Tests** : React Testing Library + Jest
- **Styling** : CSS Modules (extensible vers Tailwind)

### Déploiement
- **Conteneurisation** : Docker + Docker Compose
- **Hébergement** : Auto-hébergé en interne (VM ou orchestrateur comme Kubernetes)
- **Reverse Proxy** : Nginx ou Traefik (pour HTTPS en production)

---

## 🔐 Gestion des rôles et permissions (RBAC)

Le système repose sur 3 rôles principaux :

### 1. **Administrateur (Admin)**
- ✅ Créer / supprimer des comptes utilisateurs
- ✅ Attribuer le rôle **Owner** à un utilisateur
- ✅ Accès à tous les projets (lecture/écriture)
- ❌ Ne gère pas directement les tâches ou releases (sauf s’il est aussi Owner)

### 2. **Owner (Chef de projet)**
- ✅ Créer / modifier / supprimer des **projets**
- ✅ Inviter des **développeurs** dans un projet
- ✅ Créer des **issues** et des **tâches**
- ✅ Affecter des tâches à des développeurs
- ✅ Créer des **sprints** et des **releases**
- ✅ Éditer la **documentation** du projet
- ✅ Marquer les tâches comme "done"
- ❌ Ne peut pas gérer les comptes globaux (réservé à l’admin)

### 3. **Développeur (Dev)**
- ✅ Voir les **projets** auxquels il est invité
- ✅ Voir les **tâches** qui lui sont assignées
- ✅ Mettre à jour le **statut** de ses tâches (`todo` → `in progress` → `done`)
- ✅ Lire la **documentation** du projet
- ✅ Voir les **releases** liées à ses tâches
- ❌ Ne peut pas créer/modifier des issues, tâches, sprints ou releases
- ❌ Ne peut pas inviter d’autres membres

> ℹ️ Un utilisateur ne peut avoir qu’un seul rôle global, mais peut être Owner de plusieurs projets.

---

## 🖥️ Installation locale (développement)

### Prérequis
- [Docker](https://www.docker.com/) et [Docker Compose](https://docs.docker.com/compose/) installés
- Accès au dépôt `SoftFlow-dev` (code source)

### Étapes

1. **Cloner le dépôt de développement**
   ```bash
   git clone https://github.com/votre-organisation/monprojet-dev.git
   cd monprojet-dev

2. **Lancer l’environnement**
    ```bash
    chmod +x init.sh
    ./init.sh
2. **Lancer l’environnement**
    - Frontend : http://localhost:3000
    - API (health check) : http://localhost:8000/api/health
>ℹ️ Le script init.sh installe les dépendances, configure les variables d’environnement et démarre les conteneurs MongoDB, backend et frontend.
---

## 👨‍💼 Compte administrateur initial

À la **première exécution** de l’application (lorsque la base de données est vide), un **compte administrateur** est automatiquement créé à partir des variables d’environnement suivantes définies dans `backend/.env` :

```env
ADMIN_EMAIL=admin@softflow.local
ADMIN_PASSWORD=AdminPass123!
```

---

## 🔐 Bonnes pratiques
- Utilisez un mot de passe fort (≥12 caractères, majuscules, chiffres, symboles)
- Ne jamais commit le fichier .env (il est listé dans .gitignore)
- En production, injectez ces variables via :
  - Docker secrets
  - Variables d’environnement du serveur
  - Kubernetes secrets
>ℹ️ Ce mécanisme ne s’exécute qu’une seule fois. Si un utilisateur avec cet email existe déjà, aucun compte n’est recréé.

---

## 🧪 Tests et couverture

### Lancer les tests
```bash
# Backend
cd backend && npm test

# Frontend
cd frontend && npm test
```

### Générer les rapports de couverture
```bash
# Backend
cd backend && npm run test:coverage

# Frontend
cd frontend && npm run test:coverage
```

Les rapports de couverture sont générés dans le dossier `coverage/` de chaque partie (backend et frontend).

## 🔍 Linting

### Vérifier le code
```bash
# Backend
cd backend && npm run lint

# Frontend
cd frontend && npm run lint
```

### Corriger automatiquement les erreurs de linting
```bash
# Backend
cd backend && npm run lint:fix

# Frontend
cd frontend && npm run lint:fix
```

---

## 📖 Documentation de l’API (Swagger)

L’API de SoftFlow est entièrement documentée avec la **spécification OpenAPI 3.0** et accessible via **Swagger UI**.

### 🔗 Accès à la documentation interactive
- **URL** : http://localhost:8000/api-docs
- **Aucune authentification requise** : la documentation est publiquement accessible pour faciliter l’intégration et le développement.

### 🔑 Authentification des endpoints (API)
Bien que **la documentation Swagger soit publique**, la plupart des **endpoints de l’API sont protégés** par JWT :
- Utilisez l’endpoint `POST /auth/login` pour obtenir un token
- Incluez-le dans les requêtes sous la forme :

- Dans Swagger UI, vous pouvez tester les endpoints protégés en cliquant sur le bouton 🔒 **Authorize** et en entrant votre token.

### 📂 Endpoints principaux
- **`/auth`** : Inscription, connexion, profil
- **`/users`** : Gestion des utilisateurs (rôles, listing)
- **`/profile`** : Édition du profil utilisateur
- **`/projects`** : Création et gestion de projets
- **`/issues`** : Création et gestion d’issues
- **`/tasks`** : Gestion des tâches
- **`/sprints`** : Gestion des sprints
- **`/releases`** : Gestion des releases
- **`/tests`** : Suivi des tests

> ℹ️ Tous les nouveaux endpoints doivent être documentés avec des commentaires JSDoc @swagger dans les fichiers de routes (par exemple, `backend/src/routes/auth.routes.js`), et apparaître automatiquement dans Swagger UI via génération dynamique.

### 📝 Comment documenter un nouvel endpoint

Pour documenter un nouvel endpoint, ajoutez un commentaire JSDoc au-dessus de la définition de la route dans le fichier de routes approprié. Utilisez les balises `@swagger` pour décrire l'endpoint selon la spécification OpenAPI.

**Exemple :**

```javascript
/**
 * @swagger
 * /projects:
 *   get:
 *     summary: Get all projects
 *     description: Retrieve a list of all projects
 *     tags: [Projects]
 *     security:
 *       - bearerAuth: []
 *     responses:
 *       200:
 *         description: List of projects
 *         content:
 *           application/json:
 *             schema:
 *               type: array
 *               items:
 *                 $ref: '#/components/schemas/Project'
 */
router.get('/projects', protect, getProjects);
```

Assurez-vous que les schémas référencés (comme `Project`) sont définis dans la spécification OpenAPI. La documentation est générée dynamiquement à partir de ces commentaires lors du démarrage de l'application.
