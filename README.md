# Projet : Extraction et traitement de données textuelles — Data.gov.ma

## Objectif
Ce projet met en pratique trois tutoriels sur l'extraction de données textuelles, leur prétraitement et leur transformation en caractéristiques numériques. Les trois jeux de données proviennent du portail officiel **Data.gov.ma** et ont été fournis/téléchargés pour ce travail.

## Structure du projet

```text
Projet_Text_Extraction_Maroc/
├── notebooks/
│   ├── Tuto_1_Extraction_des_donnees.ipynb
│   ├── Tuto_2_Exploration_et_traitement.ipynb
│   └── Tuto_3_Conversion_en_features.ipynb
├── data/
│   ├── unites_mises_en_chantier_regions_detail.csv
│   ├── liste-des-e-services-de-l-ausy.csv
│   ├── liste-des-etablissements-publics-avril-2011-men-f.xls
│   ├── etablissements_publics_2011_converti.csv
│   ├── e_services_ausy_texte_traite.csv  (généré par le Tutorial 2)
│   └── generated/ (PDF, DOCX, JSON et HTML générés par le Tutorial 1)
├── requirements.txt
└── README.md
```

## Correspondance des données

| Tutorial | Jeu de données | Utilisation |
|---|---|---|
| 1 — Extraction | `unites_mises_en_chantier_regions_detail.csv` | Collecte CSV, extraction PDF/Word/JSON/HTML, regex, chaînes et scraping |
| 2 — Exploration et traitement | `liste-des-e-services-de-l-ausy.csv` | Nettoyage et prétraitement des descriptions en français |
| 3 — Conversion en features | `liste-des-etablissements-publics-avril-2011-men-f.xls` | Encodage, comptage, n-grammes, co-occurrences, TF-IDF et embeddings |

Le fichier `etablissements_publics_2011_converti.csv` est une copie UTF-8 du fichier XLS original pour faciliter sa lecture dans pandas. Le fichier XLS original est conservé dans `data/`.

## Sources officielles Data.gov.ma

1. **Unités mises en chantier au niveau national par région**  
   https://www.data.gov.ma/data/fr/dataset/unites-mises-en-chantier-au-niveau-national-par-region-ventile-par-typologie-et-par-categorie
2. **Liste des e-services de l'Agence Urbaine de Safi-Youssoufia**  
   https://www.data.gov.ma/data/fr/dataset/liste-des-e-services-de-l-agence-urbaine-de-safi-youssoufia
3. **Liste des établissements scolaires publics**  
   https://www.data.gov.ma/data/fr/dataset/liste-des-etablissements-scolaires-publics

Les jeux de données sont publiés sur Data.gov.ma sous la licence indiquée sur les fiches sources (ODbL).

## Installation

Ouvrir un terminal dans le dossier du projet, puis exécuter :

```bash
python -m pip install -r requirements.txt
```

Lancer Jupyter :

```bash
jupyter notebook
```

Ouvrir les notebooks dans l'ordre : Tutorial 1, Tutorial 2, puis Tutorial 3.

## Exécution

- Garder le dossier `notebooks/` et le dossier `data/` à leur place.
- Exécuter toutes les cellules de chaque notebook dans l'ordre : **Kernel > Restart & Run All**.
- Les fichiers  sont enregistrés dans `data/generated/` pour le Tutorial 1 et dans `data/` pour le Tutorial 2.
- Le scraping du Tutorial 1 tente d'abord la page Data.gov.ma 
- Pour une lemmatisation française complète dans le Tutorial 2, installer aussi le modèle spaCy français : `python -m spacy download fr_core_news_sm`. Sans ce modèle, le notebook indique explicitement qu'il utilise un dictionnaire de démonstration limité.

## Dépendances
Voir `requirements.txt`.

## Note sur la reproductibilité
Les notebooks sont enregistrés avec les sorties produites lors d'une exécution de contrôle dans l'environnement de préparation. Les versions locales de Python et des bibliothèques peuvent différer 
