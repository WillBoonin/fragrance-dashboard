# Fragrance Finder: A Fragrance Recommendation Dashboard

A Streamlit app that recommends fragrances from a catalog of **24,000+ perfumes**, based on the ones you already own or love and on the notes, accords, seasons and occasions you prefer. Each recommendation comes with a one-line explanation of why it was picked.

**Tech:** Python, pandas, scikit-learn (TF-IDF, cosine similarity), SciPy, Streamlit, Altair

## What it does

| Tab | What you can do |
|---|---|
| **My Collection** | Search the catalog by name or brand and add the fragrances you own. Your collection is saved in the page link, so you can bookmark or share it. |
| **Preferences** | Choose "similar to my collection" or "something different", pick notes and accords you love or want to avoid, and filter by season, occasion, gender label, minimum rating and minimum number of ratings. |
| **Recommendations** | See your top 10 matches, each with an explanation in the form *"Shares [notes] with [a fragrance you own]; has your picks: [notes]; rated [x.xx] by [n] people."* |
| **Explore** | Charts of the most common accords and the top-rated brands (vote-weighted), plus a note breakdown (top, heart, base) for any fragrance. |

## How the recommender works

1. **Feature vectors.** Each fragrance becomes one vector built from:
   - **TF-IDF over its notes**, so rare, distinctive notes (e.g. *saffron*) count more than common ones (e.g. *musk*).
   - **Rank-weighted main accords**: the strongest accord gets weight 1.0, then 0.8, 0.6, 0.45 and 0.3.

   The two parts are weighted, joined and L2-normalized, so a dot product between two vectors gives their cosine similarity.
2. **Scoring.** Every candidate gets a blended score:
   - **60% similarity**: its highest cosine similarity to anything in your collection (inverted in "something different" mode)
   - **20% preference match**: the share of your chosen notes and accords that it contains
   - **20% rating**: a Bayesian, vote-count-adjusted rating, so a 4.9 from 30 votes doesn't beat a 4.5 from 20,000

   If a component isn't available (e.g. an empty collection), the remaining weights are rescaled.
3. **Filters.** Hard filters remove fragrances you already own, ones with notes you want to avoid, and ones outside your season, occasion, gender and rating settings.
4. **Explanations.** For each pick, the app finds the closest fragrance in your collection and lists their most distinctive shared notes, ranked by IDF.

## Data

Two Fragrantica datasets from Kaggle, joined on the fragrance URL:

| File | Rows | Used for |
|---|---|---|
| `fra_cleaned.csv` | 24,063 | Base table: structured top/heart/base notes, 5 ranked main accords, rating, vote count, year, country, perfumer |
| `fra_perfumes.csv` | 70,103 | Properly cased display names (pre-extracted into `fra_names.csv` by `prepare_data.py`) |

**Cleaning and feature work** (`data_loader.py`, `seasons.py`):
- Parsed a semicolon-separated, cp1252-encoded file with decimal-comma ratings.
- Joined the two files on lowercased URLs (every one of the 24,063 base rows matched).
- Split names that were glued together (e.g. `"Eclipse 1996 Oriflamefor women"` → name `Eclipse 1996`, brand `Oriflame`) by stripping the gender suffix and matching the brand slug.
- The data has no season or occasion columns, so these are **estimated from each perfume's main accords**: every accord votes for the seasons and occasions it suits, stronger accords count more, and a label is kept if it scores at least 60% of the top label.
- Treated `"unknown"` perfumers as missing, and made labels unique where name, brand and year repeat.

Limits: the data has no price, longevity or sillage, so the app has no filters for them.

## Run it locally

```bash
git clone https://github.com/WillBoonin/fragrance-dashboard.git
cd fragrance-dashboard
pip install -r requirements.txt
streamlit run app.py
```

The app reads only `FragranceData/fra_cleaned.csv` and `FragranceData/fra_names.csv`, both of which are in the repo. `fra_perfumes.csv` (32 MB) is only needed to rebuild `fra_names.csv` with `python prepare_data.py`.

## Project structure

```
fragrance-dashboard/
├── app.py               # Streamlit UI: Collection, Preferences, Recommendations, Explore tabs
├── recommender.py       # feature vectors, scoring, filters and explanations
├── data_loader.py       # reads, cleans and joins the CSVs (cached)
├── seasons.py           # accord → season / occasion estimates
├── collection_store.py  # saves the collection in the page URL (and a local JSON file)
├── prepare_data.py      # one-off: extracts display names from the large perfumes file
├── requirements.txt
└── FragranceData/
    ├── fra_cleaned.csv
    └── fra_names.csv
```
