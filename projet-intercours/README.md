# 🏛️ Projet Intercours — Médiathèque complète

Ce projet assemble les **6 cours** de ce dépôt en une application complète et cohérente. Chaque cours apporte sa couche spécifique à l'architecture globale.

## Architecture globale

```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│   Frontend PHP  │──────│   API REST Java │──────│   Scripts Python │
│  (procédural)   │      │   (Spring Boot) │      │   (automation)   │
│   Port 8080     │      │   Port 8081     │      │   (scripts)      │
└─────────────────┘      └─────────────────┘      └─────────────────┘
         │                        │                        │
         └────────────────────────┴────────────────────────┘
                              │
                    ┌─────────────────┐
                    │   Base de données   │
                    │   (MySQL / H2)      │
                    │   Conception MERISE   │
                    │   Conception UML      │
                    └─────────────────┘
```

## Couches et responsabilités par cours

| Couche | Cours responsable | Technologie | Rôle |
|--------|------------------|-------------|------|
| **Conception de données** | MERISE | MCD / MLD / MPD | Modèle relationnel, tables, clés, contraintes |
| **Conception objet** | UML | Diagrammes de classes, séquences, états | Modélisation objet, flux, cycle de vie |
| **Backend API** | Java | Spring Boot 3, Spring Data JPA, Spring Security | API REST, authentification JWT, logique métier |
| **Frontend web** | PHP | PHP procédural (sans framework) | Interface utilisateur, consomme l'API Java via cURL |
| **Automatisation** | Python | Python 3, scripts | Seed de données, tests, rapports, maintenance |
| **Portail / Documentation** | Tous | index.html | Documentation croisée, liens entre cours |

## Fonctionnalités de la médiathèque

| Domaine | Entités | Rôles |
|---------|---------|-------|
| **Livres** | Livre, Auteur, Catégorie, ISBN | Gérer le catalogue, disponibilité, réservation |
| **Emprunts** | Emprunt, Date emprunt, Date retour, Statut | Emprunter, retourner, prolonger, historique |
| **Utilisateurs** | Utilisateur, Rôle (Lecteur, Bibliothécaire, Admin) | Authentification, gestion de compte, droits d'accès |
| **Personnel** | Bibliothécaire, Administrateur | Gestion des livres, catégories, emprunts, statistiques |

## Règles métier

- Un lecteur ne peut pas emprunter plus de 3 documents simultanément.
- Un document indisponible ne peut pas être emprunté.
- Lors d'un retour, le document redevient disponible.
- Seul un administrateur peut gérer les utilisateurs et les rôles.
- Seul un bibliothécaire ou administrateur peut gérer les livres et les emprunts.

## Structure du projet

```
projet-intercours/
├── README.md                      # Ce fichier
├── docker-compose.yml             # Lance tout l'écosystème
├── backend-java/                  # API REST Spring Boot
│   ├── src/main/java/
│   ├── src/main/resources/
│   └── pom.xml
├── frontend-php/                  # Interface web PHP procédural
│   ├── index.php
│   ├── config.php
│   ├── controllers/
│   ├── models/
│   └── views/
├── scripts-python/                # Scripts d'automatisation
│   ├── seed.py                    # Peuplement de la base de données
│   ├── reports.py                 # Génération de rapports
│   └── tests.py                   # Tests automatisés
├── documentation/
│   ├── uml/                       # Diagrammes UML (.mdj, .png)
│   │   ├── classes.mdj
│   │   ├── sequences.mdj
│   │   └── etats.mdj
│   └── merise/                    # Schémas MERISE (.drawio, .png)
│       ├── mcd.drawio
│       ├── mld.drawio
│       └── mpd.drawio
└── database/
    └── seed.sql                   # Données de démarrage
```

## Lancement du projet

### Prérequis
- Docker et Docker Compose installés

### Lancement
```bash
cd projet-intercours
docker-compose up --build
```

### Accès aux services

| Service | URL | Description |
|---------|-----|-------------|
| Frontend PHP | `http://localhost:8080` | Interface web utilisateur |
| API REST Java | `http://localhost:8081/api` | API REST (JSON) |
| API Documentation | `http://localhost:8081/swagger-ui.html` | Documentation Swagger/OpenAPI |
| Base de données | `localhost:3306` | MySQL (port exposé) |

### Comptes de test (données de démarrage)

| Email | Mot de passe | Rôle |
|-------|--------------|------|
| admin@mediatheque.fr | admin123 | ADMINISTRATEUR |
| biblio@mediatheque.fr | biblio123 | BIBLIOTHECAIRE |
| lecteur@mediatheque.fr | lecteur123 | LECTEUR |

## Relation avec les cours individuels

Chaque couche de ce projet correspond à un cours du dépôt :

- **`cours-merise/`** → Conception du schéma de données (MCD, MLD, MPD)
- **`cours-uml/`** → Conception objet (diagrammes de classes, séquences, états)
- **`cours-java/`** → Implémentation de l'API REST (Spring Boot, JPA, Security)
- **`cours-php-fondamentaux/`** ou **`cours-php/`** → Interface web (PHP procédural, MVC maison, SPA)
- **`cours-python/`** → Scripts d'automatisation, seed, tests

## Étapes de développement suggérées

1. **MERISE** : Concevoir le MCD, MLD, MPD de la médiathèque
2. **UML** : Concevoir les diagrammes de classes, séquences, états
3. **Java** : Implémenter l'API REST Spring Boot basée sur le MLD/UML
4. **PHP** : Implémenter l'interface web qui consomme l'API
5. **Python** : Écrire les scripts de seed et de tests

---

*Ce projet est un exercice d'intégration. Il n'est pas destiné à un déploiement en production sans adaptations de sécurité supplémentaires.*