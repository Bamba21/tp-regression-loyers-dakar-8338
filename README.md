# TP : prédire le loyer d'un logement à Dakar

Régression linéaire, Ridge et Lasso · Introduction au Machine Learning (ML1) · ENSAE ISE2 · 2026-2027

Auteur : Cheikh Ahmadou Bamba FALL · Numéro TP : 8338

## Contenu du dépôt

| Fichier | Description |
|---|---|
| `tp_regression_8338.ipynb` | Notebook exécuté (Q1 à Q20 et bonus), toutes les sorties sont visibles |
| `rappport_tp_loyers_dakar_8338.pdf` | Fiche de réponses complétée |
| `loyers_dakar.csv` | Données du TP (5 000 annonces, échantillon personnel de 4 000 tiré avec `random_state = 8338`) |

## Méthode

- Nettoyage : harmonisation des libellés de quartier, correction des loyers saisis en FCFA, des surfaces saisies ×10, des années inconnues (9999) et des distances nulles.
- Variables explicatives : indicatrices pour `quartier`, `type_bien` et `agence`, médiane pour les valeurs manquantes, standardisation des variables numériques.
- La colonne `caution_fcfa` est écartée, car elle vaut 2 ou 3 mois de loyer et contient donc la cible.
- Modèles : régression linéaire, Ridge et Lasso, avec `GridSearchCV` (cv = 5), et bonus sur le log du loyer.

## Résultats principaux (jeu de test, 800 annonces)

| Modèle | R² | RMSE (FCFA) |
|---|---|---|
| Régression linéaire | 0,771 | 340 000 |
| Ridge (alpha = 0,1) | 0,770 | 340 000 |
| Lasso (alpha = 0,1) | 0,769 | 341 000 |
| Lasso (alpha = 5) | 0,655 | 417 000 |
| Linéaire sur log(loyer), retour par exp | 0,948 | 161 000 |

## Exécuter le notebook

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook tp_regression_8338.ipynb
```

Le fichier `loyers_dakar.csv` doit rester dans le même dossier que le notebook.
