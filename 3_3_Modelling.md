***This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Modelling_01.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Modelling_01.ipynb).***

In this notebook I study different predictive models. As the target variable is number of ``pickups``, I will use **regression** models.<br>

First, I will create a baseline model by calculating the average of pickups per zone and per hour.
After that, I will use some regression models to compare with the baseline model and select the best one.
Finally I will pack de model using ``pickle`` so I can use it in the front end.

* [0_Create helper functions](#0_Create-helper-functions): this helper functions will help me explore metrics and run the whole code quickly if I need to do several iterations.
    * [``split_data()``](#split_data)
    * [``plot_real_vs_pred()``](#plot_real_vs_pred)
    * [``get_metrics()``](#get_metrics)
    * [``compare_model_metrics()``](#compare_model_metrics)
* [1_Import dataset and select features](#1_Import-dataset-and-select-features)
* [2_Split data](#2_Split-data)
* 3_Models
    * [3_1_First approach: simple models](#3_1_First-approach:-simple-models)
        * [Baseline model](#Baseline-model)
        * [Linear Regression](#Linear-Regression)
        * [K Nearest Neighbour Regressor](#K-Nearest-Neighbour-Regressor)
        * [Decision Tree Regressor](#Decision-Tree-Regressor)

    * [3_2_Second approach: using GridSearchCV](#3_2_Second-approach:-using-GridSearchCV)
        * [K Nearest Neighbour Regressor_GridSearchCV](#K-Nearest-Neighbour-Regressor_GridSearchCV)
        * [Decision Tree Regressor_GridSearchCV](#Decision-Tree-Regressor_GridSearchCV)

    * [3_3_Third approach: using Ensemble](#3_3_Third-approach:-using-Ensemble)
        * [K Nearest Neighbour Regressor_Bagging](#K-Nearest-Neighbour-Regressor_Bagging)
        * [Random Forest Regressor](#Random-Forest-Regressor)
        * [Random Forest Regressor_GridSearchCV](#Random-Forest-Regressor_GridSearchCV)
        * [Gradient Boosting Regressor](#Gradient-Boosting-Regressor)
* [4_Check if there is overfitting](#4_Check-if-there-is-overfitting)
* [5_Pack model with Pickle](#5_Pack-model-with-Pickle)


# 0_Create helper functions
## ``split_data()``
This function use ``sklearn.model_selection.train_test_split`` to split the data into:
- Train: 60%
- Validation: 20% (to validate training)
- Test: 20% (to validate the model)

```python
def split_data(X,y):
    valSize = 0.25 #0.8 * 0.2 = 0.2
    testSize = 0.2

    # Split TRAIN-TEST
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=1)

    # Split TRAIN-VALIDATION
    X_train, X_val, y_train, y_val = train_test_split(X_train, y_train, test_size=valSize, random_state=1)
    
    
    print('X_train: {0} ({1}%)'.format(X_train.shape[0], (X_train.shape[0]/X.shape[0])*100))
    print('y_train: {0} ({1}%)'.format(y_train.shape[0], (y_train.shape[0]/X.shape[0])*100))

    print('X_val: {0} ({1}%)'.format(X_val.shape[0], (X_val.shape[0]/X.shape[0])*100))
    print('y_val: {0} ({1}%)'.format(y_val.shape[0], (y_val.shape[0]/X.shape[0])*100))

    print('X_test: {0} ({1}%)'.format(X_test.shape[0], (X_test.shape[0]/X.shape[0])*100))
    print('y_test: {0} ({1}%)'.format(y_test.shape[0], (y_test.shape[0]/X.shape[0])*100))
    
    return X_train, X_val, X_test, y_train, y_val, y_test
```

## ``plot_real_vs_pred()``
Bar plot to visually compare real vs predicted values.<br>
Inputs: ``model name``, ``'y' real values``, ``'y' predicted values``

```python
def plot_real_vs_pred(model_name, y_real, y_pred):
    plt.style.use('ggplot')
    reg_real_vs_pred = pd.DataFrame({'Actual': y_real, 'Predicted': y_pred})
    reg_real_vs_pred = reg_real_vs_pred.head(40)
    reg_real_vs_pred.plot(kind='bar', title='MODEL: '+model_name, figsize=(16,5))
    plt.show()
```

## ``get_metrics()``
It calculates relevant metrics all at once.<br>
Inputs: ``model name``, ``real target values``, ``predicted values``.  
Outputs: ``model name``, ``MAE``, ``RMSE``, ``R2``, ``R (correlation)``

```python
def get_metrics(model_name, y_real, y_pred):
    from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
    
    # MAE: same units as target variable. It is more robust to outliers
    MAE = mean_absolute_error(y_real, y_pred)

    # RMSE: same units as target variable
    RMSE = np.sqrt(mean_squared_error(y_real, y_pred))
    
    # R^2
    R2 = r2_score(y_real, y_pred)
    
    # Correlation
    R = np.corrcoef(y_real, y_pred)[0][1]
    
    print('MODEL: ', model_name)
    print('MAE: ', MAE)
    print('RMSE: ', RMSE)
    print('R^2 (Coefficient of determination): ', R2)
    print('R (Correlation coefficient): ', R)
    
    return model_name, MAE, RMSE, R2, R
```

## ``compare_model_metrics()``
Given a list of ``'model_metrics'``, obtained from the function ``get_metrics()``, this function creates several bar plots to compare metrics from different models and choose the best one.

```python
def compare_model_metrics(mod_metric_list):
    
    plt.style.use('ggplot')
    # create DataFrames with metric data
    df_MAE = pd.DataFrame(columns=['MAE'])
    df_MAE_index = []
    df_RMSE = pd.DataFrame(columns=['RMSE'])
    df_RMSE_index = []
    df_R2 = pd.DataFrame(columns=['R2'])
    df_R2_index = []
    df_R = pd.DataFrame(columns=['R (Correlation)'])
    df_R_index = []
    
    for mod in mod_metric_list:
        
        df_MAE = df_MAE.append({'MAE': mod[1]}, ignore_index=True)
        df_MAE_index.append(mod[0])
        df_RMSE = df_RMSE.append({'RMSE': mod[2]}, ignore_index=True)
        df_RMSE_index.append(mod[0])
        df_R2 = df_R2.append({'R2': mod[3]}, ignore_index=True)
        df_R2_index.append(mod[0])
        df_R = df_R.append({'R (Correlation)': mod[4]}, ignore_index=True)
        df_R_index.append(mod[0])
    
    # set index names so they appear y the bar plot
    df_MAE.index = df_MAE_index
    df_RMSE.index = df_RMSE_index
    df_R2.index = df_R2_index
    df_R.index = df_R_index
    
    # sort values so the best model appears in firsst position
    df_MAE = df_MAE.sort_values('MAE', ascending=False)
    df_RMSE = df_RMSE.sort_values('RMSE', ascending=False)
    df_R2 = df_R2.sort_values('R2', ascending=True)
    df_R = df_R.sort_values('R (Correlation)', ascending=True)
    
    # create figure and one axis per metric
    f = plt.figure(figsize=(8,len(mod_metric_list*3)))
    axes1 = f.add_subplot(4,1,1)
    axes2 = f.add_subplot(4,1,2)
    axes3 = f.add_subplot(4,1,3)
    axes4 = f.add_subplot(4,1,4)
    
    # plot dataframes with DataFrame.plot()
    df_MAE.plot(kind='barh',ax=axes1, title = 'Compare Model Metrics', color='lightcoral')\
            .legend(loc='lower left',bbox_to_anchor=(1.0, 0.5))
    df_RMSE.plot(kind='barh', ax=axes2, color='cornflowerblue')\
            .legend(loc='lower left',bbox_to_anchor=(1.0, 0.5))
    df_R2.plot(kind='barh', ax=axes3, color='goldenrod')\
            .legend(loc='lower left',bbox_to_anchor=(1.0, 0.5))
    df_R.plot(kind='barh', ax=axes4, color='mediumseagreen')\
            .legend(loc='lower left',bbox_to_anchor=(1.0, 0.5))
    
    # annotate bars with result values 
    for p in axes1.patches:
        axes1.annotate(np.round(a=p.get_width(), decimals=1), \
                       (p.get_x() + p.get_width(), p.get_y()), \
                       xytext=(-30, 5), textcoords='offset points')

    for p in axes2.patches:
        axes2.annotate(np.round(a=p.get_width(), decimals=1), \
                       (p.get_x() + p.get_width(), p.get_y()), \
                       xytext=(-30, 5), textcoords='offset points')
    for p in axes3.patches:
        axes3.annotate(np.round(a=p.get_width(), decimals=3), \
                       (p.get_x() + p.get_width(), p.get_y()), \
                       xytext=(-30, 5), textcoords='offset points')

    for p in axes4.patches:
        axes4.annotate(np.round(a=p.get_width(), decimals=3), \
                       (p.get_x() + p.get_width(), p.get_y()), \
                       xytext=(-30, 5), textcoords='offset points')        
    plt.show()
```

# 1_Import dataset and select features
I will start using data from the whole year 2019. If I need more training data I can use 2018 and 2017 as well.

**Select columns of interest**
According to the conclusions from the notebook ``Data_Analysis_01.ipynb``, I will use the following columns:

- ``month``
- ``hour``
- ``week``
- ``dayofweek``
- ``isholiday``
- ``LocationID``
- ``precipitation``
- ``pickups``

```python
# Import dataset
df = pd.read_csv('../data/Data_Cleaned_2019_To_Model.csv', sep=',',                 
                 dtype = {"LocationID" : "object"},
                 parse_dates=['datetime'])

#### Select columns of interest
df = df[['month', 'hour', 'week', 'dayofweek', 'isholiday', 'LocationID', 'precipitation', 'pickups']]
df.head()
```
![import data](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_ImportData.PNG)

**Separate Input and Output variables**.<br>

INPUT variables: (must be Pandas DataFrame)
- ``month``
- ``hour``
- ``week``
- ``dayofweek``
- ``isholiday``
- ``LocationID``
- ``precipitation``

OUTPUT variable: (must be Pandas Series)
- ``pickups``

```python
X = df[['month','hour','week','dayofweek','isholiday','LocationID','precipitation']]
y = df['pickups']
```

# 2_Split data
```python
X_train, X_val, X_test, y_train, y_val, y_test = split_data(X,y)
```
```
[OUT]
X_train: 352152 (60.0%)
y_train: 352152 (60.0%)
X_val: 117384 (20.0%)
y_val: 117384 (20.0%)
X_test: 117384 (20.0%)
y_test: 117384 (20.0%)
```

# 3_Models
## 3_1_First approach: simple models
### Baseline model
The baseline model will be the **average of pickups per zone, per hour**.<br>
I will use this model to compare with the rest of the models and try to improve the results.

#### Create model
```python
# select columns of interest from dataset
basemodel = df[['hour', 'LocationID', 'pickups']]

# groupby and calculate pickups average
basemodel = basemodel.groupby(['hour', 'LocationID']).mean()
```
#### Create ``predict()`` function for baseline model
```python
def basemodel_predict(base, X_val):
    # select columns of interest to use to get values from basemodel
    X_val = X_val[['hour', 'LocationID']]
    #X_val = X_val.head(10)
    output = []
    
    # map average values from baseline model with validation data
    # append those values to output series
    for index, row in X_val.iterrows():
        output.append(int(base.loc[(row['hour'], row['LocationID']), :]))

    output_array = np.asarray(output)
    return output_array
```
#### Get metrics and plot Actual vs Predicted values

As a starting point, the baseline model gives "moderately good" results.  
It allows us to predict 83% of the cases (R2 = 0.83) with an error of 34-64 (MAE and RMSE).  
The graphs show that the actual and predicted values have the same tendency.

```python
base_metrics = get_metrics('Baseline Model',y_val, base_y_pred)

plot_real_vs_pred('Baseline Model', y_val, base_y_pred)

sns.regplot(y_val.head(5000), base_y_pred[:5000],
           scatter_kws={"color": "cornflowerblue"}, line_kws={"color": "red"}) \
            .set_title('Baseline model: Actual vs Predicted')
```

![baseline model](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_Baseline.PNG)

### Linear Regression
```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import GridSearchCV

# Create an instance of the model and train it
reg = LinearRegression()
reg.fit(X_train, y_train)

# Do predictions
reg_y_pred = reg.predict(X_val)
```
#### Plot Actual vs Predicted values
I can see with the graphs that predictions are quite bad.  
The scatter plot shows a weak correlation between real values and predictions.

```python
plot_real_vs_pred('Linear Regression', y_val, reg_y_pred)

sns.regplot(y_val.head(5000), reg_y_pred[:5000],
           scatter_kws={"color": "cornflowerblue"}, line_kws={"color": "red"}) \
            .set_title('Linear Regression: Actual vs Predicted')
```
![regression 1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_Regression1.PNG)

#### Get metrics and Compare with previous models

Metrics confirm what the graphs are showing:
- Weak correlation (0.33) between real values and predictions.
- Errors of 110-150 (MAE-RMSE) are not good enough for the scale of the pickups variable.

The baseline model is clearly better than the sklearn``LinearRegression()``

```python
reg_metrics = get_metrics('Linear Regression',y_val, reg_y_pred)
compare_model_metrics([base_metrics,
                       reg_metrics])
`` 

![regression 2](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_Regression2.PNG)

### K Nearest Neighbour Regressor
```python
from sklearn.neighbors import KNeighborsRegressor

# Create an instance.
regk = KNeighborsRegressor(n_neighbors=2, weights = 'uniform')

# Train the data
regk.fit(X_train, y_train)

# Do predictions
regk_y_pred = regk.predict(X_val)
```

#### Plot Real vs Predicted values
There is a significant improvement with KNN. It is visually noticeable in the bar plot, where the bars are more similar to each other.  
The scatter plot shows a strong correlation between real values and predicted ones, visually better thant he baseline model.

![KNN1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_KNN1.PNG)

#### Get metrics and Compare with previous models
``R2`` and ``R`` show a strong correlation between real values and predicted ones.
Also, and error of 26 (``MAE``) or 50 (``RMSE``) it is relatively not that bad. In zones with and average of 300 pickups per hour may give us good predictions but in other zones with just 10-20 pickups per hour, the prediction may differ a lot from the reality.

**Conclusion**: I am happy with ``R2`` and ``R`` values but I would like better ``MAE`` and ``RMSE`` numbers.

K Nearest Neighbours has improved the base line model with:
- R2 6% higher.
- MAE 20% smaller.

![KNN2](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_KNN2.PNG)

### Decision Tree Regressor
```python
from sklearn.tree import DecisionTreeRegressor

# Create an instance.
regd = DecisionTreeRegressor (max_depth = 20,
                              min_samples_leaf=15)
# Train the data
regd.fit(X_train, y_train)

# Do predictions
regd_y_pred = regd.predict(X_val)
```
#### Plot Actual vs Predicted values
There is a bit of improvement in comparison with the KNN model.  
The scatter plot looks more dense, closer to the regression line.

![Decission Tree 1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_DT1.PNG)

#### Get metrics and Compare with previous models
**Linear Regression** is the worst model, far away from the others.  
**Decision Tree** beats **KNN** for a small but relevant amount.

![Decission Tree 2](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_DT2.PNG)

## 3_2_Second approach: using GridSearchCV
### K Nearest Neighbour Regressor_GridSearchCV
I have tried different range of values for ``n_neighbors`` (2-10) and ``leaf_size`` (15-40).
The model does not improve above those values.  
The actual values chosen by GridSearchCV are:
- ``n_neighbors = 3``
- ``leaf_size = 22``

```python
from sklearn.model_selection import GridSearchCV
from sklearn.neighbors import KNeighborsRegressor

regk_grid = GridSearchCV(KNeighborsRegressor(),
                       param_grid={"n_neighbors":np.arange(2,4),
                                  "leaf_size":np.arange(15,25)},
                       cv = 2,
                       scoring = "neg_mean_absolute_error")

# Train the model with the dataset
regk_grid.fit(X_train,y_train)

# Do predictions
regk_grid_y_pred = regk_grid.predict(X_val)
```

#### Plot Actual vs Predicted values
This time the scatter plot doesn´t look better than the previous model (Decision Tree)
![KNN_Grid1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_KNN_Grid1.PNG)

#### Get metrics and Compare with previous models
Looking at the metrics we see that GridSearchCV has improved the results of KNN but the Decision Tree model is still better.
![KNN_Grid1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_KNN_Grid1.PNG)

### Decision Tree Regressor_GridSearchCV
I have run ``GridSearchCV`` trying different range of values for ``max_depth`` (15-35) and ``min_samples_leaf`` (2-20).
The model does not improve above those values.  
The actual values chosen by GridSearchCV are:
- ``max_depth = 28``
- ``min_samples_leaf = 5``

```python
from sklearn.model_selection import GridSearchCV
from sklearn.tree import DecisionTreeRegressor

regd_grid = GridSearchCV(DecisionTreeRegressor(),
                       param_grid={"max_depth":np.arange(25,35),
                                  "min_samples_leaf":np.arange(2,10)},
                       cv = 2,
                       scoring = "neg_mean_absolute_error")

# Train the model with the dataset
regd_grid.fit(X_train,y_train)

# Do predictions
regd_grid_y_pred = regd_grid.predict(X_val)
```
#### Plot Actual vs Predicted values
![DT Grid1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_DT_Grid1.PNG)

#### Get metrics and Compare with previous models
``GridSearchCV`` has slightly improved the previous Decision Tree model.
![DT Grid2](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_DT_Grid2.PNG)


## 3_3_Third approach: using Ensemble
### K Nearest Neighbour Regressor_Bagging
The calculation time is many times more than GridSearchCV:
- More than 2 min to fit (GridSearchCV took seconds).
- More than 4 min to get predictions (GridSearchCV took seconds).

And the results have just improved the previous KNN model by 5%.  
**Decision Tree_GridSearchCV is still the best model**.

```python
from sklearn.neighbors import KNeighborsRegressor
from sklearn.ensemble import BaggingRegressor

regk_bag=BaggingRegressor(base_estimator=KNeighborsRegressor(n_neighbors=3),
                          n_estimators=100,oob_score=False)
# Train the model
regk_bag.fit(X_train,y_train)
# Do predictions
regk_bag_y_pred = regk_bag.predict(X_val)
```

#### Plot Actual vs Predicted values
From this point the scatter plots are quite similiar so I won´t show them here. You can look at them inside the notebook [Modelling_01.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Modelling_01.ipynb).

#### Get metrics and Compare with previous models
``BaggingRegressor`` has slightly improved the previous KNN model with ``GridSearchCV``.

```python
regk_bag_metrics = get_metrics('KNN_Bagging', y_val, regk_bag_y_pred)

compare_model_metrics([base_metrics,
                       reg_metrics,
                       regk_metrics,
                       regd_metrics,
                       regk_grid_metrics,
                       regd_grid_metrics,
                       regk_bag_metrics])
```
![KNN bagging](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_KNN_Bagging.PNG)

### Random Forest Regressor
```python
from sklearn.ensemble import RandomForestRegressor

# n_jobs: to specify how many concurrent processes/threads should be used. For -1, all CPUs are used.
regrf = RandomForestRegressor(max_depth=31,
                              min_samples_leaf=5,
                              n_estimators=50,
                              n_jobs=-1)                            
# Train the mdoel
regrf.fit(X_train,y_train)

# Do predictions
regrf_y_pred = regrf.predict(X_val)
```

#### Get metrics and Compare with previous models
BAM! With only 10 seconds of fitting time, **Random Forest** has beaten the **Decision Tree_GridSearchCV** by aproximately **8%**
![RandomForest](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_RandomForest.png)

### Random Forest Regressor_GridSearchCV
I use RandomizedSearchCV to find the best hyper parameters.
```python
from sklearn.model_selection import GridSearchCV
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import RandomizedSearchCV

regrf_rscv= RandomizedSearchCV(RandomForestRegressor(),
                       param_distributions={"max_depth":np.arange(25,35),
                                  "min_samples_leaf":np.arange(2,10),
                                  "n_estimators": (10,50,100,500)},
                       cv = 2,
                       scoring = "neg_mean_absolute_error",
                       n_iter=5)

# Train the model with the dataset
regrf_rscv.fit(X_train,y_train)
# Do predictions
regrf_rscv_y_pred = regrf_rscv.predict(X_val)
```

#### Get metrics and Compare with previous models
``RandomizedSearchCV`` combined with ``RandomForestRegressor`` has reduced the error (MAE and RMSE) by aproximtely **2%**.  
It is worth to mention than the **fitting time is 28 times longer**: ``4min39s`` (RandomizedSearchCV) against ``10s`` (Random Forest).
![RandomForest_Grid](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_RandomForest_Grid.png)


### Gradient Boosting Regressor
Lastly, I will try the Gradient Boosting Regressor model.

```python
from sklearn.ensemble import GradientBoostingRegressor

regGB = GradientBoostingRegressor(max_depth=10,
                                min_samples_leaf=3,
                                n_estimators=200,
                                learning_rate=0.1)
# Train the model
regGB.fit(X_train,y_train)
# Do predictions
regGB_y_pred = regGB.predict(X_val)
```

#### Get metrics and Compare with previous models
Comparing with the previous best model (**Random Forest_RandomizedSearchCV**), **Gradient Boosting** has improved these metrics:
- ``RMSE``: 10%
- ``R2`` = 0.8%
- ``R`` = 0.4% <br>

And ``MAE`` is only 1% worse than *Random Forest_RandomizedSearchCV*.  
So in average **I think Gradient Boosting is the best model and the one I will choose.**  

NOTE: It is also by far the most expensive: 10 min fitting time against 4 min (Random Forest with RandomizedSearchCV) or Random Forest (10 seconds)
![GradientBoosting](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_GradientBoosting.png)


# 4_Check if there is overfitting
To check if there is overfitting I will do the following:
- Compare *Test Predictions* with *Validation Predictions*: plotting Actual vs Predicted
- Compare metrics: should be similiar.
- Plot Fitted Values vs Residuals: Mean should be zero.

### Compare *Test Predictions* with *Validation Predictions*
Test Predictions should be similiar or a bit worse than Validation Predictions.  
In this case Test Predictions are actually a bit better but not enough to be worried.  
The scatter plot confirms this similarity and shows that **there is not overfitting**.
```python
# Get Validation and Test Predictions
regGB_y_pred_VAL = regGB.predict(X_val)
regGB_y_pred_TEST = regGB.predict(X_test)

# Plot Actual vs Test Predictions and Actual vs Validation Predictions
fig, ax =plt.subplots(1,2,figsize=(10,5))
fig.suptitle('Gradient Boosting Model: Actual vs Predicted', fontsize=16, fontweight='bold')
fig.tight_layout()
fig.subplots_adjust(top=0.85, wspace=0.2)

sns.regplot(y_val.head(5000), regGB_y_pred_VAL[:5000],ax=ax[0],
           scatter_kws={"color": "cornflowerblue"}, line_kws={"color": "red"}) \
            .set_title('Validation')
sns.regplot(y_test.head(5000), regGB_y_pred_TEST[:5000],  ax=ax[1],
           scatter_kws={"color": "cornflowerblue"}, line_kws={"color": "red"}) \
            .set_title('Test')

ax[0].set_xlabel("Actual")
ax[0].set_ylabel("Predicted")
ax[1].set_xlabel("Actual")
ax[1].set_ylabel("Predicted")
```

![overfitting 1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_Overfitting1.PNG)

### Compare metrics

In relation with the above point, the metrics obtained are also very similiar.
```python
# Get Validation and Test Metrics
regGB_metrics_VAL = get_metrics('Gradient Boosting_VAL',
                            y_val, regGB_y_pred_VAL)
regGB_metrics_TEST = get_metrics('Gradient Boosting_TEST',
                            y_test, regGB_y_pred_TEST)
# Compare metrics
compare_model_metrics([regGB_metrics_VAL,
                       regGB_metrics_TEST])
```

![overfitting 2](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_Overfitting2.PNG)

### Plot Fitted Values vs Residuals

Finally, I am plotting Fitted Values vs Residuals for both validation and test datasets.  
Residuals should be randomly scattered around zero. That means that the model´s predictions are correct and the independent variables are explaining everything they can.

In my model everything looks good:
- The mean is almost zero.
- The points are randomly scatter around zero.

Conclusion: **There is not overfitting**.

```python
from statsmodels.nonparametric.smoothers_lowess import lowess

val_residuals = y_val - regGB_y_pred_VAL 
test_residuals = y_test - regGB_y_pred_TEST 

# print descriptive statistics
print('Validation Residuals MEAN: ', val_residuals.mean())
print('Test Residuals MEAN: ', test_residuals.mean())

# Plot Actual vs Test Predictions and Actual vs Validation Predictions
fig, ax =plt.subplots(1,2,figsize=(10,5))
fig.suptitle('Gradient Boosting Model: Fitted values vs Residuals', fontsize=16, fontweight='bold')
fig.tight_layout()
fig.subplots_adjust(top=0.85, wspace=0.2)

smoothed_val = lowess(val_residuals,y_val)
smoothed_test = lowess(test_residuals,y_val)
ax[0].plot(smoothed_val[:,0],smoothed_val[:,1],color = 'r')
ax[1].plot(smoothed_test[:,0],smoothed_test[:,1],color = 'r')

sns.regplot(y_val.head(5000), val_residuals[:5000],ax=ax[0],fit_reg=False,
           scatter_kws={"color": "cornflowerblue"}, line_kws={"color": "red"}) \
            .set_title('Validation')
sns.regplot(y_test.head(5000), test_residuals[:5000],  ax=ax[1],fit_reg=False,
           scatter_kws={"color": "cornflowerblue"}, line_kws={"color": "red"}) \
            .set_title('Test')

ax[0].set_xlabel("Fitted values")
ax[0].set_ylabel("Residuals")
ax[1].set_xlabel("Fitted values")
ax[1].set_ylabel("Residuals")
```

![overfitting 3](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Modelling_Overfitting3.PNG)


# 5_Pack model with Pickle
Finally I will pack de model with ``pickle`` so I can use it in the front end.
```python
import pickle
pickle.dump(regGB,open('./model_regGB.pickle','wb'))
```