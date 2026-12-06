# NFL Playoff Prediction Model

Machine learning pipeline to predict NFL playoff game outcomes for the 2025-26 Season using regular-season play-by-play data.

## Author
Ayaan Nihal

## Goal
Use 2025 NFL regular-season play-by-play data to build a team-level prediction model for postseason matchups. Evalutation done 
with number of games predicted correctly.

## Steps
- Loaded and cleaned 2025 NFL play-by-play data
- Filtered regular-season games for training data
- Aggregated play-level data into team-level offensive, defensive, and special teams statistics
- Engineered matchup-based feature differentials by subtracting away-team statistics from home-team statistics
- Trained a Logistic Regression model to predict whether the home/higher-seeded team would win
- Generated win probabilities for each playoff matchup

## Features Engineered
Key features included:
- Win rate
- Plays per game
- Points per drive
- Points allowed per drive
- Yards per play
- Yards allowed per play
- Third-down conversion rate
- Third-down conversion rate allowed
- Sack rate allowed
- Sack rate forced
- Red-zone touchdown rate
- Red-zone touchdown rate allowed
- Turnovers committed per drive
- Turnovers forced per drive
- Explosive play rate
- Explosive play rate allowed
- Negative play rate
- Starting field position
- Field goal percentage
- Punts per drive

## Model
The final model used Logistic Regression to estimate win probabilities for postseason games based on team-stat differentials.

## Results
11/13 Postseason Games correctly predicted:
-  4/6 Wild Card accuracy
-  4/4 Divisional accuracy
- 2/2 Conference Championship accuracy
- Correctly identified the Super Bowl winner
<img src = "results.jpeg" width = 800>

## Data Sources
Dataset derived from <a href = "https://github.com/nflverse/nflverse-data/releases/download/pbp/play_by_play_2025.csv.gz"/>nflverse</a>

## Implementation Note:
Upon revisiting this project (12/05/26), I identified an implementation oversight in which standardized features were calculated but not passed into the Logistic Regression model during training. The reported results reflect the original un-scaled model's predictions.

Over the past year, I have learned a lot about machine learning, statistical modeling, and mathematical optimization, and I hope to continue building upon this knowledge as I go forward.

In my upcoming 2026–27 NFL Postseason Prediction project, I hope to incorporate concepts I have learned in my ECE 532 (Matrix Methods in Machine Learning) class and projects through the Sports Analytics Club, through potential improvements, including:

- Proper feature standardization

- Gradient descent and mathematical optimization

- Regularization and dimensionality reduction techniques (PCA)

- Additional evaluation metrics, including Brier Score, Precision, Recall, and F1 Score

- Exploration and comparison of different machine learning models

- Benchmarking my model's predicted win probabilities and predictive performance against established sports analytics organizations (e.g., ESPN, Opta, PFF, and CBS Sports) through web scraping, automated data collection, and comparative statistical analysis

I look forward to applying what I have learned, improving upon my previous work, and continuing to grow as a data scientist.

Stay tuned!
