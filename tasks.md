# 📋 Tâches – Sprint 0

## 🧱 Infrastructure & Organisation
- [x] Créer deux dépôts Git : `monprojet-dev` (code) et `monprojet-release` (artefacts)
- [x] Définir les conventions de nommage de branches (`main`, `dev`, `feature/*`, `release/*`)
- [x] Rédiger le cahier des charges du Sprint 0 (`sprint0.md`)
- [x] Créer les fichiers de base dans le dépôt `release` : `readme.md`, `sprint0.md`, `documentation.md`

## 💻 Développement initial
- [x] Initialiser le projet backend Express.js avec :
  - Structure de base (`src/`, `routes/`, `controllers/`, `models/`)
  - Fichier `.env` pour les variables d’environnement
  - Connexion à MongoDB (via Mongoose)
  - Route de test `/api/health` → `{ "status": "ok" }`
- [x] Initialiser le projet frontend Next.js avec :
  - Page d’accueil simple ("Hello, Software Production Manager")
  - Appel à l’API `/api/health` pour vérifier la connexion
- [x] Configurer Docker Compose :
  - Service `backend` (Node.js)
  - Service `frontend` (Next.js)
  - Service `mongo` (MongoDB)
  - Réseau interne, volumes pour la persistance
- [x] Ajouter des scripts de démarrage (`npm run dev`, `npm run build`, etc.)

## 🧪 Tests
- [x] Configurer Jest pour le backend
- [x] Écrire un test unitaire basique pour la route `/api/health`
- [x] Configurer React Testing Library pour le frontend
- [ ] Écrire un test de rendu de la page d’accueil

## 📚 Documentation
- [x] Rédiger la section "Installation locale" dans `documentation.md`
- [x] Documenter la stack technique et l’architecture dans `documentation.md`
- [x] Lister les rôles (admin, owner, dev) et leurs permissions dans `documentation.md`

## ✅ Validation
- [x] Lancer l’application via `docker-compose up` → accès à http://localhost:3000
- [x] Vérifier que l’API répond sur http://localhost:8000/api/health
- [x] Vérifier que les tests passent (`npm test`)
