# Netflix Movies & TV Shows – ML & GenAI Clustering Capstone

## Project overview
An end-to-end exploratory analysis and unsupervised text-clustering project using the supplied Netflix Movies and TV Shows CSV (7,787 records, 12 source columns).

## Files
- `Netflix_ML_GenAI_Clustering_Capstone.ipynb` – main notebook.
- `NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv` – source dataset supplied separately.
- `Netflix_Capstone_Video_Explanation_RunSheet.md` – 18–20 minute video outline.
- `artifacts/` – generated locally when the notebook is run; contains TF-IDF, K-Means and SVD joblib artifacts.

## Run locally
1. Install Python 3.10+.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy joblib jupyter
   ```
3. Place the CSV beside the notebook.
4. Open the notebook and run all cells from top to bottom.

## Run in Google Colab
1. Upload/open the notebook in Colab.
2. Run cells from top to bottom.
3. When prompted, upload `NETFLIX MOVIES AND TV SHOWS CLUSTERING.csv`.

## Methods
- Data quality checks, cleaning and feature engineering.
- EDA for content type, country, genre, release/addition timelines, ratings and duration.
- Text cleaning and TF-IDF using title + listed_in + description.
- K-Means with Elbow and Silhouette analysis.
- Agglomerative Clustering on a reproducible TruncatedSVD sample.
- Silhouette Score, Davies–Bouldin Index, cluster terms and representative-title interpretation.
- Model persistence and unseen-input sanity check.

## Important scope and limitations
This is an unsupervised exploratory clustering prototype, not a production recommendation engine. There are no user interaction labels, watch-time outcomes or ratings in the supplied dataset. The notebook does not claim a live Azure ML deployment or a live Gemini integration; it documents a proposed deployment architecture. Add actual Azure/Gemini credentials and deployment code only in a secure environment if implementing those extensions.

## Before submission
- Run the notebook end-to-end and inspect all generated charts and metrics.
- Replace the author/team and GitHub placeholders in the notebook.
- Commit notebook, README and video run-sheet to GitHub. Do not commit API keys or private credentials.
- Record a 15–25 minute explanation video and enable reviewer access to the notebook, repository and video.
