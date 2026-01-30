# Projet Data Analysis 
# 🏠 Prédiction Immobilière : Analyse et Modélisation (Boston Dataset)

Ce projet de Data Science vise à prédire les prix de l'immobilier à Boston en utilisant différentes techniques de régression. Le projet explore le cycle complet : de la restructuration des données brutes à la sélection de caractéristiques (Feature Selection) et la comparaison de modèles.

## 📌 Présentation du Projet
Dans le cadre de ma formation en data , j'ai réalisé cette étude pour démontrer l'efficacité des algorithmes de data science pour pouvoir prendre en main les outils indispensable pour un bon data scientist.

Les étapes clés :
1. **Extraction & Restructuration** : Conversion des données brutes en tableaux NumPy.
2. **Feature Selection** : Utilisation de `SelectKBest` pour identifier la caractéristique la plus corrélée.
3. **Analyse de Corrélation** : Visualisation via Matplotlib.
4. **Benchmarking de Modèles** :
   - Régression Linéaire (Baseline)
   - Support Vector Regression (SVR)
   - Random Forest Regressor (Modèle final)

## 📊 Résultats & Visualisations
L'analyse montre que la relation entre les variables n'est pas purement linéaire. 

- **Régression Linéaire** : Montre ses limites face à la dispersion des points.
- **SVR** : S'adapte mieux avec une courbe de prédiction flexible.
- **Random Forest** : Offre la meilleure performance avec une capacité d'ajustement précise sur les données complexes.

## 🛠️ Technologies Utilisées
- **Python 3**
- **Pandas & NumPy** : Manipulation des données.
- **Scikit-Learn** : Sélection de variables et modèles de Machine Learning.
- **Matplotlib** : Visualisation de données.

## 🚀 Installation et Utilisation
