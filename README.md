# Model reduction and hyper-reduction for the Darcy problem

*Réduction de modèle et hyper-réduction pour un écoulement de Darcy en milieu fracturé*

Projet de première année, École nationale des ponts et chaussées (2025-2026), encadré par Sofiane Ezzehi (CERMICS).

![Pression calculée par le modèle complet (à gauche) et par le modèle réduit (à droite)](report/figures/validation_finale_pression.png)

**Calculer l'écoulement d'un fluide dans une roche fracturée, 70 fois plus vite, pour une erreur relative de moins de 3 %.**

Le calcul complet par éléments finis résout un système de 160 801 inconnues à chaque nouvelle fracture. Nous le remplaçons par un modèle réduit de quelques dizaines d'inconnues, appris une fois pour toutes sur 200 calculs complets.

## La méthode

| Étape | Méthode | Dans le rapport (s'ouvre à la bonne page) |
|---|---|---|
| 1. Le calcul de référence | Éléments finis (FEniCS), maillage 200 × 200 | [p. 5](https://cdn.jsdelivr.net/gh/MathisBorie/reduction-hyperreduction-darcy@main/report/rapport.pdf#page=5) |
| 2. Réduire la taille du problème | **POD** (Proper Orthogonal Decomposition) et projection de **Galerkin** : 20 modes suffisent | [p. 8](https://cdn.jsdelivr.net/gh/MathisBorie/reduction-hyperreduction-darcy@main/report/rapport.pdf#page=8) |
| 3. Réduire le temps de calcul | **EIM** (Empirical Interpolation Method), ou hyper-réduction | [p. 14](https://cdn.jsdelivr.net/gh/MathisBorie/reduction-hyperreduction-darcy@main/report/rapport.pdf#page=14) |
| 4. Rendre l'EIM possible | **Régularisation** du bord de la fracture par une sigmoïde | [p. 17](https://cdn.jsdelivr.net/gh/MathisBorie/reduction-hyperreduction-darcy@main/report/rapport.pdf#page=17) |
| 5. Résultats | Précision et temps de calcul | [p. 18 à 31](https://cdn.jsdelivr.net/gh/MathisBorie/reduction-hyperreduction-darcy@main/report/rapport.pdf#page=18) |

## L'EIM reconstruit la fracture

![Reconstruction de la conductivité par l'EIM, de 1 à 400 points, à côté de la référence](report/figures/reconstruction_eim.gif)

*À gauche, la conductivité reconstruite à partir de 1, 3, 6… jusqu'à 400 points. À droite, la vraie. Détail [p. 28 du rapport](https://cdn.jsdelivr.net/gh/MathisBorie/reduction-hyperreduction-darcy@main/report/rapport.pdf#page=28).*

## Le modèle réduit retrouve la pression

![Pression calculée par le modèle réduit POD-EIM à côté du calcul complet](report/figures/pression_pod_eim.gif)

*À gauche, le modèle réduit (environ 0,02 s). À droite, le calcul complet (1,73 s). Détail [p. 31 du rapport](https://cdn.jsdelivr.net/gh/MathisBorie/reduction-hyperreduction-darcy@main/report/rapport.pdf#page=31).*

## Ce qu'il y a dans le dépôt

| | |
|---|---|
| [`report/rapport.pdf`](report/rapport.pdf) | le rapport final (34 pages) |
| [`slides/soutenance.pdf`](slides/soutenance.pdf) | la soutenance |
| [`notebooks/`](notebooks) | les calculs : cas test 1D, modèle complet, POD, EIM, comparaison EIM / DEIM, figures |
| [`report/intermediaire/`](report/intermediaire) | le rapport intermédiaire |

Pour relancer les calculs :

```bash
conda env create -f environment.yml
conda activate reduced-order-darcy
jupyter lab notebooks/reduction_ordre_darcy.ipynb
```

## Équipe

Yasmine El Houari, Antonin Aye, Mathis Borie et Marek Piot, avec un suivi chaque semaine par notre encadrant.
