 # Social Media Engagement Analytics Using Python

A step-by-step data analysis project using Python, Pandas, and NumPy to explore social media post engagement. The notebook covers data import, cleaning, exploration, statistical summaries, visualizations, and findings.

## Project files

- `Social_Media_Engagement_Analytics_Solution.ipynb` — complete Jupyter notebook solution.
- `social_media_engagement_5000.csv` — source dataset used by the notebook.
- `social_media_engagement_cleaned.csv` — optional output created by the notebook's final save step.

## Dataset

The dataset contains 5,000 posts and 19 original columns, including post type, category, likes, comments, shares, watch time, impressions, posting date, follower count, verification status, device, sentiment, hashtags, and engagement rate.

The original CSV is available from the [dataset repository](https://github.com/GeethaGunasekaran1/Dataset_rep/blob/main/social_media_engagement_5000.csv).

## Requirements

Python 3.9 or later is recommended. Install the packages used by the notebook:

```bash
python -m pip install pandas numpy matplotlib seaborn plotly jupyter
```

## Run the analysis

1. Download or clone this project.
2. Keep the notebook and CSV in the same folder.
3. Start Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `Social_Media_Engagement_Analytics_Solution.ipynb`.
5. Run the cells from top to bottom.

The notebook loads the local CSV if it is present. Otherwise, it attempts to read the public CSV URL directly.

## Analysis workflow

1. Load the CSV with Pandas and inspect columns, dimensions, and data types.
2. Use NumPy arrays for basic numeric operations.
3. Parse dates and inspect missing values and duplicate rows.
4. Convert numeric fields, standardize categories, and handle invalid values.
5. Count hashtags and create engagement score and log-impression fields.
6. Explore categorical distributions, summary statistics, and correlations.
7. Compare engagement across post type, category, country, device, and sentiment.
8. Create Matplotlib, Seaborn, and interactive Plotly visualizations.
9. Summarize results and save a cleaned CSV if desired.

## Key findings

- Video posts have the highest **mean** engagement rate; image posts have the highest **median**.
- Food has the highest mean engagement rate by category; education has the highest category median.
- Brazil ranks highest by mean country engagement rate; UAE ranks highest by median.
- Age has almost no linear relationship with engagement rate in this dataset (correlation is approximately 0.01).
- Mobile posts have the highest average watch time.
- Negative sentiment has the highest mean engagement rate, while median rates are close across sentiment groups.

These comparisons are descriptive. Means can be affected by unusually high engagement-rate values, so the notebook also reports medians.

## Data limitations

- The `posted_at` field contains dates without time-of-day values. All entries parse to midnight, so the best hour for impressions cannot be determined from this dataset.
- The dataset does not document how `engagement_rate` was calculated. Confirm its definition before interpreting or removing outliers.
- No valid maximum for likes, comments, or shares is provided. The cleaning workflow flags impossible negative values without imposing arbitrary upper limits.

## Saving cleaned data

The final notebook cell can save the cleaned DataFrame:

```python
df1.to_csv("social_media_engagement_cleaned.csv", index=False)
```





