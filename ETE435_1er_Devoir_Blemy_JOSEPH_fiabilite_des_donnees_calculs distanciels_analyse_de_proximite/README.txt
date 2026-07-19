================================================================================
ETE435 - Devoir 1 - Ingénierie des données géospatiales
================================================================================

Étudiant : Blemy JOSEPH
Professeur : Paul CELICOURT
Session : H2026
Date de remise : 19 juin 2026

================================================================================
DESCRIPTION DU DEVOIR
================================================================================

Ce devoir porte sur l'analyse de données géospatiales d'aéroports canadiens.
L'objectif est de :

1. Nettoyer un fichier CSV brut contenant des anomalies
2. Implémenter la formule de Haversine pour calculer des distances orthodromiques
3. Produire un fichier géospatial (GeoPackage) des grands aéroports avec leur 
   distance par rapport à Montréal-Trudeau (CYUL)

================================================================================
STRUCTURE DU PROJET
================================================================================

ETE435_Devoir1_Blemy_JOSEPH/
├── README.txt                              
├── environment.yml                         # Configuration Conda (reproductibilité)
├── notebooks/
│   └── ETE435_Devoir1_Blemy_JOSEPH.ipynb   # Notebook principal
├── data/
│   ├── raw/
│   │   └── ETE_435_Donnees_Devoir_1_H26.csv    # Données brutes
│   └── processed/
│       └── cleaned_ETE_435_Donnees_Devoir_1_H26.csv  # Données nettoyées
└── outputs/
    ├── gpkg/
    │   └── large_airports_around_CYUL.gpkg       # GeoPackage final
    ├── geojson/
    │   └── large_airports_around_CYUL.geojson   # GeoJSON final


================================================================================
INSTALLATION ET CONFIGURATION
================================================================================

Prérequis :
- Python 3.10 ou supérieur
- Conda 

CRÉATION DE L'ENVIRONNEMENT VIRTUEL :

Avec Conda :
    conda create -n geo_informatique_env python=3.9
    conda activate geo_informatique_env

LANCEMENT DU NOTEBOOK :
    cd cheminDuDossier
    jupyter notebook notebooks/ETE435_Devoir1_Blemy_JOSEPH.ipynb

================================================================================
DÉROULEMENT DU TRAITEMENT
================================================================================

Le notebook exécute les étapes suivantes :

+-------+--------------------------------+--------------------------------------+
| Étape | Description                    | Résultat                             |
+-------+--------------------------------+--------------------------------------+
| 1     | Audit et nettoyage des données | Suppression des coordonnées invalides|
| 2     | Implémentation de Haversine    | Distance CYYZ-CYVR : ~3350 km        |
| 3     | Filtrage des grands aéroports  | 50+ grands aéroports identifiés      |
| 4     | Calcul des distances vers CYUL | Nouvelle colonne ajoutée             |
| 5     | Conversion en GeoDataFrame     | CRS EPSG:4326                        |
| 6     | Export GPKG et GeoJSON         | Fichiers dans outputs/               |
+-------+--------------------------------+--------------------------------------+

================================================================================
FICHIERS DE SORTIE
================================================================================

Fichier                                   Format        Description
---------------------------------------- ------------- ------------------------------------
cleaned_ETE_435_Donnees_Devoir_1_H26.csv CSV           Données nettoyées
large_airports_around_CYUL.gpkg          GeoPackage    Aéroports avec distances (géospatial)
large_airports_around_CYUL.geojson       GeoJSON       Version web du fichier géospatial

================================================================================
BIBLIOTHÈQUES UTILISÉES
================================================================================

Bibliothèque    Version    Utilité
-------------- ---------- ------------------------------------
Python         3.10+      Langage principal
Pandas         2.1.0      Manipulation des données
NumPy          1.24.0     Calculs numériques
GeoPandas      0.14.0     Données géospatiales
Shapely        2.0.0      Géométries (Points)

================================================================================
RÉSULTATS CLÉS
================================================================================

- Lignes initiales   : 417 
- Lignes supprimées  : 59
- Lignes valides     : 358
- Grands aéroports   : 24 identifiés
- Distance CYYZ-CYVR : 3345.66 km (validation Haversine)

================================================================================
QUESTIONS DE RÉFLEXION
================================================================================

Les réponses aux 4 questions de réflexion sont intégrées dans le notebook :

1. ANALYSE DES ANOMALIES :
   Deux aéroports problématiques identifiés avec explication des problèmes
   et du traitement appliqué (conversion en NaN puis suppression)

2. POURQUOI HAVERSINE ? :
   - La Terre est une sphère, pas un plan plat
   - Les degrés de longitude ont une longueur variable selon la latitude
   - La distance euclidienne traverserait la Terre

3. AÉROPORT LE PLUS ÉLOIGNÉ DE CYUL :
   Résultat calculé avec justification géographique

4. TRACABILITÉ :
   Versions des bibliothèques et plateforme d'exécution

================================================================================
AIDE EXTERNE
================================================================================

Ce projet a été développé avec l'assistance d'un assistant IA pour :

- La structure des fichiers et dossiers du code
- Les docstrings et les commentaires
- La compréhension de certains concepts (formule de Haversine, CRS, GeoPandas)
- La validation des approches de nettoyage des données

Je RESTE ENTIÈREMENT RESPONSABLE DE :

- La compréhension de toutes les parties du code
- La validation des résultats obtenus
- La justification de tous les choix techniques
- La correction et l'exécution du script
