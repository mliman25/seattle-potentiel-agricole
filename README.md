# Détection de zones à fort potentiel commercial agricole à Seattle

Projet académique (**Master 2 Intelligence Artificielle et Big Data**) mené selon la méthodologie **CRISP-DM** pour une coopérative agricole simulée de l'État de Washington.

- **Professeur** : M. Babiga BIRREGAH
- **Équipe** :
  - KADANSAO Koboyo Lucien — Lead, Data Scientist
  - NAPO-NISSAO Rafia — Business Analyst, BI
  - MIDJIE Liman Romaric — Data Analyst *(responsable T2.1.2 et T3.1.1)*
  - HOUNAKEY Etonam Josias — Data Engineer
  - KOMBATE Gountande — Data Scientist, Analyste géospatial

## Contenu du dépôt

- [`J2_T2_1_2_Description_Donnees.ipynb`](J2_T2_1_2_Description_Donnees.ipynb) : **Jalon 2 — Tâche T2.1.2 (`Describe Data`)**, notebook pédagogique décrivant les formats, volumes, granularités, clés candidates et variables des **9 jeux de données** du projet (avec 5 graphiques embarqués, exécuté sans erreur sous Python 3.13).
- [`J3_T3_1_1_Select_Data.ipynb`](J3_T3_1_1_Select_Data.ipynb) : **Jalon 3 — Tâche T3.1.1 (`Select Data`)**, notebook pédagogique de sélection des lignes et variables utiles aux hypothèses H1–H6 (362 → 51 colonnes, 132 secteurs terrestres de Seattle, 3 graphiques embarqués, export vers `data_selected/`, exécuté sans erreur sous Python 3.13).
- `.gitignore` : exclut les fichiers de données brutes volumineux et les documents locaux.

## Sources de données attendues en local

Les fichiers de données brutes ne sont pas versionnés dans Git (taille totale > 200 Mo). Pour réexécuter le notebook, placez les 9 sources suivantes dans le même dossier que le `.ipynb` :

| Source | Format | Lignes | Colonnes | Granularité |
|---|---|---:|---:|---|
| `listings.csv` | CSV UTF-8 | 3 818 | 92 | 1 annonce Airbnb |
| `calendar.csv` | CSV UTF-8 | 1 393 570 | 4 | 1 annonce × 1 jour |
| `reviews.csv` | CSV UTF-8 | 84 849 | 6 | 1 avis voyageur |
| `U.S.-Farmers-Markets.csv` | CSV (Wolfram) | 8 677 | 59 | 1 marché agricole |
| `food_access_2015_washington.csv` | CSV UTF-8 | 1 455 | 147 | 1 secteur de recensement |
| `Historical SNAP Retailer Locator Data 2005-2025.csv` | CSV UTF-8 BOM | 703 441 | 15 | 1 autorisation SNAP |
| `acs_2015_king.csv` | CSV UTF-8 | 398 | 9 | 1 secteur de recensement |
| `tl_2016_53_tract.shp` *(+ satellites)* | Shapefile ESRI | 1 458 | 13 | 1 polygone secteur |
| `tl_2016_53_place.shp` *(+ satellites)* | Shapefile ESRI | 626 | 17 | 1 ville / localité |

## Prérequis et exécution

- **Python 3.13** (ou version compatible avec `geopandas`)
- Bibliothèques utilisées : `pandas`, `geopandas`, `matplotlib`, `jupyter`

```bash
pip install pandas geopandas matplotlib jupyter
jupyter notebook J2_T2_1_2_Description_Donnees.ipynb
jupyter notebook J3_T3_1_1_Select_Data.ipynb
```
