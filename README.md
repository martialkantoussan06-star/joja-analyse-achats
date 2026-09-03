# JOJA — Analyse des comportements d'achat

## Présentation

Ce projet consiste à analyser les données de commandes de JOJA afin d'identifier les habitudes d'achat des clients et d'en extraire des Business Insights et des recommandations concrètes.

L'analyse porte notamment sur :
- la taille et la fréquence des commandes ;
- les jours et heures de forte activité ;
- les produits les plus commandés ;
- les produits les plus réachetés ;
- les produits ajoutés en première position ;
- les associations fréquentes entre produits ;
- la prédiction du réachat des produits.

## Données utilisées

Le projet utilise les fichiers suivants :
- `orders.csv`
- `order_products.csv`
- `products.csv`
- `aisles.csv`
- `departments.csv`

Les fichiers CSV ne sont pas inclus dans le dépôt Git en raison de leur taille.

## Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Analyse exploratoire

L'analyse exploratoire permet d'étudier les habitudes d'achat des clients et d'identifier plusieurs tendances, notamment :
- les périodes de forte activité ;
- les produits les plus populaires ;
- les habitudes de réachat ;
- les produits ajoutés en première position ;
- les associations fréquentes entre produits.

Les résultats sont interprétés sous forme de Business Insights et de recommandations pour JOJA.

## Machine Learning

L'objectif du modèle est de prédire si un produit présent dans l'avant-dernière commande d'un client sera également présent dans sa commande suivante.

La variable cible `target` vaut :
- `1` lorsque le produit est réacheté dans la commande suivante ;
- `0` lorsqu'il n'est pas réacheté.

Les principales variables explicatives utilisées sont :
- `achats_precedents`
- `reachats_precedents`
- `commandes_precedentes`
- `position_moyenne_panier`
- `taux_reachat_precedent`

Deux modèles de classification sont comparés :
- Random Forest ;
- Régression Logistique.

### Résultats du Random Forest

- Accuracy : **64,40 %**
- Precision : **41,59 %**
- Recall : **66,72 %**
- F1-score : **51,24 %**
- ROC-AUC : **69,23 %**

Les performances des deux modèles restent proches. Le choix du modèle dépend donc de l'objectif métier, notamment de l'importance accordée au Recall, à la Precision ou à la performance globale.

## Principaux enseignements

L'analyse montre que les clients présentent des habitudes d'achat relativement régulières et que les produits frais et certains produits biologiques occupent une place importante dans les commandes.

Les résultats montrent également l'importance de l'historique d'achat pour prédire les réachats, ainsi que l'intérêt des associations entre produits pour construire des recommandations complémentaires.

## Recommandations pour JOJA

À partir des résultats obtenus, JOJA pourrait :
- personnaliser les recommandations selon l'historique des clients ;
- proposer des produits complémentaires lors de l'ajout d'un article ;
- mettre en avant les produits populaires et fréquemment réachetés ;
- anticiper les prochaines commandes des clients ;
- adapter ses ressources aux périodes de forte activité ;
- utiliser les associations de produits pour créer des offres groupées.

## Reproductibilité

Pour reproduire le projet :
1. Placer les fichiers CSV nécessaires dans le même répertoire que le notebook.
2. Ouvrir `JOJA.ipynb` avec Jupyter Notebook ou JupyterLab.
3. Exécuter les cellules dans l'ordre.

Le projet utilise notamment `random_state=42` afin de rendre les résultats reproductibles dans les mêmes conditions.

## Fichiers du projet

- `JOJA.ipynb` : notebook complet du projet ;
- `JOJA.html` : version HTML du notebook ;
- `README.md` : présentation et documentation du projet ;
- `.gitignore` : fichiers et données à exclure du dépôt Git.
