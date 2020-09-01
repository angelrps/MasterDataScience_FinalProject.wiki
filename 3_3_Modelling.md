*This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Modelling_01.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Modelling_01.ipynb).*

In this notebook I study different predictive models. As the target variable is number of ``pickups``, I will use **regression** models.

* 0. [Create helper functions](#Create-helper-functions): this helper functiones will help me explore metrics and run the whole code quickly if I need to do several iterations.
    * [``split_data()``](#split_data())
    * [``plot_real_vs_pred()``](#plot_real_vs_pred()): bar plot to visually compare real vs predicted values.
    * [``get_metrics()``](#get_metrics()): it calculates relevant metrics all at once.
    * [``compare_model_metrics()``](#compare_model_metrics()): bar plot to compare metrics from different models and choose the best one.
* [Import dataset and select features](#Import-dataset-and-select-features)