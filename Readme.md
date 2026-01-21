# Predicting fencing bouts using XGBoost

A predictive model created using XGBoost, utilising the 'FIE Fencing Womens Foil' dataset.

Inspired by greencode:

[Greencode predicting sports](https://youtu.be/LkJpNLIaeVk?si=59lDB5z6uD-iGz2i)

## Model at a glance

### Elo score

Firstly, the elo score for each bout is calculated using the following formula:

<img src="assets/elo_expected_score_formula.png" alt="Alt text" width="300" />

Elo score measures a player's skill and updates afyer each macth based on the outcome and opponent's elo rating, making it a helpful feature when predicting winners.

<img src="assets/elo_score_update_formula.png" alt="Alt text" width="300" />

### Feature engineering

Points and age differences are computed and added to the dataframe, as well as a flag for winning.

To detemine the importance of each feature, a pairplot was visualised using seaborn to see the correlations between each feature:

<img src="assets/pairplot.png" alt="Alt text" width="1500" />

The plot shows the main driver of bout outcomes: fencers with higher elo scores than their opponent are more likely to win.

Raw elo rating are highly corelated and little beyond their difference, while age and other non-elo features show weak speration between wins and losses. 

The plot confirms relative skill dominates bout results.

### Model training

The dataframe is split into a 80:20 train and test split with the following hyperparamters and utilsing cross-entropy loss:

    n_estimators=300, 
    max_depth=4, 
    learning_rate=0.05,
    subsample=0.8, 
    colsample_bytree=0.8, 
  
### Evalutation

Training results are as follows:

    Accuracy: 0.732
    Log Loss: 0.535
    ROC-AUC: 0.807

The results indicate that the model is more capable than just randomly guessing (~50%), with a ROC-AUC of 0.81, indicating it ranks positive instances higher than negative ones 81% of the time.

There is still room for improvement, indicated by the loss, meaning the model isn’t perfectly confident in all its predictions and sometimes assigns probabilities that don’t fully match the actual outcomes.

As predicted, the relative elo metrics (Elo ratings and fencing points difference) are the primary drivers in predicting fencing bout outcomes, with a suprising contribution from age differences.

<img src="assets/feature_importance.png" alt="Alt text" width="600" />

