*This section overviews the main actions and insights extracted from the notebook. If you want to read/run the whole code feel free to open it up. It is fully commented: [FrontEnd_01.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/FrontEnd_01.ipynb).*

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
# 3_Join & Transform Shape data with Taxis data
# 4_Create Choropleth map with Bokeh
## 4_1_Define Bokeh Elements
## 4_2_Interactivity