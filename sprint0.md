# 📄 Sprint 0 – Cahier des charges initial & fondations du projet

## 🧩 1. Présentation du projet

L’objectif de ce projet est de développer une **application interne de gestion de production logicielle**, destinée à structurer et automatiser les processus clés du cycle de développement :

- Gestion des **tâches** et **issues**
- Organisation en **sprints** et **releases**
- Suivi des **tests** automatisés ou manuels
- Centralisation de la **documentation** technique et fonctionnelle

L’outil sera conçu pour être **auto-hébergé** par l’entreprise, avec un accès restreint aux membres de l’équipe technique. Il vise à remplacer les outils externes (comme Jira, Trello ou Notion) par une solution **sur-mesure**, plus légère, plus intégrée aux workflows internes, et entièrement maîtrisée.

---

## 👥 2. Public concerné

- **Administrateurs système** : créent les comptes et gèrent les accès globaux.
- **Chefs de projet / Owners** : créent les projets, définissent les releases, créent les issues et les tâches, affectent les développeurs.
- **Développeurs** : consultent les tâches qui leur sont assignées, signalent l’avancement, participent aux tests.

> **Note** : Au Sprint 0, on se concentre uniquement sur les rôles **Admin**, **Owner** et **Développeur**.

---

## 🗓️ 3. Calendrier prévisionnel

| Sprint       | Objectif principal                                                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint 0** | Définition du cahier des charges, choix techniques, architecture initiale, mise en place des dépôts Git, premières user stories, maquette de base |
| **Sprint 1** | Authentification, gestion des utilisateurs et rôles, création de projets                                                                          |
| **Sprint 2** | Gestion des issues, tâches, affectation, tableau de bord développeur                                                                              |
| **Sprint 3** | Gestion des releases, documentation, tests, export des rapports                                                                                   |

> _Durée estimée par sprint : 2 semaines_

---

## 🎯 4. Caractéristiques et objectifs de l’application

### Fonctionnalités attendues (à terme) :

- Authentification sécurisée avec rôles (`admin`, `owner`, `dev`)
- Création et gestion de **projets**
- **Backlog** : liste des issues non planifiées
- **Sprints** : planification itérative avec affectation de tâches
- **Issues & Tâches** : une issue peut contenir plusieurs tâches
- Suivi d’avancement (statut : `todo` / `in progress` / `done`)
- **Gestion des releases** : versioning, notes de version, état des tâches incluses
- **Documentation** : wiki interne par projet
- **Tests** : association de tests à des tâches ou releases, statut (`pass`/`fail`)
- Interface claire et responsive

### Interface utilisateur :

Ci-dessous sont présentées les maquettes des différentes interfaces de l'application

**Ecran d'accueil premiére connexion**
![Premiére connexion](/img/splashPage.png)

**Ecran de connexion**
![Ecran de connexion](/img/connexionPage.png)

**Tableau de bord**
![Tableau de bord](/img/mainPage.png)

### Objectifs du Sprint 0 :

- ✅ Valider l’architecture technique
- ✅ Créer les deux dépôts Git (`dev` / `release`)
- ✅ Rédiger les premières user stories
- ✅ Produire les artefacts de base (`readme.md`, `sprint0.md`, `tasks.md`, etc.)
- ✅ Définir les conventions de nommage, de branche et de commit

---

## 🛠️ 5. Hébergement et déploiement

### Stack technique choisie :

- **Backend** : Node.js + Express.js (API RESTful)
- **Base de données** : MongoDB (NoSQL, flexible pour les objets comme issues/tasks)
- **Frontend** : Next.js (React) – pour le SSR, le routage et la performance
- **Tests** : Jest (unitaires + intégration) + React Testing Library
- **Authentification** : JWT + bcrypt (stockage sécurisé des mots de passe)
- **Déploiement** : Docker + Docker Compose (pour faciliter l’installation en interne)
- **CI/CD** : GitHub Actions (build, test, push vers le dépôt release à chaque tag)

### Hébergement :

L’application sera **auto-hébergée** sur un serveur interne de l’entreprise (VM ou conteneur Kubernetes/Docker).
Accès via HTTPS (reverse proxy avec Nginx ou Traefik).

---

## 📚 6. Documentation à fournir

| Type                              | Contenu                                                      | Livrable au Sprint 0 ?                           |
| --------------------------------- | ------------------------------------------------------------ | ------------------------------------------------ |
| **Documentation technique (dev)** | Architecture, conventions, API specs, scripts d’installation | ✅ Oui (base dans `documentation.md`)            |
| **Documentation utilisateur**     | Guide d’utilisation (rôles, création de tâche, etc.)         | ❌ Non (à partir du Sprint 1)                    |
| **Documentation admin**           | Installation, gestion des comptes, backup                    | ✅ Partiel (préparation dans `documentation.md`) |

> Toute la documentation sera centralisée dans le fichier **`documentation.md`** à la racine du dépôt **`release`**.

---

## 🔍 7. Suivi de l’exécution

### Méthodologie :

- **Agile / Scrum léger** adapté à une équipe interne
- Un **sprint = 2 semaines**
- Revue de sprint + rétrospective à la fin de chaque itération
- Toutes les décisions et artefacts sont versionnés dans le dépôt **`release`**

### Artefacts Git (dans le dépôt **`release`**) :

- `readme.md` → Backlog global du projet
- `sprint0.md` → Ce document (objectifs, user stories, décisions)
- `tasks.md` → Liste des tâches techniques du sprint (format markdown simple)
- `release.md` → Historique des versions (à partir du Sprint 3)
- `documentation.md` → Documentation centralisée

> Le dépôt **`dev`** contient le **code source**.
> Le dépôt **`release`** contient **uniquement** la documentation, les specs, les rapports et les artefacts de gestion.

---

## 📝 8. User Stories (Sprint 0)

> _Le Sprint 0 est principalement un sprint de préparation. Les user stories sont donc orientées “setup” et “spécification”._

| ID         | User Story                                                                                                                                                        | Priorité |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| **US-0.1** | En tant qu’**équipe projet**, je veux un **dépôt Git dédié au développement** et un **dépôt dédié aux releases/artefacts**, pour séparer code et documentation.   | Haute    |
| **US-0.2** | En tant que **développeur**, je veux une **stack technique clairement définie** (Express, MongoDB, Next.js, Jest) pour commencer le développement sans ambiguïté. | Haute    |
| **US-0.3** | En tant que **chef de projet**, je veux un **fichier `sprint0.md`** qui décrit les objectifs, les user stories et les décisions du sprint initial.                | Haute    |
| **US-0.4** | En tant qu’**admin**, je veux une **structure de base de la documentation** (`documentation.md`) décrivant l’installation, l’architecture et les rôles.           | Moyenne  |
| **US-0.5** | En tant qu’**équipe**, je veux une **liste des tâches techniques** (`tasks.md`) pour le Sprint 0, afin de suivre l’avancement.                                    | Moyenne  |
| **US-0.6** | En tant que **développeur**, je veux un **projet Next.js + Express initial** avec Docker Compose, pour valider l’environnement de dev.                            | Haute    |

---

## 📁 9. Structure initiale des dépôts

### Dépôt `release` (artefacts de gestion) :

```
release-repo/
├── readme.md          ← Backlog global
├── sprint0.md         ← Ce document
├── tasks.md           ← Tâches du sprint 0
├── documentation.md   ← Documentation initiale
└── (futurs: sprint1.md, release.md, etc.)
```

### Dépôt `dev` (code source) :

```
dev-repo/
├── backend/           ← Express + MongoDB
├── frontend/          ← Next.js
├── docker-compose.yml
├── .gitignore
└── README.md          ← Guide de dev local
```

---

## ✅ 10. Livrables du Sprint 0

À la fin du Sprint 0, les éléments suivants **doivent exister** :

- [x] Les deux dépôts Git créés (`SoftFlow-dev`, `SoftFlow-release`)
- [x] Fichiers `readme.md`, `sprint0.md`, `tasks.md`, `documentation.md` dans le dépôt **`release`**
- [x] Projet initial Next.js + Express fonctionnel (Hello World API + page frontend)
- [x] Fichier `docker-compose.yml` permettant de lancer l’appli localement
- [x] Première suite de tests Jest (backend + frontend)
- [x] Conventions de nommage et de branche définies (ex: `main`, `dev`, `feature/xxx`)
