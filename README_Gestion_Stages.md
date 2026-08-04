# 🎓 Application de Gestion des Stages

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-green?logo=springboot)
![Angular](https://img.shields.io/badge/Angular-17-red?logo=angular)
![MySQL](https://img.shields.io/badge/MySQL-8.x-blue?logo=mysql)
![JWT](https://img.shields.io/badge/Auth-JWT%20%2F%20OAuth2-orange)
![REST API](https://img.shields.io/badge/API-REST-lightgrey)
![Status](https://img.shields.io/badge/Status-Completed-green)

> Projet académique – Master 1 Systèmes d'Information | Université Alioune Diop de Bambey | 2023–2024

---

## 📌 Description

Plateforme web complète de **gestion du processus de stage** au sein d'un établissement universitaire. L'application permet la gestion des offres, des candidatures et des validations pédagogiques avec des interfaces dédiées à chaque type d'utilisateur.

---

## 🎯 Fonctionnalités

### 👔 Espace Entreprise
- Publier et gérer des offres de stage
- Consulter et valider les candidatures reçues
- Suivre les étudiants en stage

### 🎓 Espace Étudiant
- Consulter les offres disponibles
- Postuler et suivre ses candidatures
- Télécharger les documents de stage

### 👨‍🏫 Espace Encadrant / Administration
- Valider les candidatures pédagogiquement
- Gérer les conventions de stage
- Tableau de bord de suivi global

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│           Frontend (Angular)             │
│   Entreprise | Étudiant | Encadrant     │
└──────────────┬──────────────────────────┘
               │ HTTP / REST API
┌──────────────▼──────────────────────────┐
│         Backend (Spring Boot)            │
│   Controllers → Services → Repository   │
│   Sécurité : JWT + OAuth2               │
└──────────────┬──────────────────────────┘
               │
┌──────────────▼──────────────────────────┐
│          Base de données                 │
│              MySQL 8.x                   │
└─────────────────────────────────────────┘
```

---

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|---|---|
| **Spring Boot 3.x** | Backend / API REST |
| **Angular 17** | Frontend |
| **MySQL 8.x** | Base de données relationnelle |
| **JWT + OAuth2** | Authentification et autorisation |
| **Spring Security** | Sécurisation des endpoints |
| **JPA / Hibernate** | ORM et gestion des entités |
| **Maven** | Gestion des dépendances |

---

## 📁 Structure du projet

```
├── backend/                       # Spring Boot
│   ├── src/main/java/
│   │   ├── controllers/           # Endpoints REST
│   │   ├── services/              # Logique métier
│   │   ├── repositories/          # Accès données (JPA)
│   │   ├── models/                # Entités
│   │   ├── security/              # JWT + OAuth2
│   │   └── dto/                   # Data Transfer Objects
│   └── src/main/resources/
│       └── application.properties
├── frontend/                      # Angular
│   ├── src/app/
│   │   ├── components/            # Composants UI
│   │   ├── services/              # Appels API
│   │   ├── guards/                # Protection des routes
│   │   └── models/                # Interfaces TypeScript
│   └── package.json
├── database/
│   └── schema.sql                 # Script de création BDD
└── README.md
```

---

## 🚀 Installation & Utilisation

### Backend (Spring Boot)
```bash
cd backend
# Configurer application.properties (BDD, JWT secret)
mvn spring-boot:run
# API disponible sur http://localhost:8080
```

### Frontend (Angular)
```bash
cd frontend
npm install
ng serve
# App disponible sur http://localhost:4200
```

### Base de données
```bash
mysql -u root -p < database/schema.sql
```

---

## 🔐 Sécurité

- Authentification par **JWT** (JSON Web Token)
- Autorisation par **rôles** (ROLE_ETUDIANT, ROLE_ENTREPRISE, ROLE_ENCADRANT)
- Protection des endpoints sensibles via **Spring Security**
- Tokens avec expiration et refresh token

---

## 👩‍💻 Auteure

**Fawade Boye** — Ingénieure Data Science & IA | Master 2 Industry 4.0 – UPPA Anglet

[![LinkedIn](https://img.shields.io/badge/LinkedIn-fawade--boye-blue?logo=linkedin)](https://linkedin.com/in/fawade-boye)
[![GitHub](https://img.shields.io/badge/GitHub-fawade07-black?logo=github)](https://github.com/fawade07)
