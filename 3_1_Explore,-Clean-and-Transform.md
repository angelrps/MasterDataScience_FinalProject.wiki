[Data_Weather_Clean_Transform.ipynb](Data_Weather_Clean_Transform.ipynb)

# ``Data_Weather_Clean_Transform.ipynb``
In this notebook I study, clean and transform the weather dataset ``./data/NOAA_CentralPark_Weather.csv`` downloaded from [NOAA](https://www.ncdc.noaa.gov/cdo-web/datasets#LCD) (National Centers for Environmental Information).

It contains 124 fields, including hourly precipitation values from 2017, 2018 and 2019, which is what I am interested in.

Main insights:
- The dataset was generally quite clean and had **36035 records**.
- The field of interest (``HourlyPrecipiation``) had **5936 NaNs** (16% of total rows). I replaced this NaNs with ``0``.
- 2103 rows (6%) of ``HourlyPrecipiation`` were marked as ``T``, which stands for "*trace* amounts of precipitation. A *trace* is such a tiny precipitation that I also replaced this values with ``0``.

* Jupyter Notebook as a workframe.
* Python for data cleaning, engineering and modelling.
* Matplotlib, Seaborn, Bokeh and Altair for data analysis and graphic representation.
* Selenium Webdriver for web scraping.
* Streamlit for webapp front-end.

machine learning techniques used, statistical methodologies