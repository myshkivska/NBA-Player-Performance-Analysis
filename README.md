# NBA Player Performance Analysis

Exploratory data analysis and feature engineering of historical NBA player statistics using Python.

## Project Overview

This project explores NBA player and season statistics to identify patterns in player performance, career stages, scoring, playing time, efficiency, and changes across different NBA eras.

The analysis combines exploratory data analysis (EDA), data visualization, manual feature engineering, and automated polynomial feature generation.

## Datasets

The project uses three datasets:

* `player_data.csv` — general player information and career history
* `Players.csv` — player height, weight, college, birthplace, and birth year
* `Seasons_Stats.csv` — season-level NBA statistics including points, assists, rebounds, PER, Win Shares, VORP, and other performance metrics

## Feature Engineering

New features created during the analysis include:

* `PTS_per_game` — points per game
* `AST_per_game` — assists per game
* `TRB_per_game` — rebounds per game
* `MP_per_game` — minutes played per game
* `career_stage` — Young, Prime, Veteran, or Old
* `scoring_level` — Low, Medium, High, or Star
* `efficiency_score` — combined PER, Win Shares, and VORP

Polynomial features are also generated automatically using `PolynomialFeatures` from Scikit-learn.

## Analysis

The notebook explores:

1. Number of records across NBA seasons
2. Scoring performance across career stages
3. Top 10 players by assists
4. Top 10 players by rebounds
5. Player age distribution
6. PER distribution by position
7. Average points per game over time
8. Relationship between playing time and scoring
9. Playing time across career stages
10. Distribution of players by career stage
11. Correlations between major performance metrics
12. Average player weight across generations

## Technologies

* Python
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Skills Demonstrated

* Data cleaning and preprocessing
* Exploratory Data Analysis
* Feature engineering
* Data aggregation with Pandas
* Statistical analysis
* Data visualization
* Correlation analysis
* Polynomial feature generation
