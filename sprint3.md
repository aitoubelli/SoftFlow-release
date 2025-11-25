# 📄 Sprint 3

## 🔗 Dépendances des US
- **US-18** (création de sprint) dépend de la gestion des tâches (Sprint 2)
- **US-19** (consultation de sprint) dépend de **US-18**
- **US-21** (gestion des releases) dépend des sprints et des tâches
- **US-20** (profil utilisateur) est indépendante

## 🎯 Objectif

L’objectif de ce troisième sprint est de **finaliser le cycle de production logicielle** en mettant en place :

- La **gestion des sprints** et des **releases**
- Le **suivi des tests** (manuels ou automatisés)
- La **documentation technique et fonctionnelle** attachée aux projets
- Une **page profil utilisateur** complète (lecture + édition)
- La **documentation de l’API** pour les développeurs

> 💡 Ce sprint clôture la version **`v1.0.0`** de SoftFlow.

## 👥 Public concerné

- **Owner** :
  - Crée les **sprints** et **releases**
  - Rédige la **documentation** du projet
  - Crée les **fiches de test** liées à des tâches ou releases
- **Développeur** :
  - **Met à jour le statut** des tests (`pass` / `fail`)
  - **Consulte** les sprints et la documentation
  - **Gère son profil utilisateur** (nom, mot de passe)
- **Tous les utilisateurs** :
  - Accèdent à leur **page profil**

## 📝 User Stories

- **US-14** : En tant qu’utilisateur, je souhaite **accéder à une page profil** affichant mes informations (nom, email, rôle, projets).
- **US-15** : En tant qu’Owner, je souhaite **créer une fiche de test** liée à une tâche ou une release, avec un nom et une description.
- **US-16** : En tant que Développeur, je souhaite **mettre à jour le statut** d’un test (`pass` / `fail`) une fois exécuté.
- **US-17** : En tant qu’Owner, je souhaite **rédiger de la documentation** (format Markdown) attachée à un projet.
- **US-18** : En tant qu’Owner, je souhaite **créer un sprint** (nom, dates) et y affecter des **tâches existantes**.
- **US-19** : En tant que Développeur, je souhaite **consulter un sprint** pour voir les tâches qui y sont planifiées.
- **US-20** : En tant qu’utilisateur, je souhaite **modifier mon profil** (nom, mot de passe).
- **US-21** : En tant qu’Owner, je souhaite **créer une release** (version, notes de version) et y lier des sprints ou des tâches.
- **US-22** : En tant que Développeur, je souhaite **consulter la documentation de l’API** pour comprendre les endpoints disponibles.

## 🛠️ Livrables attendus

- Page **profil utilisateur** (lecture + édition) – frontend + backend
- Formulaire de **création de test** + page de liste
- Éditeur **Markdown** pour la **documentation projet**
- Page de **lecture sécurisée** de la documentation (rendu HTML)
- Formulaire de **création de sprint** avec sélection de tâches
- Page de **détail d’un sprint** (dates + tâches)
- Formulaire de **création de release** (version, notes, liens)
- Page **historique des releases** d’un projet
- **Documentation de l’API** (OpenAPI ou Markdown) accessible via `/api-docs`
- Mise à jour de `documentation.md` (guide utilisateur + guide développeur)
