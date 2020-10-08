***This section overviews the main actions and insights extracted from the notebook. If you want to read the whole code feel free to open it up. It is fully commented: [Data_Analysis_01.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Data_Analysis_01.ipynb).***

Once the data is cleaned and I have extracted the necessary features, I proceed to do visual analysis to get insights.

* [1_Preliminaries](#1_Preliminaries)
* [2_Histogram Comparison Pickups per Zone](#2_Histogram-Comparison-Pickups-per-Zone)
* [3_Map pickups by zone](#3_Map-pickups-by-zone)
* [4_Linear Chart Pickups evolution over time](#4_Linear-Chart-Pickups-evolution-over-time)
* [5_Scatter Plot Relation between Precipitation and Pickups](#5_Scatter-Plot-Relation-between-Precipitation-and-Pickups)
* [6_Pairwise Relationships](#6_Pairwise-Relationships)
* [7_Pickups in Rainy Day vs Not Rainy Days](#7_Pickups-in-Rainy-Day-vs-Not-Rainy-Days)
* [8_Conclusions](#8_Conclusions)


# 1_Preliminaries
**Import libraries**
```python
import pandas as pd
import numpy as np
from datetime import datetime as dt
import matplotlib.pyplot as plt
plt.style.use("seaborn")
plt.rcParams["figure.figsize"] = (15, 5)
import seaborn as sns

pd.options.display.max_columns = None
pd.options.display.max_rows = None
import altair as alt
```

**Get cleaned data**
```python
year=2019
df = pd.read_csv('../data/Data_Cleaned_'+str(year)+'_To_Model.csv', sep=',',
                       parse_dates=['datetime'])
df = df.rename(columns={'NoOfPickups':'pickups'})
df.head()
```

![import data](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_ImportData.PNG)

**Get Zone Name and attach to data**
```python
# 1. Import Location and Borough columns form NY TAXI ZONES dataset
dfzones = pd.read_csv('../data/NY_taxi_zones.csv', sep=',',
                      usecols=['LocationID', 'borough', 'zone'])

# 2. Filter Manhattan zones
dfzones = dfzones[dfzones['borough']=='Manhattan']\
                .drop(['borough'], axis=1)\
                .sort_values(by='LocationID')\
                .drop_duplicates('LocationID').reset_index(drop=True)
dfzones.head()
```

![zone name](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_ZoneName.PNG)

```python
df2 = df.merge(dfzones, left_on='LocationID', right_on='LocationID')
df2.head()
```

![attached data](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_ZoneNameAttach.PNG)

# 2_Histogram Comparison Pickups per Zone
The plot shows Manhattan zones ordered by their average number of pickups over the year.

Total sum of pickups:  11705.  
Top 10 zones sum of pickups:  4389.  
**The top 10 zones get 37% of the pickups**.  


```python
df_grouped = df2[['zone', 'pickups']]
df_grouped = df_grouped.groupby('zone').mean().sort_values('pickups', ascending=False).reset_index()
display(df_grouped.head(10))

pickups_by_zone = alt.Chart(df_grouped).mark_bar().encode(
    x=alt.X('zone',
            sort=alt.Sort(field='pickups',
                         order='descending')
    ),
    y='pickups',
    tooltip='zone'
).properties(
    width=800
)
pickups_by_zone
```
![histogram table](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_Histogram_Table.PNG)
![histogram](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_Histogram.PNG)

# 3_Map pickups by zone
The following cloropeth map shows Manhattan taxi zones by number of pickups. Top ten are highlighted in red.

```python
import geopandas as gpd

# Get shape file. Only Manahattan borough
df_shape = gpd.read_file('../data/taxi_zones/taxi_zones.shp').to_crs(epsg=3785)
df_shape = df_shape.drop(['Shape_Area', 'Shape_Leng', 'OBJECTID'], axis=1)
df_shape = df_shape[df_shape['borough'] == 'Manhattan']

# Get the average 'pickups' by 'LocationID' and cast the number to integer
df3 = df[['LocationID', 'pickups']]
df3 = df3.groupby('LocationID').mean().reset_index()
df3 = df3.astype({"pickups": int})

# Merge 'pickups' with geometry
df_shape_merged = df3.merge(df_shape, left_on='LocationID', right_on='LocationID')
df_shape_merged.head(3)
```
![map table](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_Map_Table.PNG)

```python
from bokeh.plotting import figure
from bokeh.models import ColumnDataSource, LinearColorMapper, HoverTool
from bokeh.palettes import Cividis256 as palette
from bokeh.io import output_notebook, show
from shapely.geometry import Polygon, MultiPolygon
output_notebook()

# Funtion to transform geometry polygons into 'X' and 'Y' coordinates
def XY_from_shape(shape_data):
    data = []
    for zonename, LocationID, shape, pickups in shape_data[["zone", "LocationID", "geometry", "pickups"]].values:
        #If shape is polygon, extract X and Y coordinates of boundary line:
        if isinstance(shape, Polygon):
            X, Y = shape.boundary.xy
            X = [int(x) for x in X]
            Y = [int(y) for y in Y]
            data.append([LocationID, zonename, X, Y, pickups])

        #If shape is Multipolygon, extract X and Y coordinates of each sub-Polygon:
        if isinstance(shape, MultiPolygon):
            for poly in shape:
                X, Y = poly.boundary.xy
                X = [int(x) for x in X]
                Y = [int(y) for y in Y]
                data.append([LocationID, zonename, X, Y, pickups])

    #Create new DataFrame with X an Y coordinates separated:
    shape_data = pd.DataFrame(data, columns=["LocationID", "ZoneName", "X", "Y", 'pickups'])
    return shape_data

# Get Manhattan geometry and top10 zones geometry
shape_data = XY_from_shape(df_shape_merged)
top10 = shape_data.sort_values('pickups', ascending=False)
top10 = top10[:10]


# Create 'ColumnDataSource' object and 'LinearColorMapper'
source = ColumnDataSource(shape_data)
source_top10 = ColumnDataSource(top10)

max_passengers_per_hour = df_shape_merged['pickups'].max()
color_mapper = LinearColorMapper(palette=palette[::-1], high=max_passengers_per_hour, low=0)

# Create 'figure'
p = figure(title="Taxi Zones by number of pickups (top 10 in red)",
           plot_width=450, plot_height=750,
           toolbar_location=None,
           tools='pan,wheel_zoom,box_zoom,reset,save')

# Create 'patches'
patches = p.patches(xs="X", ys="Y", source=source,
                  fill_color={'field': 'pickups', 'transform': color_mapper},
                  line_color="black")

patches_top10 = p.patches(xs="X", ys="Y", source=source_top10,
                  fill_color={'field': 'pickups', 'transform': color_mapper},
                  line_color="red", line_width=3)

# Create hover efect
hovertool = HoverTool(tooltips=[('ZoneName:', "@ZoneName"),
                                ("pickups:", "@pickups")])
p.add_tools(hovertool)
show(p)
```
![map](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_Map.PNG)

# 4_Linear Chart Pickups evolution over time
I have analysed pickups' evolution over different periods of time looking for patterns.

## 4_1_Pickups evolution over Months
- The number of pickups over the year is quite constant.
- The only variation is a small decrease of pickups over the Summer months: July and August. This can mean that most taxis are taken by new yorkers (not tourists), and in this period new yorkers travel away from the city.

```python
# take 'datetime' and 'pickups' columns
df_grouped = df2[['datetime', 'pickups']]

# MONTHS DATA
df_grouped_months = df_grouped.groupby('datetime').mean().resample('M').mean()

# PLOT MONTHS
df_grouped_months.plot(style="-o", figsize=(15,5))
plt.title('Pickups evolution over MONTHS')
plt.ylim(bottom=0)
plt.show()
```
![evolution months](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_Evolution_Months.PNG)

## 4_2_Pickups evolution over Weeks
This graph shows better how the taxi demand drops drastically on the USA Federal holidays (2019):
- New Year's Day: 1st of January.
- Independence Day: 4th July.
- Labor Day: first Monday of September.
- Thanksgiving: 4th Thursday of November.

```python
# WEEKS DATA
df_grouped_weeks = df_grouped.groupby('datetime').mean().resample('W').mean()

# PLOT WEEKS
df_grouped_weeks.plot(style="-o", figsize=(15,5))
plt.title('Pickups evolution over WEEKS')
plt.ylim(bottom=0)
plt.show()
```
![evolution weeks](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_Evolution_Weeks.PNG)

## 4_3_Pickups evolution over a Single Week
This graph shows the average number of pickups per weekday:
- Monday and Sunday are a bit quieter than the other days, but not much.

```python
# WEEKDAY DATA
df_grouped_weekday = df_grouped.groupby('datetime').mean().reset_index()
# create a categorical list to order weekday index
cats = [ 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
# define key to groupby: weekday
key = df_grouped_weekday['datetime'].dt.weekday_name
# groupby 'key' (weekday) and reorder index using categorical values
df_grouped_weekday = df_grouped_weekday.groupby(key).mean().reindex(cats)

# PLOT WEEKDAYS
df_grouped_weekday.plot(style="-o", figsize=(15,5))
plt.title('Pickups evolution over A SINGLE WEEK')
plt.ylim(bottom=0)
plt.show()
```
![evolution single week](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_Evolution_SingleWeek.PNG)

## 4_4_Pickups evolution over a Day
This graph shows the average number of pickups over a day:
- 18:00 and 19:00 are the peak hours.
- 1:00 am to 6:00 am the quieter.

```python
# HOURLY DATA
df_grouped_hour = df_grouped.set_index('datetime')
df_grouped_hour = df_grouped_hour.groupby(df_grouped_hour.index.map(lambda t: t.hour)).mean()

# PLOT HOURS
df_grouped_hour.plot(style="-o", figsize=(15,5))
plt.title('Pickups evolution over A DAY')
plt.ylim(bottom=0)
plt.show()
```
![evolution day](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_Evolution_Day.PNG)

# 5_Scatter Plot Relation between Precipitation and Pickups
I created this set of plots to find a correlation between ``precipitation`` and ``pickups``. My hypothesis is that there are more pickups in rainy days, because people that usually walk are more likely to get a taxi.

### First approach, plotting all the data
The scatter plot does not show a clear relation between 'precipitation' and 'pickups'.<br>
The Histogram and Boxplot show that the mayority of the days it does not rain.

```python
df_grouped = df2[['datetime', 'pickups', 'precipitation']]
df_grouped = df_grouped.groupby('precipitation').mean().reset_index()

fig, ax =plt.subplots(1,3,figsize=(15,5))

sns.distplot(df2['precipitation'], ax=ax[0])
sns.boxplot(data=df2, y='precipitation', ax=ax[1])
sns.regplot(df_grouped['precipitation'], df_grouped['pickups'], ax=ax[2])

fig.show()
```
![pickups vs prec 1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_PrepVSPickups_1.PNG)

### Second approach, plotting only days with precipitation
I don´t still see any correlation.

```python
df2_prec = df2[df2['precipitation'] > 0]
df_grouped = df2_prec[['datetime', 'pickups', 'precipitation']]
df_grouped = df_grouped.groupby('precipitation').mean().reset_index()

fig, ax =plt.subplots(1,3,figsize=(15,5))

sns.distplot(df2_prec['precipitation'], ax=ax[0])
sns.boxplot(data=df2_prec, y='precipitation', ax=ax[1])
sns.regplot(df_grouped['precipitation'], df_grouped['pickups'], ax=ax[2])

fig.show()
```
![pickups vs prec 2](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_PrepVSPickups_2.PNG)

### Third approach, removing outliers above ``0.5`` precipitation
The scatter plot is very clear: **there is no correlation between ``precipitation`` and ``pickups``.**

```python
filter1 = df2['precipitation'] > 0
filter2 = df2['precipitation'] < 0.5
df2_prec = df2[filter1 & filter2]
df_grouped = df2_prec[['datetime', 'pickups', 'precipitation']]
df_grouped = df_grouped.groupby('precipitation').mean().reset_index()

fig, ax =plt.subplots(1,3,figsize=(15,5))

sns.regplot(df_grouped['precipitation'], df_grouped['pickups'], ax=ax[2])
sns.boxplot(data=df2_prec, y='precipitation', ax=ax[1])
sns.distplot(df2_prec['precipitation'], ax=ax[0])
fig.show()
```

![pickups vs prec 3](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_PrepVSPickups_3.PNG)

# 6_Pairwise Relationships
As the number of pickups is very stable over time, I will analyse only one month (so it runs faster in my computer).<br>
Relations found:

- **Pickups - iswweekend**. There are more pickups during the weekend.
- **Pickups - dayofweek**. There are more pickups on Saturday, Friday, Thursday, in this order. This variable is related to ``isweekend`` but it contains more granularity about pickups distribution so I will keep this variable and remove ``is weekend`` when training the models.
- **Pickups - hour**. There are more pickups between 23:00 and 3:00. This could be because there is not public transport.
- **Pickups - day**. There is a clear weekly pattern so this information is already given by ``dayofweek``. So I will not use ``day``.

```python
df2 = df[df['month'] == 2]
sns.pairplot(df2[['pickups','day', 'hour', 'LocationID',
       'dayofweek', 'isweekend', 'precipitation']])
```
![pairwise relations](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Analysis_pairwise_relations_marked.PNG)

# 7_Pickups in Rainy Day vs Not Rainy Days
I have compared the average of pickups in rainy days vs not rainy days.<br>
Against my hypothesis, **there is no relation at all between rain and pickups.**

```python
df2 = df[['month', 'day', 'precipitation','pickups']]
df2 = df2.groupby(['month', 'day']).mean().reset_index()

# convert prediction variable y categorical. 0 = it didn´t rain. 1 = it rained.
df2.loc[(df2.precipitation != 0),'precipitation']=1
df2 = df2.groupby('precipitation')['pickups'].mean().reset_index()

df2.head()
```
-|precipitation|pickups
-|-|-
0|0.0|127.548318
1|1.0|131.911881

# 8_Conclusions

* I will not use features ``day`` and ``isweekend`` for predictions as they don´t add any information.
* There is not a strong correlation between ``precipitation`` and ``pickups``. However, I have been working for a long time in scraping precipitation forecast values from *wunderground.com*, so I will train the models with and without precipitation and compare the results.
* Pickups are strongly affected by USA Federal Holidays. It is important to create an ``isholiday`` feature.
* Number of pickups is very constant throughout the year, with a small decrease of 15% in summer (July and August).
* Number of pickups is also constant throughout the weeks, with visible decreases on the main USA Federal Holidays.
* The pickups evolution over a week is quite constant with small decreases on Sunday and Monday.
* Pickups evolution over a day is where I see the biggest variation, with 250+ pickups at 18:00-19:00pm and 50 between 1:00-6:00am.
* Important variables for prediction:
    * ``dayofweek``
    * ``hour``
    * ``isholiday``
    * ``LocationID``
    * ``month``
    * ``precipitation``
