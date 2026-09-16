# JOJA - Analyse des habitudes d'achat

## Présentation

Ce projet consiste à analyser les habitudes d'achat des clients à partir de données de commandes.

L'objectif est d'identifier des tendances liées aux commandes, aux produits, aux réachats et aux périodes d'activité afin de dégager des informations utiles pour l'entreprise.

## Données utilisées

Le projet utilise plusieurs fichiers CSV :

- `orders.csv` : informations sur les commandes
- `order_products.csv` : produits présents dans les commandes
- `products.csv` : informations sur les produits
- `aisles.csv` : informations sur les rayons
- `departments.csv` : informations sur les départements

## Méthodologie

L'analyse suit plusieurs étapes :

1. Chargement des données
2. Exploration initiale
3. Vérification des valeurs manquantes et des doublons
4. Homogénéisation des données
5. Fusion des différentes tables
6. Analyse exploratoire des données
7. Interprétation des résultats et identification de Business Insights

## Analyse exploratoire

L'analyse porte notamment sur :

- la taille des commandes ;
- les jours et heures de commande ;
- la proportion de produits réachetés ;
- les produits les plus importants dans les habitudes d'achat ;
- les départements les plus commandés ;
- le délai entre deux commandes ;
- la variation de la taille des paniers selon les jours ;
- les départements présentant les taux de réachat les plus élevés ;
- le volume estimé d'articles à préparer selon les jours.

## Principaux résultats

L'analyse met notamment en évidence :

- une commande contenant en moyenne environ 10 articles ;
- une activité particulièrement importante le dimanche et le lundi ;
- une activité élevée entre 10h et 16h ;
- une proportion importante de produits réachetés ;
- l'importance de certains produits, notamment les bananes ;
- la forte représentation du département `produce` ;
- une charge de préparation particulièrement importante le dimanche.

## Fichiers principaux

- `JOJA-REPRISE.ipynb` : notebook contenant l'analyse complète
- `JOJA-REPRISE.html` : version HTML du notebook
- `README.md` : présentation du projet

## Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Auteur

Projet réalisé dans le cadre du cursus Data / Epitech par Martial Félix Kantoussan
