# Projet de Data Mining : Segmentation Stratégique (Modèle RFM)

## Informations de l'étudiant
- **Nom :** Mohamed moustapha taleb habib
- **Matricule :** C28358
- **Filière :** DAII

- **Nom :** Mohamed Ahmed salem
- **Matricule :** C25017
- **Filière :** MIAGE

- **Nom :** Ahmed med mahmoud
- **Matricule :** C24456
- **Filière :** MIAGE

## Contexte du Projet
Ce projet vise à segmenter les clients d'une entreprise d'E-commerce en se basant sur leurs comportements d'achat, en utilisant le modèle RFM (Récence, Fréquence, Montant) et l'algorithme de clustering K-Means. L'objectif est de fournir au service Marketing des groupes de clients distincts pour des campagnes personnalisées.

## Dataset
Le dataset utilisé est le "Online Retail Dataset" provenant de l'UCI Machine Learning Repository. Il contient les transactions réelles d'un commerce de détail en ligne basé au Royaume-Uni, survenues entre le 01/12/2010 et le 09/12/2011.

## Structure du Projet
Le projet est organisé comme suit :
- `DATA/` : Contient le dataset original (`Online Retail.xlsx`) et sa version optimisée au format Parquet (`Online Retail.parquet`).
- `notebooks/` : Contient le notebook Jupyter (`analysis.ipynb`) qui détaille toutes les étapes du pipeline de datamining.
- `README.md` : Ce fichier, décrivant le projet et son contenu.

## Pipeline de Data Mining
Le notebook `analysis.ipynb` couvre les phases suivantes :
1.  **Acquisition et Ingestion** : Téléchargement du dataset, chargement et conversion au format Parquet.
2.  **Data Cleaning** : Gestion des valeurs manquantes, suppression des transactions invalides (quantités négatives, prix nuls).
3.  **Feature Engineering (Transformation RFM)** : Calcul des scores de Récence, Fréquence et Montant pour chaque client, transformation logarithmique et standardisation des variables RFM.
4.  **Clustering et Optimisation** : Application de l'algorithme K-Means, recherche du nombre optimal de clusters via la méthode du coude et le Silhouette Score.
5.  **Découverte de Connaissances (Data Storytelling)** : Analyse des profils de clusters et proposition de stratégies marketing ciblées.

---
Projet réalisé dans le cadre du cours de Datamining.

# Le lien du video 
https://www.loom.com/share/183f7de5e4ed4254b1bc3849a2d62aa5