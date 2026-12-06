
# Gestion optimale d'une forêt

**Projet d'ingénierie – Modélisation stochastique, contrôle impulsionnel et apprentissage par renforcement**

## Présentation du projet

Ce projet, réalisé dans le cadre de la Licence 3 Mathématiques, parcours Ingénierie Mathématique, à l'Université de Bordeaux (2025–2026), porte sur l'optimisation de la gestion d'une forêt exploitée durablement.

L'objectif est de déterminer automatiquement le seuil de biomasse à partir duquel une coupe doit être effectuée afin de maximiser le profit moyen à long terme, en tenant compte des coûts fixes d'exploitation et des aléas affectant la croissance forestière.

La dynamique de la ressource est modélisée par des équations différentielles stochastiques. Le projet s'appuie notamment sur l'article de Christensen et Strauch (2022), *Nonparametric Learning for Impulse Control Problems*.

## Démarche et méthodes

Le travail s'articule autour de trois étapes principales :

### 1. Modélisation et simulation stochastique

- Modélisation de la croissance forestière par des équations différentielles stochastiques (EDS).
- Étude de quatre scénarios combinant croissance linéaire ou logistique et bruit constant ou proportionnel.
- Simulation numérique des trajectoires par le schéma d'Euler.
- Étude des lois stationnaires et de l'ergodicité des processus.

### 2. Contrôle optimal en dynamique connue

- Détermination du seuil de coupe optimal lorsque les paramètres de la dynamique sont connus.
- Calcul du rendement moyen à long terme en fonction du seuil de coupe.
- Comparaison des performances des différentes stratégies d'exploitation.

### 3. Apprentissage par renforcement

- Conception d'un algorithme alternant des phases d'exploration et d'exploitation.
- Estimation non paramétrique de la densité stationnaire à partir des trajectoires simulées.
- Identification progressive du seuil de coupe optimal sans connaissance préalable de la dynamique.
- Étude numérique de la convergence de l'algorithme vers la stratégie optimale.

#
## Contenu du dépôt

- [Rapport_Gestion_Forêt.pdf](Rapport_Gestion_Forêt.pdf) : rapport complet présentant la modélisation mathématique, les méthodes numériques, les résultats obtenus et les annexes.
- [Code_Gestion_Forêt.ipynb](Code_Gestion_Forêt.ipynb) : notebook Python contenant l'implémentation numérique et les simulations du projet.


## Référence bibliographique

Christensen, S. & Strauch, C. (2022). *Nonparametric Learning for Impulse Control Problems*. arXiv:1909.09528v3.
