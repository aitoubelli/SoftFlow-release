# Tasks – Sprint 3

## Dépendances des US
- US-18 (sprint) dépend des tâches (Sprint 2)
- US-19 (consultation sprint) dépend de US-18
- US-21 (release) dépend des sprints et tâches
- US-20 (profil) est indépendante

---

### US-20 : Page Profil Utilisateur
| Tâche | Priorité |
|------|--------|
| [x] Créer une page `/profile` affichant nom, email, rôle, projets | HAUTE |
| [x] Permettre la modification du nom et du mot de passe | HAUTE |
| [x] Hacher le nouveau mot de passe côté backend | HAUTE |
| [x] (Optionnel) Ajouter un sélecteur d’avatar parmi un set prédéfini | MOYENNE |

---

### US-14 : Création de fiches de test
| Tâche | Priorité |
|------|--------|
| [x] Bouton "Ajouter un test" sur la page d’une tâche ou release | MOYENNE |
| [x] Formulaire : nom, description, type (manuel/auto) | MOYENNE |
| [x] Backend : modèle `Test` (`targetId`, `targetType`, `status`, `report`) | HAUTE |
| [x] Route `POST /api/tests` (protégée) | HAUTE |
| [x] Page listant les tests d’une tâche/release | MOYENNE |

---

### US-15 : Mettre à jour le statut d’un test
| Tâche | Priorité |
|------|--------|
| [x] Afficher un bouton "Marquer comme passé/échoué" | MOYENNE |
| [x] Route `PATCH /api/tests/:id` pour mettre à jour le statut | HAUTE |
| [x] Seul le dév assigné (ou l’Owner) peut mettre à jour | HAUTE |

---

### US-16 & US-17 : Documentation Projet (fusionnée)
| Tâche | Priorité |
|------|--------|
| [x] Ajouter un onglet "Documentation" dans la page projet | MOYENNE |
| [x] Éditeur Markdown simple (textarea + aperçu) | MOYENNE |
| [x] Backend : champ `documentation` dans `Project` et `Release` | HAUTE |
| [x] Route `PATCH /api/projects/:id` pour sauvegarder la doc | HAUTE |
| [x] Afficher la doc en HTML (sécurisé) sur la page projet | HAUTE |

---

### US-18 : Création de Sprint
| Tâche | Priorité |
|------|--------|
| [x] Bouton "Nouveau sprint" dans le projet | MOYENNE |
| [x] Formulaire : nom, dates, sélection de **tâches existantes** | HAUTE |
| [x] Backend : modèle `Sprint` (`projectId`, `tasks[]`, `startDate`, `endDate`) | HAUTE |
| [x] Route `POST /api/projects/:id/sprints` | HAUTE |

---

### US-19 : Consultation de Sprint
| Tâche | Priorité |
|------|--------|
| [x] Route `GET /api/sprints/:id` | MOYENNE |
| [x] Page détaillée : dates + liste des tâches avec statut | HAUTE |
| [x] Lien depuis le tableau de bord du dev | MOYENNE |

---

### US-21 : Gestion des Releases *(ajoutée)*
| Tâche | Priorité |
|------|--------|
| [x] Bouton "Nouvelle release" dans le projet | HAUTE |
| [x] Formulaire : version (ex: `1.0.0`), notes, sélection de sprints/tâches | HAUTE |
| [x] Backend : modèle `Release` (`version`, `notes`, `projectId`, `sprints[]`, `tasks[]`) | HAUTE |
| [x] Page historique des releases du projet | MOYENNE |

---

### US-22 : Documentation de l’API *(ajoutée)*
| Tâche | Priorité |
|------|--------|
| [x] Choisir un format : OpenAPI (Swagger) ou Markdown | MOYENNE |
| [x] Documenter toutes les routes (auth, users, projects, tasks, sprints, releases, tests) | HAUTE |
| [x] Ajouter une page `/api-docs` (protégée par auth) | HAUTE |
| [x] Mettre à jour `documentation.md` avec un lien vers la doc API | MOYENNE |

---

### Tests & Qualité
| Tâche | Priorité |
|------|--------|
| [x] Écrire des tests Jest pour les nouvelles routes (sprints, releases, tests, profil) | HAUTE |
| [x] Vérifier les middlewares de rôle (Owner vs Dev) | HAUTE |
