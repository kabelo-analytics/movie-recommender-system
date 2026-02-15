🎬 Movie Recommender System
Project Overview

This project focuses on building a movie recommendation system using collaborative filtering techniques.
The objective is to predict how users would rate movies they have not yet seen and to generate relevant movie recommendations.

The project is designed as a practical, end-to-end machine learning exercise to strengthen skills in:

Data exploration

Data preprocessing

Feature engineering

Recommender systems

Model evaluation

Building reproducible ML workflows

The main evaluation metric used is RMSE (Root Mean Squared Error).

Dataset

The dataset contains historical user ratings for movies along with supporting metadata such as movie titles and genres.

Core files used:

train.csv – userId, movieId, rating

test.csv – userId, movieId pairs for prediction

movies.csv – movieId, title, genres

Additional files such as tags, links, and genome scores are available and may be explored for future improvements, but are not required for the initial model.

Approach

The project follows a structured workflow:

Load and explore the data

Clean and prepare the ratings dataset

Build a simple baseline model

Train a collaborative filtering model using matrix factorization (SVD)

Tune model hyperparameters

Generate predictions for unseen user–movie pairs

The emphasis is on clarity, reproducibility, and learning rather than model complexity.

Models Used

Baseline model (global mean, user mean, movie mean)

Matrix Factorization using Singular Value Decomposition (SVD)

Evaluation metric:

RMSE

Folder Structure
movie-recommender-2026/
│
├── data/
│   └── raw/
│
├── notebooks/
│   ├── 01_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_baseline_model.ipynb
│   ├── 04_svd_model.ipynb
│
├── submissions/
│
├── README.md
└── requirements.txt

How to Run

Clone this repository

Create and activate a virtual environment

Install dependencies

pip install -r requirements.txt


Launch Jupyter Notebook

jupyter notebook


Open notebooks inside the notebooks folder and run in order.

Results

Baseline RMSE: (to be added)
SVD Model RMSE: (to be added)

Key Learnings

Understanding collaborative filtering

Applying matrix factorization for recommendations

Evaluating recommender system performance

Structuring an end-to-end ML project

Future Improvements

Incorporate content-based features (genres, tags)

Experiment with SVD++ and hybrid approaches

Add model ensembling

Author

Ingelosi
Data Analyst / Aspiring Data Scientist