# Customer Data Cleaning and Analysis

Projet d’analyse et de nettoyage de données clients (`customer_data.csv`) avec Python. L’objectif est de préparer un dataset exploitable en identifiant et corrigeant les problèmes de qualité des données, puis d’explorer les caractéristiques principales des clients à travers une analyse exploratoire.  

---

## 🎯 Objectifs du projet  
### Analyse et nettoyage des données  
- Identifier les valeurs manquantes et proposer des stratégies adaptées (imputation par médiane, traitement des catégories, etc.).  
- Supprimer les doublons et gérer les valeurs aberrantes.  
- Uniformiser les formats de dates et créer de nouvelles variables temporelles (jours depuis le dernier achat, jour de la semaine, mois).  

### Analyse exploratoire (EDA)  
- Explorer la distribution des variables numériques (âge, total dépensé, fréquence d’achat…).  
- Analyser les variables catégorielles (genre, statut fidélité…).  
- Identifier les relations entre variables et comportements clients.  

---

## 🛠️ Approche adoptée  

### 1. Exploration des données  
- Chargement du dataset avec **Pandas**.  
- Inspection des colonnes, types de données et premières valeurs.  
- Détection des valeurs manquantes et des doublons.  

### 2. Nettoyage et préparation  
- Imputation des valeurs manquantes (médiane pour numériques, stratégie adaptée pour catégorielles).  
- Suppression des doublons.  
- Traitement des valeurs extrêmes (capage aux 95ᵉ percentiles).  
- Encodage des variables catégorielles avec One-Hot ou Label Encoding.  

### 3. Analyse exploratoire (EDA)  
- Histogrammes pour les variables numériques.  
- Count plots pour les variables catégorielles.  
- Boxplots et scatter plots pour détecter les anomalies et tendances.  

---

## 📊 Technologies utilisées  
- **Python**  
- **Pandas, NumPy** : manipulation et nettoyage des données  
- **Matplotlib, Seaborn** : visualisation des distributions et relations  
- **Jupyter Notebook** : environnement de travail interactif  

---

## 📁 Structure du projet  
- `Projet Data Python Riad.ipynb` : notebook principal contenant toutes les étapes (nettoyage, préparation, EDA).  
- `customer_data.csv` : fichier de données utilisé (si partagé).  
- `README.md` : présentation du projet.  

---

## 🚀 Prochaines étapes  
- Approfondir l’analyse exploratoire (corrélations entre variables, profils clients).  
- Mettre en place un pipeline complet de nettoyage automatisé.  
- Préparer les données pour un futur projet de **segmentation client** ou **prédiction de comportements** (machine learning).  
