# Movie Recommendation System | Collaborative Filtering with SVD

## Project Overview

This project focuses on developing a personalized movie recommendation system using the **MovieLens 1M dataset**. The main objective is to analyze user-movie interactions, predict individual movie preferences, and generate personalized Top-N recommendations.

Two collaborative filtering approaches, BaselineOnly and Singular Value Decomposition (SVD), were implemented and evaluated to compare their recommendation performance.

## Objectives

- Explore and analyze user rating patterns and movie characteristics.
- Investigate user activity, movie popularity, and genre-based rating trends.
- Develop collaborative filtering recommendation models.
- Compare model performance using rating prediction and ranking evaluation metrics.
- Generate personalized Top-10 movie recommendations.

## Dataset

The project uses the [MovieLens 1M Dataset](https://grouplens.org/datasets/movielens/1m/), which contains approximately 1 million movie ratings.

**Dataset characteristics:**
- 1,000,209 ratings
- 6,040 unique users
- 3,883 movies
- Rating scale: 1–5

The dataset consists of two main files:

| File | Description |
|---|---|
| `ratings.dat` | User IDs, movie IDs, ratings, and timestamps |
| `movies.dat` | Movie IDs, titles, and genres |

## Technologies & Libraries

- **Python**
- **Pandas & NumPy** – Data manipulation and numerical operations
- **Matplotlib & Seaborn** – Data visualization and exploratory analysis
- **Scikit-Surprise** – Collaborative filtering and recommendation modeling
- **Jupyter Notebook** – Development and documentation

## Project Workflow

### 1. Data Loading and Preprocessing
- Loaded and inspected the MovieLens datasets.
- Checked missing values and duplicate records.
- Verified user-movie interactions and movie ID consistency.
- Merged ratings and movie metadata.

### 2. Exploratory Data Analysis (EDA)
- Analyzed rating distributions.
- Examined user rating activity.
- Identified the most frequently rated movies.
- Investigated the relationship between movie popularity and average ratings.
- Explored genre distributions and average genre ratings.

### 3. Recommendation Modeling

Two collaborative filtering models were developed:

**BaselineOnly**

A baseline recommendation algorithm that estimates ratings using user and item biases.

**Singular Value Decomposition (SVD)**

A matrix factorization algorithm that learns latent user and movie factors to capture underlying preference patterns.

The dataset was divided into training and test sets using an 80/20 split.

### 4. Model Evaluation

The models were evaluated using three metrics:

- **RMSE:** Measures the difference between predicted and actual ratings. Lower values indicate better performance.
- **Precision@10:** Measures the proportion of relevant movies among the top 10 recommendations.
- **Recall@10:** Measures the proportion of relevant test movies retrieved in the top 10 recommendations.

A rating threshold of 4.0 was used to define relevant movies.

## Results

| Evaluation Metric | BaselineOnly | SVD |
|---|---:|---:|
| RMSE ↓ | 0.9089 | **0.8743** |
| Precision@10 ↑ | 0.7391 | **0.7536** |
| Recall@10 ↑ | 0.6322 | **0.6393** |

### Key Findings

- SVD achieved a **3.81% reduction in RMSE** compared to BaselineOnly.
- SVD achieved higher Precision@10 and Recall@10 scores.
- The results indicate that matrix factorization provided a modest improvement in both rating prediction and recommendation ranking.
- A personalized Top-10 recommendation function was implemented to predict ratings for movies not included in a user's training interactions.

**Evaluation Note:** Precision@10 and Recall@10 were calculated using held-out test interactions as the candidate recommendation pool, rather than the entire movie catalog. Results should therefore be interpreted within this evaluation setting.

## Limitations & Future Improvements

Potential improvements include:

- Hyperparameter optimization using GridSearchCV.
- Experimenting with additional collaborative filtering algorithms.
- Incorporating movie genres through content-based filtering.
- Developing a hybrid recommendation system.
- Evaluating recommendations using a full-catalog ranking approach.
- Addressing cold-start problems for new users and movies.

## Project Structure

```text
movie-recommendation-system/
│
├── data/
│   ├── ratings.dat
│   └── movies.dat
│
├── movie_recommendation_system.ipynb
│
└── README.md
```

*Note: The data directory represents the expected local dataset structure. The MovieLens dataset may need to be downloaded separately.*

## Acknowledgements

Dataset provided by [GroupLens Research](https://grouplens.org/).

This project was developed as a collaborative learning project. 
