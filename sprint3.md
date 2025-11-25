# 📄 Sprint 3

## 🔗 Dépendances des US
- US-18 (création de sprint) dépend de la gestion des tâches (Sprint 2)
- US-19 (consultation de sprint) dépend de US-18
- US-17 (documentation projet) est indépendante mais complémentaire des releases

## 🎯 Objectif

L’objectif de ce troisième sprint est de **finaliser le cycle de production logicielle** en mettant en place :
- La **gestion des sprints** et des **releases**
- Le **suivi des tests** (manuels ou automatisés)
- La **documentation technique et fonctionnelle** attachée aux projets
- Une **page profil utilisateur** (nom, rôle, projets, etc.)
- La **documentation de l’API** pour les développeurs

> 💡 Ce sprint clôture la version `v1.0.0` de SoftFlow.

## 👥 Public concerné

- **Owner** :  
  - Crée les **sprints** et **releases**  
  - Rédige la **documentation** du projet  
  - Crée les **fiches de test** liées à des tâches ou releases  
- **Développeur** :  
  - **Met à jour le statut** des tests (`pass` / `fail`)  
  - **Consulte** les sprints et la documentation  
  - Gère son **profil utilisateur**  
- **Tous les utilisateurs** :  
  - Accèdent à leur **page profil**

## 📝 User Stories

- **US-14** : En tant qu’utilisateur, je souhaite accéder à une **page profil** affichant mes informations (nom, email, rôle, projets).
- **US-15** : En tant qu’Owner, je souhaite **créer une fiche de test** liée à une tâche ou une release, avec un nom et une description.
- **US-16** : En tant que Développeur, je souhaite **mettre à jour le statut** d’un test (`pass` / `fail`) une fois exécuté.
- **US-17** : En tant qu’Owner, je souhaite **rédiger de la documentation** (format Markdown) attachée à un projet (ex: guide utilisateur, guide admin).
- **US-18** : En tant qu’Owner, je souhaite **créer un sprint** (nom, dates) et y affecter des **tâches existantes**.
- **US-19** : En tant que Développeur, je souhaite **consulter un sprint** pour voir les tâches qui y sont planifiées.
- **US-20** : En tant que Développeur, je souhaite pouvoir **consulter la documentation de l’API** pour comprendre les endpoints disponibles.

## 🛠️ Livrables attendus

- Page **profil utilisateur** (frontend + backend)
- Formulaire de **création de test** (frontend + backend)
- Page listant les **tests d’une tâche ou release**
- Éditeur **Markdown** pour la **documentation projet** (2 types : technique & utilisateur)
- Page de **lecture de la documentation**
- Formulaire de **création de sprint** avec sélection des tâches
- Page de **détail d’un sprint**
- Documentation **OpenAPI/Swagger** ou **Markdown** de l’API
- Mise à jour de `documentation.md` (guide utilisateur + dev)
