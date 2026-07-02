# Analyse de la popularité musicale mondiale

Projet réalisé dans le cadre du cours **Traitement de données** de M1 Sciences Cognitives, parcours **Intelligence Artificielle**, à l'Université de Lorraine.

Encadrant : **Mathieu D'Aquin**

---

## Présentation

Ce projet analyse la popularité des artistes musicaux à travers le monde à partir de deux jeux de données issus de [Kaggle](https://www.kaggle.com/datasets/pieca111/music-artists-popularity) et de MusicBrainz. L'objectif est de répondre à trois questions de recherche :

1. Peut-on vérifier l'existence d'un **pic significatif de popularité de la musique britannique** à certaines périodes ?
2. D'autres pays ont-ils connu des **pics de popularité similaires** ?
3. Quels **facteurs socio-économico-culturels** pourraient expliquer ces pics ?

---

## Données

Deux fichiers CSV sont nécessaires (à télécharger depuis Kaggle et à placer à la racine du projet) :

| Fichier | Source | Contenu |
|---------|--------|---------|
| `artists.csv` | [Kaggle – Music Artists Popularity](https://www.kaggle.com/datasets/pieca111/music-artists-popularity) | 1,4M artistes — nom, pays, tags, auditeurs Last.fm, scrobbles |
| `dates_artists.csv` | MusicBrainz | 2,4M artistes — mbid, nom, date de début, date de fin |

### Description des colonnes principales (`artists.csv`)

- `mbid` — identifiant unique MusicBrainz
- `artist_mb` / `artist_lastfm` — nom de l'artiste (MusicBrainz / Last.fm)
- `country_mb` / `country_lastfm` — pays d'origine
- `tags_mb` / `tags_lastfm` — genres et étiquettes
- `listeners_lastfm` — auditeurs uniques (Last.fm)
- `scrobbles_lastfm` — écoutes totales (Last.fm)
- `ambiguous_artist` — booléen indiquant un homonyme

---

## Méthodologie

```
1. Chargement      → Import des deux CSV (pandas)
2. Préparation     → Nettoyage, conversion de types, valeurs manquantes
3. Fusion          → Jointure sur 'mbid', consolidation des colonnes redondantes
4. Nettoyage       → Suppression outliers (Z-score > 3), clip dates à 2024,
                     estimation des dates manquantes (±15 ans)
5. Analyse         → Agrégation par pays et décennie, visualisations
6. Conclusion      → Réponses aux 3 questions de recherche
```

### Pipeline de nettoyage

- Fusion des colonnes `artist_mb` / `artist_lastfm` / `name` → `artiste`
- Fusion des colonnes `country_mb` / `country_lastfm` → `country`
- Fusion des colonnes `tags_mb` / `tags_lastfm` → `tags`
- Dates manquantes estimées par ±15 ans (durée de popularité moyenne d'un groupe)
- Suppression des lignes sans date du tout (1,4M → 299K entrées utilisables)
- Suppression des artistes ambigus (homonymes)
- Suppression des outliers (Z-score > 3) sur `listeners_lastfm` et `scrobbles_lastfm`

---

## Résultats

### Question 1 — Pic de la musique britannique

Pic confirmé entre les **années 1980 et 2000**, avec un maximum vers 2000 en nombre d'auditeurs uniques et d'écoutes totales.

### Question 2 — Autres pays

| Rang | Pays | Décennie du pic |
|------|------|-----------------|
| 1 | États-Unis | 2000 |
| 2 | Royaume-Uni | 2000 |
| 3 | Allemagne | 1990 |
| 4 | Japon | 2000 |

### Question 3 — Facteurs explicatifs

- **Royaume-Uni (1980–2000)** : punk, new wave, post-punk, culture de clubs, émissions TV (Top of the Pops)
- **Allemagne (1990)** : réunification allemande, essor de la techno et de la musique électronique, Berlin comme centre mondial
- **États-Unis (2000)** : domination du rap/R&B/pop, expansion des plateformes de musique numérique

---

## Installation

```bash
pip install pandas matplotlib seaborn statsmodels
```

Puis télécharger les données depuis Kaggle et les placer à la racine du projet, puis lancer le notebook :

```bash
jupyter notebook Projet_TDD_Onur_ARSLAN.ipynb
```

---

## Librairies utilisées

- [pandas](https://pandas.pydata.org/) — manipulation et fusion des données
- [matplotlib](https://matplotlib.org/) — visualisations
- [seaborn](https://seaborn.pydata.org/) — graphiques statistiques
- [statsmodels](https://www.statsmodels.org/) — analyses statistiques
