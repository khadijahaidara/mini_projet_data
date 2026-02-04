# Mini projet Optimisation Master Data Science

**Auteur:** Kadidia ousmane HAIDARA  
**Professeur:** Boubacar DIALLO, PhD.  
**Date:** Janvier 2026

## Description

Ce projet contient la résolution complète de 4 exercices d'optimisation :

1. **Exercice 1**: Programmation linéaire - Maximisation du bénéfice (chaises, bancs, tables)
2. **Exercice 2**: Programmation linéaire - Maximisation du chiffre d'affaire (escaliers Mali NEGUE)
3. **Exercice 3**: Descente de gradient pour la fonction f(x,y) = (x-2)² + 2(y-3)²
4. **Exercice 4**: Analyse des extremums de la fonction f(x,y) = 40 - x² - 3y²

## Prérequis

Les bibliothèques Python suivantes sont nécessaires :

```bash
pip install numpy scipy matplotlib
```

## Utilisation

1. Ouvrir le notebook `Mini_projet_Optimisation.ipynb` avec Jupyter Notebook ou JupyterLab
2. Exécuter toutes les cellules dans l'ordre
3. Les résultats et visualisations s'afficheront automatiquement

## Structure du projet

```
tp_optimisation/
├── Mini_projet_Optimisation.ipynb  # Notebook principal avec tous les exercices
├── README.md                        # Ce fichier
└── Mini_projet_Optimisation_Master_DS.pdf  # Énoncé du projet
```

## Notes

- Les exercices 1 et 2 utilisent `scipy.optimize.linprog` pour la résolution des programmes linéaires
- L'exercice 3 implémente la descente de gradient avec visualisation 3D
- L'exercice 4 analyse les extremums avec calcul de la Hessienne
