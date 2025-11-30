# 🚀 Tasks – Sprint 1

## 🔗 Dépendances
- US-3 dépend de US-4 (projet doit exister avant d’ajouter des devs)
- US-2 et US-3 dépendent de US-0 et US-1 (auth obligatoire)

---

### 🧩 US-0 – Inscription
| Tâche | Priorité |
|------|--------|
| [x] Créer un formulaire d’inscription (email, mot de passe) | HAUTE |
| [x] Valider format email et force du mot de passe (≥8 caractères) | HAUTE |
| [x] Envoyer les données au backend via API | HAUTE |
| [x] Enregistrer l’utilisateur en base avec rôle `dev` (mot de passe haché) | HAUTE |

### 🔐 US-1 – Connexion
| Tâche | Priorité |
|------|--------|
| [x] Créer un formulaire de connexion (email, mot de passe) | HAUTE |
| [x] Appeler l’API `/api/auth/login` | HAUTE |
| [x] Si succès → stocker le JWT (localStorage ou cookie) et rediriger vers tableau de bord | HAUTE |
| [x] Si échec → afficher message d’erreur | MOYENNE |
| [x] Implémenter une route `/api/auth/me` pour vérifier la session | HAUTE |

### 🛠️ US-2 – Administration (Admin)
| Tâche | Priorité |
|------|--------|
| [x] Créer une page `/admin/users` (accessible uniquement aux admins) | MOYENNE |
| [x] Lister tous les utilisateurs avec leur rôle | MOYENNE |
| [x] Ajouter un bouton “Promouvoir en Owner” (désactivé pour les admins) | MOYENNE |
| [x] Mettre à jour le rôle en base via API PATCH | MOYENNE |

### 📁 US-4 – Création de Projet (Owner)
| Tâche | Priorité |
|------|--------|
| [x] Créer un bouton “Nouveau projet” sur le tableau de bord Owner | MOYENNE |
| [x] Afficher un formulaire (nom, description) | BASSE |
| [x] Enregistrer le projet en base avec `owner = userId` | HAUTE |
| [x] Afficher la liste des projets de l’Owner | MOYENNE |

### 👩‍💻 US-3 – Ajout de Développeur à un Projet
| Tâche | Priorité |
|------|--------|
| [x] Sur la page d’un projet, ajouter un bouton “Ajouter développeur” | MOYENNE |
| [x] Afficher une liste filtrée des **utilisateurs avec rôle `dev`** non encore dans le projet | BASSE |
| [x] Permettre la sélection et l’ajout via API | BASSE |
| [x] Mettre à jour le champ `members` du projet en base | HAUTE |

### ⚙️ US-5 – Bootstrap Admin (technique)
| Tâche | Priorité |
|------|--------|
| [x] Lire `ADMIN_EMAIL` et `ADMIN_PASSWORD` depuis `.env` au démarrage | HAUTE |
| [x] Si la collection `users` est vide, créer un compte admin (`role: 'admin'`) | HAUTE |
| [x] Documenter ce mécanisme dans `documentation.md` | MOYENNE |

### 🧪 Tests
| Tâche | Priorité |
|------|--------|
| [x] Écrire des tests pour l’inscription et la connexion (backend) | HAUTE |
| [x] Tester la promotion de rôle (admin → owner) | MOYENNE |
| [x] Vérifier que seul un Owner peut créer un projet | HAUTE |
