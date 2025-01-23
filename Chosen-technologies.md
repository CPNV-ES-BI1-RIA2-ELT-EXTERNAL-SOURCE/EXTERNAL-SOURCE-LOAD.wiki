# Validation des Choix Technologiques pour la Stack de Développement

## Introduction

Ce document vise à valider les choix technologiques retenus pour la stack

## 1. Python

### Description
Python est un langage de programmation interprété, polyvalent et de haut niveau

### Justification du Choix
- **Écosystème Riche** : Une vaste bibliothèque standard et un écosystème de packages tiers facilitent l’intégration de diverses fonctionnalités
- **Communauté Active** : Une large communauté assure le support, des mises à jour régulières et une grande quantité de ressources est disponible


## 2. Pipenv

### Description
Pipenv est un outil de gestion des dépendances et des environnements virtuels pour Python, combinant les fonctionnalités de pip et virtualenv.

### Justification du Choix
- **Gestion Simplifiée des Dépendances** : Pipenv gère les dépendances de manière efficace, en assurant la cohérence des versions entre les environnements de développement et de production.
- **Facilité d’Utilisation** : Commandes intuitives pour l’installation, la mise à jour et la suppression des packages.

### Avantages
- Remplace l’utilisation séparée de pip et virtualenv, recommandé par l'enseignant
- Génère automatiquement les fichiers `Pipfile` et `Pipfile.lock` pour une gestion précise des dépendances.

## 3. FastAPI

### Description
FastAPI est un framework web moderne et rapide pour Python, conçu pour la création d’API RESTful

### Justification du Choix
- **Performance Élevée** : Basé sur Starlette et utilisant ASGI, FastAPI offre des performances comparables à Node.js.
- **Documentation Automatique** : Génère automatiquement une documentation interactive (Swagger UI et ReDoc).

### Avantages
- Conception orientée vers les standards actuel comme : OpenAPI et JSON Schema

## 4. python-dotenv

### Description
python-dotenv est une bibliothèque qui permet de charger les variables d’environnement à partir d’un fichier `.env` dans les applications Python.

### Justification du Choix
- **Gestion des Configurations** : Facilite la gestion des configurations sensibles et spécifiques à l’environnement sans modifier le code source.
- **Sécurité** : Permet de séparer les configurations sensibles (comme les clés API et les mots de passe) du code, améliorant ainsi la sécurité.
- **Flexibilité** : Compatible avec différents environnements (développement, test, production) grâce à des fichiers `.env` distincts.

### Avantages
- Simplifie la gestion des configurations et des secrets, réduisant les risques d’exposition accidentelle.

## 5. Pydantic

### Description
Pydantic est une bibliothèque de validation des données et de gestion des modèles basée sur les annotations de type Python.

### Justification du Choix
- **Validation Automatique** : Assure que les données entrantes respectent les schémas définis, réduisant les erreurs et améliorant la fiabilité.
- **Intégration avec FastAPI** : Fonctionne de manière transparente avec FastAPI pour la validation des requêtes et des réponses.

## 6. psycopg2

### Description
psycopg2 est un adaptateur PostgreSQL pour Python, permettant la communication avec des bases de données PostgreSQL.

### Justification du Choix
- **Imposé** : De par le fait que le projet va utilisé Amazon RDS comme cloud provider qui est en postgresql

## 7. pytest-bdd

### Description
pytest-bdd est un plugin pour pytest qui permet l’écriture de tests basés sur le comportement (BDD) en utilisant le langage Gherkin.

### Justification du Choix
- **Approche BDD** : Encourage une collaboration étroite grâce à une syntaxe compréhensible.
- **Intégration avec pytest** : Profite de la puissance et de la flexibilité de pytest pour l’exécution des tests et la gestion des fixtures.
- **Modularité et Extensibilité** : Permet de structurer et réutiliser les scénarios

### Avantages
- Améliore la lisibilité et la maintenabilité grâce a un langage qui n'est pas du code
