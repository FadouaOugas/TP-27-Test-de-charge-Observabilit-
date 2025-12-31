# Scripts de Test de Charge

Scripts pour effectuer des tests de charge sur une API REST de gestion de livres.

## Description

Ce projet contient des scripts de test de charge permettant d'évaluer les performances d'une API REST, notamment pour tester les fonctionnalités d'emprunt de livres avec gestion de conflits.

## Stack Technique

- Bash (Linux/macOS)
- PowerShell (Windows)
- curl (pour les requêtes HTTP)

## Installation

Aucune installation spécifique requise. Les scripts utilisent les outils natifs du système d'exploitation.

Prérequis :
- Bash (Linux/macOS) ou PowerShell (Windows)
- curl installé (pour le script Bash)

## Utilisation

### Script Bash (Linux/macOS)

```bash
./scripts/loadtest.sh [book_id] [requests]
```

Exemple :
```bash
./scripts/loadtest.sh 1 100
```

### Script PowerShell (Windows)

```powershell
.\scripts\loadtest.ps1 -BookId 1 -Requests 50
```

Exemple :
```powershell
.\scripts\loadtest.ps1 -BookId 2 -Requests 100
```

## Paramètres

- `book_id` / `BookId` : Identifiant du livre à emprunter (défaut: 1)
- `requests` / `Requests` : Nombre de requêtes à effectuer (défaut: 50)

## Fonctionnalités

Les scripts effectuent des requêtes POST en parallèle sur plusieurs instances de l'API (ports 8081, 8083, 8084) et affichent les résultats suivants :

- Succès (200) : Requêtes réussies
- Conflit (409) : Conflits détectés
- Autres : Autres codes de statut HTTP

## Auteur

Fadoua Ougas
