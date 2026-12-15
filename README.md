# Diagnostic du cancer du sein par régression logistique

Projet de formation (DEV IA, Simplon) : entraîner un modèle de Machine Learning qui identifie le type de tumeur (bénigne ou maligne) à partir du jeu de données **Breast Cancer Wisconsin (Diagnostic)**.

Le jeu de données contient 569 exemples décrits par 30 caractéristiques géométriques mesurées sur les cellules issues de la biopsie (357 bénignes, 212 malignes).

## Livrables

| Livrable | Lien |
|---|---|
| Présentation PowerPoint (Google Slides) | [Ouvrir la présentation](https://docs.google.com/presentation/d/1PEHfocMJPnx581sOi_Vj-hKdPSfSye6jJ3aij7Nbm4M/edit?usp=sharing) |
| Jupyter Notebook | [`diagnostic_cancer_sein.ipynb`](diagnostic_cancer_sein.ipynb) |

## Contenu du notebook

1. Importation des librairies
2. Chargement des données
3. Mise au format Numpy
4. Relabellisation (sains = 0, malades = 1)
5. Échantillonnage (`test_size = 113`)
6. Histogrammes de la distribution des catégories (jeu initial, train, test)
7. Feature Scaling (standardisation)
8. Entraînement : `LogisticRegression(C = 0.1, max_iter = 10000)`
9. Performances sur le jeu d'apprentissage : matrice de confusion, exactitude, rappel, précision, F1-score, courbe ROC, AUC
10. Performances sur le jeu de test : mêmes métriques

## Résultats sur le jeu de test

| Métrique | Valeur |
|---|---|
| Exactitude | 0,982 |
| Rappel | 0,952 |
| Précision | 1,000 |
| F1-score | 0,976 |
| AUC | 0,998 |

## Exécuter le notebook

```
python -m pip install numpy matplotlib scikit-learn jupyterlab
python -m jupyterlab diagnostic_cancer_sein.ipynb
```

Puis menu **Run**, **Run All Cells**.

> Ce modèle est une aide à la décision et ne remplace pas l'avis du corps médical.
