***This section shows the work done in the notebook [FrontEnd_01.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/FrontEnd_01.ipynb). If you want to read/run the whole code feel free to open it up. It is fully commented.***

In this notebook I create/explore how to create the choropleth map that I want to show in my Streamlit app.  
For this purpose I use **Bokeh**.

This is more of a test/work notebook rather than a finished-code-ready-to-put-in-production.  
I have used this code as a base to create the [Streamlit.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Streamlit.ipynb).

* [0_Requirements](#0_Requirements)
* [1_Load and process Taxi Zones shape file](#1_Load-and-process-Taxi-Zones-shape-file)
* [2_Get Taxis Data from ML model](#2_Get-Taxis-Data-from-ML-model)
* [3_Join & Transform Shape data with Taxis data](#3_Join-&-Transform-Shape-data-with-Taxis-data)
* [4_Create Choropleth map with Bokeh](#4_Create-Choropleth-map-with-Bokeh)
    * [4_1_Define Bokeh Elements](#4_1_Define-Bokeh-Elements)
    * [4_2_Interactivity](#4_2_Interactivity)

# 0_Requirements
I need to install the following libraries and import modules:
```python
!pip install pyshp
!pip install geopandas
!pip install shapely
```
```python
import pandas as pd
import geopandas as gpd
import numpy as np
from shapely.geometry import Polygon, MultiPolygon
import matplotlib.pyplot as plt
%matplotlib inline
import random

pd.options.display.max_columns = None
pd.options.display.max_rows = None
```
# 1_Load and process Taxi Zones shape file
The shape file is within this folder: ``../data/taxi_zones/taxi_zones.shp``

```python
df_shape = gpd.read_file('../data/taxi_zones/taxi_zones.shp')

# filter Manhattan zones
df_shape = df_shape[df_shape['borough'] == 'Manhattan'].reset_index(drop=True)

df_shape = df_shape.drop(['borough'], axis=1)

#EPSG-Code of Web Mercador
df_shape.to_crs(epsg=3785, inplace=True)

display(df_shape.head())
print("Number of Polygons: %d"%len(df_shape))

# Simplify Shape of Zones (otherwise slow peformance of plot)
df_shape["geometry"] = df_shape["geometry"].simplify(100)
                                   
df_shape.plot()
```
![frontend 1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/FrontEnd_1.PNG)

### Convert WKT Polygons to X and Y coordinates
I have to convert Well-known Text polygones to X and Y coordinates.  
On the other hand, there are 67 Manhattan zones. Some of them are divided into two or more areas.  
For this reason I have to take into account multipolygons and separate them into individual shapes.

```python
data = []
df_shape2 = df_shape.copy()
for zonename, LocationID, shape in df_shape2[["zone", "LocationID", "geometry"]].values:
    #If shape is polygon, extract X and Y coordinates of boundary line:
    if isinstance(shape, Polygon):
        X, Y = shape.boundary.xy
        X = [int(x) for x in X]
        Y = [int(y) for y in Y]
        data.append([LocationID, zonename, X, Y])
        
    #If shape is Multipolygon, extract X and Y coordinates of each sub-Polygon:
    if isinstance(shape, MultiPolygon):
        for poly in shape:
            X, Y = poly.boundary.xy
            X = [int(x) for x in X]
            Y = [int(y) for y in Y]
            data.append([LocationID, zonename, X, Y])

#Create new DataFrame with X an Y coordinates separated:
df_shape2 = pd.DataFrame(data, columns=["LocationID", "ZoneName", "X", "Y"])
print("Number of Polygons: %d"%len(df_shape2))
display(df_shape2.head())
```
![frontend 2](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/FrontEnd_2.PNG)

# 2_Get Taxis Data from ML model
For the purpose of this notebook (explore/learn how to create the choropleth map) I will use the training dataset. 
In the [``Streamlit.ipynb``](Streamlit.ipynb) notebook I implement a function to take and transform the **predicted data** the way it needs to be plotted.

```python
# 'df_taxis' should be a data frame returned by the ML model
df_taxis = pd.read_csv('../data/Data_Taxis_2019_Cleaned.csv', sep=',',
                      usecols=['hour','dayofweek','LocationID','pickups'])

pickups = df_taxis.groupby(['hour','dayofweek','LocationID']).sum()
print('Imported Predicted Data:', df_taxis.shape)
display(pickups.head())
```

![frontend 3](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/FrontEnd_3.PNG)

# 3_Join & Transform Shape data with Taxis data
This step is necessary to give shape to the DataFrame so that it can be plotted.
```python
#pickups = pd.DataFrame(pickups)
df_taxizones = df_shape2
for hour in range(24):    
    for dayofweek in range(7):
        
        #Get pickups and dropoff for this hour and weekday:
        p = pd.DataFrame(pickups.loc[(hour, dayofweek)]).reset_index().rename(columns={"LocationID" : "LocationID"})
       
        #Add information of pickups and dropoff to the New York Taxi Zone DataFrame:
        df_taxizones = pd.merge(df_taxizones, p, on="LocationID", how="left").fillna(0)
        df_taxizones.rename(columns={"pickups" : "Passenger_%d_%d"%(dayofweek, hour)}, inplace=True) 
        
print('Processed Data for Plot Input: ',df_taxizones.shape)
df_taxizones.head(2)
```

![frontend 4](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/FrontEnd_4.PNG)

# 4_Create Choropleth map with Bokeh
```python
from bokeh.io import output_notebook, output_file, show
from bokeh.plotting import figure
from bokeh.models import HoverTool, Select, ColumnDataSource, WheelZoomTool, LogColorMapper, LinearColorMapper, ColorBar,BasicTicker
from bokeh.palettes import Viridis256 as palette
output_notebook()
```

## 4_1_Define Bokeh Elements
### ColumnDataSource
``ColumnDataSource`` transforms the data into something that Bokeh and Java understand.
```python
df_taxizones["Passengers"] = df_taxizones["Passenger_0_7"]
source = ColumnDataSource(df_taxizones)
```

### ColorMapper
I calculate the maximum number of passengers and then use this number to map the colors.
```python
# Calculate max of passengers
max_passengers_per_hour = df_taxizones[filter(lambda x: "Passenger_" in x, df_taxizones.columns)].max().max()
color_mapper = LinearColorMapper(palette=palette[::-1], high=max_passengers_per_hour, low=0)
```

### ColorBar
```python
color_bar = ColorBar(color_mapper = color_mapper,
                     ticker = BasicTicker(),
                    label_standoff=8,
                     location=(0,0),
                     orientation='vertical')
```

### Figure
```python
p = figure(title="New York Taxi Pickups",
           plot_width=450, plot_height=750,
           toolbar_location=None,
           tools='pan,wheel_zoom,box_zoom,reset,save')
p.xaxis.visible = False
p.yaxis.visible = False

p.xgrid.grid_line_color = None
p.ygrid.grid_line_color = None

#Get rid of zoom on axes:
for t in p.tools:
    if type(t) == WheelZoomTool:
        t.zoom_on_axis = False
```

### Draw taxi zones as 'Patches'
```python
patches = p.patches(xs="X", ys="Y", source=source, fill_alpha=1,
                  fill_color={'field': 'Passengers', 'transform': color_mapper},
                  line_color="black", alpha=0.5)
show(p)
```

![frontend 5](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/FrontEnd_5.PNG)

### Add ``ColorBar`` to layout
```python
p.add_layout(color_bar, 'right')
```

## 4_2_Interactivity
### Add ``HoverTool``
NOTE: use @ to access the attributes to show.
```python
hovertool = HoverTool(tooltips=[('Zone:', "@ZoneName"),
                                ("Passengers:", "@Passengers")])
p.add_tools(hovertool)
show(p)
```

![frontend 6](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/FrontEnd_6.gif)

### Add Slider widget for hourly periods
```python
from bokeh.models.widgets import Slider, RadioButtonGroup
from bokeh.layouts import column, row, widgetbox
slider = Slider(start=0, end=23, value=7, step=1, title="Hour", width=600)
show(slider)
```

![frontend 7](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/FrontEnd_7.gif)

### Add Radio Buttons for weekdays
```python
radiobuttons_weekday = RadioButtonGroup(
    labels=["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"],
    active=0,
    width=400)

layout_widgets = column(slider, row(radiobuttons_weekday))
show(layout_widgets)
```

![frontend 8](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/FrontEnd_8.gif)

### Add interaction via JavaScript Callback
NOTE: I won´t need to use this callback with Streamlit, but at the time I did this, I didn´t know.
```python
from bokeh.models.callbacks import CustomJS

#Define callback-function with JavaScript Code:
callback = CustomJS(args=dict(p=p, source=source, slider=slider,
                             radiobuttons_weekday=radiobuttons_weekday),
                    code="""
                    
//Get value of slider for hour:
var hour = slider.value;

//Get value of weekday:
var weekday = radiobuttons_weekday.active;

//Change data of "Passengers" column in data source to passenger data of the selected hour:
source.data["Passengers"] = source.data["Passenger_" + weekday + "_" + hour];
source.change.emit();
                    
                    """)

#Bind Callback to value change of slider and radiobuttons:
slider.js_on_change("value", callback)
radiobuttons_weekday.js_on_change("active", callback)

#Show all elements:
layout = column(layout_widgets, p)
show(layout)
```

![frontend 9](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/FrontEnd_9.gif)

## Reminder
This is not the final code, it is a useful code that I have adapted to the Streamlit app.  
Go to notebook [Streamlit.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Streamlit.ipynb) to see the evolution.