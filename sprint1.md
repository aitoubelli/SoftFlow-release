# 📄 Sprint 1 – Authentification & Gestion des Rôles

## 🎯 Objectif
Mettre en place le système d’authentification et de gestion des rôles (Admin, Owner, Dev) pour permettre :
- L’inscription et la connexion des utilisateurs
- La délégation de droits par l’administrateur
- La création de projets par les Owners
- L’affectation de développeurs à des projets

> Durée : 2 semaines
> Dépend de : Sprint 0

---

## 👥 Public concerné
- **Administrateur** : crée le premier compte (via `.env`), promeut les Owners
- **Owner** : crée des projets, gère son équipe
- **Développeur** : s’inscrit, se connecte, rejoint des projets

---

## 📝 User Stories

| ID | User Story |
|----|-----------|
| **US-0** | En tant qu’utilisateur, je souhaite pouvoir **m’inscrire** (rôle `dev` par défaut). |
| **US-1** | En tant qu’utilisateur, je souhaite me **connecter** avec mon email et mot de passe. |
| **US-2** | En tant qu’**Admin**, je souhaite **promouvoir un développeur** au rôle **Owner**. |
| **US-3** | En tant qu’**Owner**, je souhaite **ajouter des développeurs existants** à mes projets. |
| **US-4** | En tant qu’**Owner**, je souhaite **créer un projet** (nom, description). |
| **US-5** *(technique)* | À la première exécution, si la base est vide, **créer automatiquement un compte admin** à partir des variables d’environnement (`ADMIN_EMAIL`, `ADMIN_PASSWORD`). |

> 🔐 Le mot de passe est **haché** (bcrypt).
> 🌐 L’API gère les **CORS** pour `http://localhost:3000`.

---

## 🛠️ Livrables attendus
- Formulaire d’inscription (frontend + backend)
- Formulaire de connexion + gestion de session (JWT)
- Page admin listant les utilisateurs + bouton de promotion
- Page de création de projet (Owner uniquement)
- Mécanisme d’ajout de devs **déjà inscrits** à un projet
- Bootstrap automatique du compte admin via `.env`
- Tests unitaires pour l’authentification et la gestion des rôles
