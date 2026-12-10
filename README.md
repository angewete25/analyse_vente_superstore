# Analyse des ventes Superstore

Analyse exploratoire des ventes d'une entreprise de retail (2015-2018) avec Python, pour identifier les catégories, régions et périodes les plus performantes.

## Contexte
Une entreprise de vente au détail souhaite comprendre ses performances commerciales afin d'orienter ses décisions (stocks, marketing, actions régionales).

## Questions business
1. Quelles catégories de produits génèrent le plus de chiffre d'affaires ?
2. Quelles régions vendent le mieux ?
3. Comment évolue le chiffre d'affaires mois par mois ?
4. Quels clients dépensent le plus ?

## Outils utilisés
- Python
- Pandas (nettoyage et analyse)
- Matplotlib et Seaborn (visualisation)
- Jupyter Notebook dans VS Code

## Démarche
1. Nettoyage des données : vérification des doublons et des valeurs manquantes, uniformisation des dates (deux formats différents dans le fichier)
2. Création des colonnes Année et Mois
3. Analyse par catégorie, région, mois et client
4. Visualisation des résultats
5. Conclusions et recommandations

## Résultats principaux
- **Technology** est la catégorie la plus forte (827 456), devant Furniture (728 659) et Office Supplies (705 422).
- **West** (710 220) et **East** (669 519) dominent. **South** (389 151) vend environ 45 % de moins que West.
- Les ventes sont **saisonnières** : pic de septembre à décembre, creux en janvier-février. Record en novembre 2018 (117 938).
- Le meilleur client est **Sean Miller** (25 043).

## Aperçu des graphiques
![Ventes par catégorie](graphique_categories.png)
![Evolution mensuelle](graphique_evolution.png)

## Recommandations
1. Renforcer stocks et marketing dès septembre.
2. Analyser et développer les régions South et Central.
3. Fidéliser les 10 meilleurs clients.
4. Lancer des promotions en janvier-février.

## Limites
Le dataset ne contient pas de colonne de profit : l'analyse porte sur le chiffre d'affaires, pas sur la rentabilité.

## Fichiers du projet
- `analyse_ventes.ipynb` : notebook complet
- `superstore.csv` : données (source : Kaggle)
