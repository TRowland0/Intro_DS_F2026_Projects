# Project 2: What Makes a Movie a Blockbuster? <br>
## Project Overview <br>
This project explores the characteristics of blockbuster movies through exploratory data analysis and data visualization.
The analysis examines how genre, budget, revenue, profit, runtime, and return on investment (ROI) could correlate to movies with a blockbuster status. <br>
## Dataset Information <br>
- **Dataset:** What Makes a Movie a Blockbuster – 5000 Films
- **Source:** [Kaggle](https://www.kaggle.com/datasets/vedauv/what-makes-a-movie-a-blockbuster-5000-films)
- **Date Downloaded:** October 4th, 2026
- **Description:** The dataset contains information about 5,000 films,
-  spanning 1980–2024. Includes budget, revenue, ratings, genre, and a clear target variable blockbuster. <br>
This dataset contains 5,000 rows and 14 columns: <br>

### Dataset Columns

| Column | Description |
| --- | --- |
| `movie_id` | Unique identifier |
| `title` | Synthetic movie title (placeholder) |
| `year` | Release year (1980–2024) |
| `decade` | Decade label (1980s, 1990s, etc.) |
| `genre` | Primary genre |
| `runtime_min` | Runtime in minutes |
| `budget_usd` | Production budget (USD) |
| `revenue_usd` | Box office revenue (USD) |
| `profit_usd` | Revenue minus budget (USD) |
| `roi` | Return on investment |
| `rating` | Average rating (0–10) |
| `vote_count` | Number of votes |
| `popularity` | Popularity score |
| `blockbuster` | **Target:** 1 if hit, 0 otherwise | <br>
## Tools Utilized:
- Python
- pandas
- NumPy
- Jupyter Notebook
- Matplotlib
- Seaborn
## Key Findings
## Key Findings

In our study, we discovered that no single factor guaranteed blockbuster success.
Only one-third of movies in the highest budget quartile were classified as blockbusters.
Higher ROIs were associated with blockbuster status.
However, horror, the most popular genre and the genre with the highest ROI,
did not have the most blockbusters.
These findings suggest that multiple factors contribute to a movie's blockbuster success.

## Repository Contents
| File Type | Description |
| --- | --- |
| Jupyter Notebook (.ipynb) | Contains the Python code, statistical summaries, data visualizations, and interpretations developed throughout the project. |
| HTML File (.html) | A rendered version of the Jupyter Notebook to showcase the output of the code. |
| Movie_blockbuster Dataset (.csv) | The original dataset used to conduct the project. |
| README.md | Provides an overview of the project and an explanation of its parts. |

## Project Contributors
- **Taylor Rowland:** Designed the presentation, created the dataset overview, analyzed blockbuster distribution across genres, and visualized the distribution using a pie chart.
- **Journey Clark:** Selected the dataset and analyzed ratings and votes using a line graph and a histogram.
- **Madan Timilsina:** Introduced the presentation and analyzed the relationship between budget and ROI using bar graphs.
- **Etienne Isidore:** Concluded the presentation and analyzed the relationship between popularity and ROI, as well as genre popularity, using histograms.

