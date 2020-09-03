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

DATA INSIGHTS
sorpresa de las precipitaciones
uso de taxis por residentes más que por turistas



