* [Models](#Models)
* [Curious findings](#Curious-findings)

# Models
10 models were created. I evaluated the models in two ways:
- Plotting Actual vs Predicted values.
- Using a bar plot to compare the metrics: ``MAE``, ``RMSE``, ``R2`` and ``R (correlation)``.

### Best models
The best one is **Gradient Boosting Regressor**, followed by **Random Forest Regressor (using RandomizedSearchCV)** and **Random Forest (manually tunned)**.

-|MAE|RMSE|R2|R (Correlation)|training time
-|-|-|-|-|-|
Gradient Boosting|15.8|27.6|0.970|0.985|10min 43s
Random Forest_RandomizedSearchCV|15.6|31.0|0.962|0.981|4min 39s
Random Forest|15.9|31.7|0.961|0.980|10s|

It is worth to mention that their metrics are very close to each other but not their **training times**. So if this training time were an issue we could use the third model (Random Forest - manually tunned) and still obtain good results.

### Worst model
The **Linear Regression** model performed quite bad. Far away from the other 9 models.

### Baseline model
I must admit that I got surprised with the relatively good performance of the baseline model, a simple average!

### Visual summary of results
Below are the graphs for all 10 models.

![summary realVSpredicted](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Summary_RealVsPredicted.png)

![summary metrics](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Summary_Metrics2.png)

# Curious findings
The data analysis revealed these curious findings:
- **Precipitation does not affect taxi demand**. It does not matter if it is raining or not, people take the same taxis. This could mean that people in New York don´t walk long distances, they all use either public transport or taxi, so the rain does not affect to them.

is it raining?|pickups average
-|-
no|127
yes|131

- **Taxi demand decreases in Summer months**. This means that New Yorkers (leaving the city in Summer) are the main taxi clients. I would have thought that tourist (mainly arriving in Summer) were more inclined to take taxis while new yorkers public transport, but I was wrong.<br>
Note: This is my assumption. To confirm the point I would need to search when is turism peak season.

![pickups evolution over months](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_Evolution_Months.PNG)


