# 🎶 Music Recommender

A content-based music recommendation system that suggests similar songs based on lyrical content. Built with **TF-IDF vectorization** and **cosine similarity**, and served through a simple **Streamlit** web app.

## How It Works

1. Song lyrics are cleaned (punctuation removed, lowercased, tokenized, stopwords removed) using **NLTK**.
2. Cleaned lyrics are vectorized with **TF-IDF** (`scikit-learn`).
3. **Cosine similarity** is computed between all songs based on their TF-IDF vectors.
4. Given a song, the app looks up its similarity scores against every other song and returns the top matches.

## Project Structure

```
MUSIC-RECOMMENDER-main/
├── requirements.txt
├── start_app.txt
├── src/
│   ├── spotify_millsongdata.csv
│   ├── preprocess.py
│   ├── recommend.py 
│   └── main.py
└── Music_Recommendation_System_using_Python_code_prep_2.ipynb   # Exploratory Notebook 
```

## Dataset

`spotify_millsongdata.csv` contains song lyrics with the columns `artist`, `song`, `link`, and `text`. Since the full dataset is large, `preprocess.py` samples **10,000 rows** for processing to keep things fast — you can adjust the `.sample(10000)` line to use more or fewer rows.

## Setup & Usage

**Requirements:** Python 3.8+

1. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Preprocess the data** (run once, or whenever the dataset changes)
   ```bash
   cd src
   python preprocess.py
   ```
   This downloads the required NLTK corpora (`punkt`, `stopwords`), cleans the lyrics, builds the TF-IDF matrix and cosine similarity matrix, and saves three files to `src/`:
   - `df_cleaned.pkl`
   - `tfidf_matrix.pkl`
   - `cosine_sim.pkl`

3. **Run the app**
   ```bash
   streamlit run main.py
   ```
   Then open the local URL Streamlit prints (usually `http://localhost:8501`).

> All three steps are also captured in `start_app.txt` for quick reference.

## Using the App

1. Select a song from the dropdown list.
2. Click **Recommend Similar Songs**.
3. View a table of the top 5 most lyrically-similar songs (artist + title).

## Tech Stack

| Component | Library |
|---|---|
| Web app | Streamlit |
| Data handling | pandas |
| Text vectorization & similarity | scikit-learn |
| Text preprocessing | NLTK |
| Model persistence | joblib |

## Notes & Possible Improvements

- Recommendations are based purely on **lyrical text similarity**, not audio features, genre, or popularity.
- The dataset is randomly sampled each time `preprocess.py` runs, so results can vary between runs unless a random seed is set.
- Logs from preprocessing and recommendation steps are written to `preprocess.log` and `recommend.log` in `src/`.
- Potential enhancements: cache the sampled dataset with a fixed seed, add audio-feature-based recommendations, or deploy the app (e.g., Streamlit Community Cloud).
