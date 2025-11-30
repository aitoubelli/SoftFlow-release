# 🚀 Backlog – Gestionnaire de Production Logicielle

## 🎯 Vision
Construire un outil interne, léger et auto-hébergé, permettant de gérer efficacement :
- Les **issues** et **tâches** de développement
- La planification en **sprints**
- La livraison via des **releases**
- La rédaction de **documentation**
- Le suivi des **tests**

L’outil remplace les solutions externes (Jira, Trello) par une alternative maîtrisée, rapide et intégrée au workflow de l’entreprise.

---

## 📥 Backlog priorisé (ordre d’implémentation)

### ✅ Implémenté (Sprint 1)
- [x] Authentification (login / logout)
- [x] Gestion des utilisateurs (rôles : admin, owner, dev)
- [x] Création de projets par les owners
- [x] Page d'accueil par rôle

### ✅ Implémenté (Sprint 2)
- [x] Création d'issues et de tâches
- [x] Affectation de tâches aux développeurs
- [x] Tableau de bord développeur (tâches assignées)
- [x] Statuts des tâches (todo / in progress / done)

### 🔜 À venir (Sprint 3)
- [x] Planification des sprints (création et consultation)
- [ ] Gestion des releases (versioning, notes)
- [ ] Module de documentation (wiki par projet)
- [ ] Suivi des tests (liés à des tâches ou releases)
- [x] Page profil utilisateur

### 💡 Idées futures (non priorisées)
- Notifications (email ou in-app)
- Intégration avec Git (webhooks pour commits/liens vers issues)
- Export PDF des releases
- Tableau de bord admin (statistiques d’équipe)

---
## US

**Gestion des utilisateurs et des rôles**

**US-1**: En tant qu'utilisateur, je souhaite pouvoir m'inscrire (role dev par defaut)

**US-2**: En tant qu'utilisateur, je souhaite pouvoir me connecter avec mon email et mdp afin d'accéder à mes fonctionnalités

**US-3**: En tant qu'Admin, souhaite assigner le rôle d'Owner a des devs afin de leur déléguer la gestion de projets.

**US-4**: En tant qu'Owner, je souhaite affecter des devs à mes projets afin de constituer mon équipe.


**Gestion de projet**

**US-5**: En tant qu'Owner, je souhaite pouvoir créer un nouveau projet en lui donnant un nom.

**US-6**: En tant qu'Owner ou Développeur, je souhaite pouvoir consulter la liste des projets auxquels je suis affecté.

**-?** En temps qu'Admin, je souhaite avoir une page de statistiques sur l'emsemble de projet.


**Gestion des issues**


**US-7**: En tant qu'Owner, je souhaite pouvoir créer des issues (User Stories) dans un projet, avec un titre et une description, afin de définir le travail à réaliser.

**US-8**: En tant qu'Owner ou Développeur, je veux pouvoir voir la liste des issues d'un projet afin d'avoir une vue d'ensemble du backlog.

**US-9** En temps qu'Owner je souhaite pouvoir cloturer une issue.


**Gestion de tâches**


**US-10** : En tant qu'Owner, je souhaite pouvoir créer des tâches techniques relier à une issue.

**US-11**: En tant qu'Owner, je souhaite pouvoir affecter des tâches aux développeurs afin de répartir le travail.

**US-12** En temps qu'Owner, je souhaite pouvoir cloturer une taches.

**US- 13**: En temps que dev, je souhaite voir uniquement les taches auquel je suis affecté.


**Gestion des tests**


**US-14**: En tant qu'Owner, je souhaite pouvoir créer des fiches de tests liées à une tâche afin de définir les critères d'acceptation.

**US-15**: En tant que Développeur, je souhaite pouvoir marqué comme done les tests que j'ai écrit et fournir les signatures des tests.


**Gestion des documentations**


**US-16**: En tant que Développeur, je souhaite pouvoir écrire de la documentation technique liée à une tâche ou une issue afin de partager la connaissance au sein de l'équipe.

**US-17** : En tant qu'Owner, je souhaite pouvoir créer des pages de documentation (utilisateur, admin) pour le projet afin de produire les livrables finaux.

**Gestion des sprints**

**US-18** : En tant qu'Owner, je souhaite pouvoir créer un sprint pour une durée donnée embarquant plusieurs US.

**US-19** : En tant que Développeur, je souahite povoir consulter un sprint afin de voir les US qui y sont.

**Général**

**US-10**: En tant qu'utilisateur de l'application, je souhaite avoir accés à une page "profil" regroupant mes différentes informations (nom, rôle, projets)

> ℹ️ Ce backlog est vivant. Il est mis à jour à chaque revue de sprint.
