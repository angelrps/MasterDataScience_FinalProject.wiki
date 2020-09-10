I have created an Streamlit application to develop the front end. This application scrapes weather precipitation data from ```www.wunderground.com``` prior to calculate and show predictions on the screen. The web scraping takes about 20 seconds, but it just needs to be done once.  

This 'waiting time' is the reason I have divided the work into two notebooks:
1. **```Streamlit.ipynb```**: contains code and creates script file ```streamlit_app.py```.
2. **```Streamlit_JustRun.ipynb```**: it just run the ```.py```script to build the local server.

This way I can keep ```Streamlit_JustRun.ipynb``` running (with the server open) while I do tests or edit the script ```.py``` file and see the changes in real time, without having to scrape data every time I change the script.

* [```Streamlit.ipynb```](#streamlitipynb)
    * [1_Requirements](#1_Requirements)
    * [2_Helper functions](#2_Helper-functions)
    * [3_Final script](#3_Final-script)
* [```Streamlit_JustRun.ipynb```](#streamlit_JustRunipynb)


# Streamlit.ipynb
***If you want to read/run the whole code feel free to open the notebook: [Streamlit.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Streamlit.ipynb). It is fully commented.***


## 1_Requirements
### About Streamlit and Bokeh versions
Streamlit before 0.57 only works with Bokeh 1.0 and Streamlit 0.57+ only works with Bokeh 2.<br>
I have used **Streamlit 0.62.0** and **Bokeh 2.1.1**  
Install Streamlit and Bokeh if you need.
```
!pip install streamlit
!pip install bokeh
```
Check which version is in your computer.
```
!streamlit --version
!bokeh info
```

### Chromedriver.exe
In order to scrape weather data from ``wunderground.com`` I had to use ``WebDriver`` with ``Chromedriver.exe``.  

**Why?**  

``wunderground.com`` seems to have some security feature which blocks known spider/bot user agents (like ``urllib`` used by python).

I didn´t want to pay for their API, so I simulate that I am accessing from a known browser user agent (i.e. Chrome).

This is why I use **Selenium WebDriver**. ``webdriver`` drives a browser natively, as a user would.

Make sure that you have downloaded [Chromedriver.exe](./chromedriver.exe) and that the relative path to where the server has been started is correct.  
I run the Jupyter server inside the ``./notebooks`` folder so I save ``chromedriver.exe`` in there.

## 2_Helper functions
Explanation about the functions used in the script:

#### ``get_LocationIDs()``:  
Creates a DataFrame with the LocationID of Manhattan zones


#### ``datetimeInfo_and_LocID(df_LocIds, start_date, NoOfDays)``:  
Creates a DataFrame with the Datetime info and LocationID and make the appropriate transformations to pass it on to the predictive model.  
It uses the next day up to three more days from the current date.

#### ``scrape_data(today, days_in)``:  
Scrape Precipitation forecast from *wunderground.com*.  
From tomorrow up to 3 more days.


#### ``get_input_data(start_date, NoOfDays)``:  
It takes the outputs from ``datetimeInfo_and_LocID`` and ``scrape_data`` and creates another DataFrame, with the right shape and ready to be taken by the predictive model.


#### ``get_output_data(pickle_file, input_data)``:  
It passes the output of ``get_input_data()`` on to the predictive model and outputs a result DataFrame with: ``dayofweek``, ``hour``, ``LocationID`` and ``pickups``.


#### ``load_shape_data()``:  
Creates a DataFrame with LocationIDs and their associated (X,Y) coordinates so that they can be plotted as a map.


#### ``load_taxis_data(output_data, shape_data)``:  
It takes outputs from ``get_output_data`` and ``load_shape_data`` and transforms the tables so that it can be plotted. It associates slider values to different columns.

#### ``select_day(gdf_merged, weekday1, weekday2, weekday3, selected_weekday)``:
It takes the data returned from ``load_taxis_data()``, filters by selected day and transforms it to wide format so that is can be plot in the line chart.

#### ``create_map_plot(df_to_visualize, _weekday , _hour)``:
It creates a choropleth map showing Manhattan pickups in a specific time frame. It updates when different times and dates are selected.

#### ``create_altair_plots(long_df)``:
It creates a line chart of Manhattan pickups evolution over a day. It updates when a different day is selected.

## 3_Final script
The final script has about 400 lines. It would be boring for you and tedious for me to paste de code here and trying to explain it line by line. Go ahead and look at the fully commented script here: [streamlit_app.py](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/streamlit_app.py).

# Streamlit_JustRun.ipynb
This notebook has one cell only.
```python
!streamlit run streamlit_app.py
```
It will run the script created by the previous notebook (stored in ```./notebooks```) and return a URL.  
You just have to open the URL with your preferred internet browser and enjoy the app!