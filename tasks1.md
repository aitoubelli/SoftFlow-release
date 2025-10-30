# 🚀 Tasks – Sprint 1

## 🔗 Dépendances
- US-3 dépend de US-4 (projet doit exister avant d’ajouter des devs)
- US-2 et US-3 dépendent de US-0 et US-1 (auth obligatoire)

---

### 🧩 US-0 – Inscription
| Tâche | Priorité |
|------|--------|
| Créer un formulaire d’inscription (email, mot de passe) | HAUTE |
| Valider format email et force du mot de passe (≥8 caractères) | HAUTE |
| Envoyer les données au backend via API | HAUTE |
| Enregistrer l’utilisateur en base avec rôle `dev` (mot de passe haché) | HAUTE |

### 🔐 US-1 – Connexion
| Tâche | Priorité |
|------|--------|
| Créer un formulaire de connexion (email, mot de passe) | HAUTE |
| Appeler l’API `/api/auth/login` | HAUTE |
| Si succès → stocker le JWT (localStorage ou cookie) et rediriger vers tableau de bord | HAUTE |
| Si échec → afficher message d’erreur | MOYENNE |
| Implémenter une route `/api/auth/me` pour vérifier la session | HAUTE |

### 🛠️ US-2 – Administration (Admin)
| Tâche | Priorité |
|------|--------|
| Créer une page `/admin/users` (accessible uniquement aux admins) | MOYENNE |
| Lister tous les utilisateurs avec leur rôle | MOYENNE |
| Ajouter un bouton “Promouvoir en Owner” (désactivé pour les admins) | MOYENNE |
| Mettre à jour le rôle en base via API PATCH | MOYENNE |

### 📁 US-4 – Création de Projet (Owner)
| Tâche | Priorité |
|------|--------|
| Créer un bouton “Nouveau projet” sur le tableau de bord Owner | MOYENNE |
| Afficher un formulaire (nom, description) | BASSE |
| Enregistrer le projet en base avec `owner = userId` | HAUTE |
| Afficher la liste des projets de l’Owner | MOYENNE |

### 👩‍💻 US-3 – Ajout de Développeur à un Projet
| Tâche | Priorité |
|------|--------|
| Sur la page d’un projet, ajouter un bouton “Ajouter développeur” | MOYENNE |
| Afficher une liste filtrée des **utilisateurs avec rôle `dev`** non encore dans le projet | BASSE |
| Permettre la sélection et l’ajout via API | BASSE |
| Mettre à jour le champ `members` du projet en base | HAUTE |

### ⚙️ US-5 – Bootstrap Admin (technique)
| Tâche | Priorité |
|------|--------|
| Lire `ADMIN_EMAIL` et `ADMIN_PASSWORD` depuis `.env` au démarrage | HAUTE |
| Si la collection `users` est vide, créer un compte admin (`role: 'admin'`) | HAUTE |
| Documenter ce mécanisme dans `documentation.md` | MOYENNE |

### 🧪 Tests
| Tâche | Priorité |
|------|--------|
| Écrire des tests pour l’inscription et la connexion (backend) | HAUTE |
| Tester la promotion de rôle (admin → owner) | MOYENNE |
| Vérifier que seul un Owner peut créer un projet | HAUTE |
