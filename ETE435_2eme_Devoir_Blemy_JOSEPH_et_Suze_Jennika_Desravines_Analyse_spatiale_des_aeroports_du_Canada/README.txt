================================================================================
ETE435 - Devoir 2 - Analyse spatiale des aéroports du Canada
================================================================================

Cours : ETE435 - Géoinformatique
Étudiant : Blemy JOSEPH - Suze Jennika Desravines
Professeur : Paul CELICOURT
Date de remise : 29 juin 2026

================================================================================
DESCRIPTION DU DEVOIR
================================================================================

Ce notebook implémente une classe Aeroports pour manipuler et analyser
les données géospatiales des aéroports canadiens.

Fonctionnalités:
    1. Chargement et nettoyage des données (coordonnées valides)
    2. Création d'un LineString (parcours) reliant 3 aéroports
    3. Création d'un Polygon (zone) à partir des mêmes points
    4. Vérification si un aéroport aléatoire se trouve dans le polygone
    5. Affichage interactif avec Folium
    6. Export des résultats (GeoJSON, CSV, rapport JSON, GPKG)

================================================================================
STRUCTURE DU PROJET
================================================================================

ETE435_2eme_Devoir_Blemy_JOSEPH_Analyse_spatiale_des_aeroports_du_Canada/
├── README.txt
├── environment.yml
├── notebooks/
│   └── ETE435_Devoir2_Aeroports_Blemy_JOSEPH.ipynb.ipynb
├── data/
│   ├── raw/
│   │   └── airports_canada_chcl.csv
│   └── processed/
│       └── cleaned_airports.csv
├── outputs/
│   ├── geojson/
│   │   ├── selected_airports.geojson
│   │   ├── linestring.geojson
│   │   └── polygon.geojson
│   ├── maps/
│   │   └── spatial_analysis.html
│   └── gpkg/
│       └── spatial_analysis.gpkg
└── reports/
    └── cleaning_report.json

================================================================================
INSTALLATION ET CONFIGURATION
================================================================================

Prérequis :
- Python 3.9 
- Conda avec canal conda-forge

CRÉATION DE L'ENVIRONNEMENT VIRTUEL :

Avec Conda  :
    conda create -n geo_informatique_env python=3.9
    conda activate geo_informatique_env
    conda install -c conda-forge folium geopandas pandas numpy shapely jupyter

LANCEMENT DU NOTEBOOK :
    cd cheminDuDossier
    jupyter notebook ETE435_Devoir2_Aeroports_Blemy_JOSEPH.ipynb

================================================================================
BIBLIOTHÈQUES UTILISÉES
================================================================================

Bibliothèque    Version    Canal         Utilité
-------------- ---------- ------------- ------------------------------------
folium         0.20.0     conda-forge   Cartes interactives
geopandas      1.0.1      conda-forge   Données géospatiales et exports
geopandas-base 1.0.1      conda-forge   Base de geopandas
numpy          2.0.1      conda-forge   Calculs numériques (support)
numpy-base     2.0.1      conda-forge   Base de numpy
pandas         2.3.3      conda-forge   Manipulation des données tabulaires
shapely        2.0.6      conda-forge   Géométries (Point, LineString, Polygon)

Bibliothèques standard (sans version spécifique) :
- os      : Opérations sur les dossiers et fichiers
- json    : Export du rapport de nettoyage
- warnings: Suppression des avertissements
- random  : Sélection aléatoire des aéroports
- typing  : Type hints pour les fonctions

================================================================================
DÉROULEMENT DU TRAITEMENT
================================================================================

Le notebook exécute les étapes suivantes :

+-------+--------------------------------+--------------------------------------+
| Étape | Description                    | Résultat                             |
+-------+--------------------------------+--------------------------------------+
| 1     | Création structure dossiers    | Dossiers data/, outputs/, reports/   |
| 2     | Importation bibliothèques      | 11 bibliothèques chargées            |
| 3     | Définition classe Aeroports    | 12 méthodes implémentées             |
| 4     | Chargement données brutes      | 417 lignes                           |
| 5     | Nettoyage des données          | 352 lignes valides (84.4%)           |
| 6     | Création du GeoDataFrame       | CRS EPSG:4326                        |
| 7     | Sélection 3 aéroports aléatoires| random.seed(42) pour reproductibilité|
| 8     | Création du LineString         | Parcours reliant les 3 points        |
| 9     | Création du Polygon            | Zone fermée à partir des 3 points    |
| 10    | Test spatial                   | Vérification appartenance            |
| 11    | Export des résultats           | GeoJSON, GPKG, CSV, JSON             |
| 12    | Affichage carte interactive    | Carte Folium sauvegardée en HTML     |
+-------+--------------------------------+--------------------------------------+

================================================================================
FICHIERS DE SORTIE
================================================================================

Fichier                                   Format        Description
---------------------------------------- ------------- ------------------------------------
cleaned_airports.csv                     CSV           Données nettoyées (352 aéroports)
selected_airports.geojson                GeoJSON       3 aéroports sélectionnés
linestring.geojson                       GeoJSON       Parcours (LineString)
polygon.geojson                          GeoJSON       Zone (Polygon)
spatial_analysis.html                    HTML          Carte interactive Folium
spatial_analysis.gpkg                    GeoPackage    Toutes les couches spatiales
cleaning_report.json                     JSON          Rapport détaillé du nettoyage

================================================================================
RÉSULTATS CLÉS
================================================================================

- Lignes initiales   : 417
- Lignes supprimées  : 65
- Lignes valides     : 352
- Taux de conservation : 84.4%
- Aéroports sélectionnés : 3 (aléatoires, seed=42)
- Polygone valide    : Oui (is_valid = True)
- Tous les exports   : Réussis

================================================================================
DÉTAIL DU NETTOYAGE
================================================================================

Type d'anomalie                     Nombre   Traitement
----------------------------------- -------- --------------------------------
Coordonnées manquantes (NaN)        56       Lignes supprimées
Latitude invalide (-50.567)         5        Lignes supprimées
Longitude invalide (0)              0        Aucune suppression
Hors limites du Canada              2        Lignes supprimées
Autres erreurs                      2        Lignes supprimées
----------------------------------- -------- --------------------------------
TOTAL SUPPRIMÉ                      65

CRITÈRES DE VALIDATION DES COORDONNÉES :
- Latitude : entre 41° et 83° (limites géographiques du Canada)
- Longitude : entre -141° et -52°
- Pas de valeur manquante (NaN)
- Pas de valeur sentinelle -50.567
- Pas de longitude égale à 0

================================================================================
QUESTIONS DE RÉFLEXION
================================================================================

1. ANALYSE DES ANOMALIES :
   - 56 lignes avec coordonnées manquantes (NaN) : ces lignes ne contiennent
     ni latitude ni longitude, impossible de les géolocaliser
   - 5 lignes avec valeur sentinelle -50.567 : YVR, YOW, YHZ, YYT, YQX
   - 2 lignes hors limites géographiques du Canada
   - 2 lignes avec autres erreurs de conversion
   
   Traitement : Suppression systématique de toutes les lignes invalides
   pour garantir la qualité de l'analyse spatiale.

2. SÉLECTION AUTOMATIQUE DES AÉROPORTS :
   - Utilisation de random.sample() sur le GeoDataFrame nettoyé
   - random.seed(42) fixé pour garantir la reproductibilité des résultats
   - Sélection de 3 aéroports distincts

3. CRÉATION DU LINESTRING ET DU POLYGONE :
   - LineString : connexion simple des points dans l'ordre des indices
   - Polygon : fermeture automatique en ajoutant le premier point à la fin
   - Vérification de la validité du polygone avec polygon.is_valid

4. VÉRIFICATION SPATIALE :
   - Méthode polygon.contains(point) de Shapely
   - Retourne True si le point est à l'intérieur ou sur la bordure
   - Retourne False si le point est à l'extérieur

================================================================================
ENVIRONNEMENT D'EXÉCUTION
================================================================================

- Système d'exploitation : Windows / Linux / macOS (indépendant)
- Plateforme : Jupyter Notebook
- Langage : Python 3.9+
- Canal Conda : conda-forge
- Graine aléatoire : random.seed(42) pour reproductibilité

Détails des paquets Conda :
+------------------+----------+----------------+
| Bibliothèque     | Version  | Canal          |
+------------------+----------+----------------+
| folium           | 0.20.0   | conda-forge    |
| geopandas        | 1.0.1    | conda-forge    |
| geopandas-base   | 1.0.1    | conda-forge    |
| numpy            | 2.0.1    | conda-forge    |
| numpy-base       | 2.0.1    | conda-forge    |
| pandas           | 2.3.3    | conda-forge    |
| shapely          | 2.0.6    | conda-forge    |
+------------------+----------+----------------+

================================================================================
AIDE EXTERNE
================================================================================

Ce projet a été développé avec l'assistance d'un assistant IA pour :

- La structure des fichiers et dossiers du code
- Les docstrings et les commentaires
- La compréhension de certains concepts (CRS, GeoPandas, Shapely)
- La validation des approches de nettoyage des données

JE RESTE ENTIÈREMENT RESPONSABLE DE :

- La compréhension de toutes les parties du code
- La validation des résultats obtenus
- La justification de tous les choix techniques
- La correction et l'exécution du script


================================================================================
Blemy JOSEPH et Suze Jennika Desravines - ETE435 Géoinformatique - Hiver 2026
================================================================================