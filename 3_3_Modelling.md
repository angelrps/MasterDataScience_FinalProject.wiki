*This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Modelling_01.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Modelling_01.ipynb).*

In this notebook I study different predictive models. As the target variable is number of ``pickups``, I will use **regression** models.<br>

First, I will create a baseline model by calculating the average of pickups per zone and per hour.
After that, I will use some regression models to compare with the baseline model and select the best one.
Finally I will pack de model using ``pickle`` so I can use it in the front end.

* [0_Create helper functions](#0_Create-helper-functions): this helper functiones will help me explore metrics and run the whole code quickly if I need to do several iterations.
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
# 2_Split data
# 3_Models
## [3_1_First approach: simple models]
### [Baseline model]
### [Linear Regression]
### [K Nearest Neighbour Regressor]
### [Decision Tree Regressor]

## [3_2_Second approach: using GridSearchCV]
### [K Nearest Neighbour Regressor_GridSearchCV]
### [Decision Tree Regressor_GridSearchCV]

## [3_3_Third approach: using Ensemble]
### [K Nearest Neighbour Regressor_Bagging]
### [Random Forest Regressor]
### [Random Forest Regressor_GridSearchCV]
### Gradient Boosting Regressor]

# [4_Check if there is overfitting]
# [5_Pack model with Pickle]