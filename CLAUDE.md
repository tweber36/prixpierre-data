# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Contexte

Dépôt data de **PrixPierre**, SaaS **fictif** de données immobilières utilisé pour la formation « Claude AI pour la tech Flash ». Toutes les données sont générées. Le code, les noms de fonctions, les colonnes et la documentation sont en français : garder cette convention.

## Commandes

Python 3.11+ (syntaxe `X | None`). `pytest.ini` ajoute `src/` au `pythonpath`, donc pas d'installation du paquet nécessaire.

```
pip install -r requirements.txt
pytest                                                  # toute la suite
pytest tests/test_extraction_legacy.py::test_bon_etat   # un seul test
```

Pas de linter ni de build configuré. `sqlite3` n'est pas forcément installé : interroger la base via le module Python `sqlite3`.

## Architecture

- `src/prixpierre_data/chargement.py` : `charger_annonces()` lit `data/annonces.csv` (chemin résolu depuis la racine du dépôt via `DOSSIER_DATA`), force `code_postal` en texte (préserve les zéros initiaux), parse `date_publication` et met `etage` en `Int64` nullable.
- `src/prixpierre_data/extraction_legacy.py` : extraction historique (« en prod depuis 2019 », qualité jamais mesurée) de l'état du bien et de l'étage depuis `description` par regex. Dans `REGLES_ETAT`, **l'ordre compte** : la première règle qui matche gagne (ex. « Aucun travaux à prévoir » matche `travaux` et donne « à rénover »). Le rez-de-chaussée est testé avant l'étage numérique et renvoie `0`.
- `data/echantillon_descriptions.csv` : 40 descriptions à annoter. La vérité terrain n'est **pas** dans le dépôt (remise par le formateur). Valeurs attendues : états `refait à neuf`, `bon état`, `à rafraîchir`, `à rénover` ; étage `0` pour le RDC.
- `data/prixpierre.db` (SQLite) : tables `annonces` (mêmes colonnes que le CSV), `villes` et `historique_prix`. Le dictionnaire complet des colonnes est dans `README.md`.

## Pièges sur les données

- `villes` a pour clé `code_postal` et une ville a plusieurs codes postaux (Marseille 16, Lyon 9, Bordeaux 5…). Joindre `annonces` à `villes` sur `code_postal`, jamais sur `ville`, sinon les lignes sont dupliquées.
- Les annonces vont du 2025-01-01 au 2026-10-28. Pour comparer 2025 et 2026, restreindre les deux années à la même période (janvier à octobre).
- `annonces.prix` est le dernier prix affiché, pas le prix de publication. Pour les annonces dont le prix a changé (685 sur 2 840), `historique_prix` contient tout l'historique, y compris le prix initial à la date de publication.
- `docs/note_conjoncture_octobre_2026.md` est une note interne dont la requête SQL contient ces erreurs (jointure sur `ville`, périodes non comparables) : ne pas la reprendre telle quelle.
