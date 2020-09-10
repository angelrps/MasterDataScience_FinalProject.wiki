***This section explains the work done in the notebook [FrontEnd_02.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/FrontEnd_02.ipynb). If you want to read/run the whole code feel free to open it up. It is fully commented.***

In this notebook I explore how to create the choropleth map that I want to show in my Streamlit app with ``altair`` (instead of ``bokeh``) and a line chart besides showing pickups evolution over a day. I want both to interact with each other, i.e. if I select a zone in the map, the correspondent line gets selected in the line chart, and viceversa.

This is more of a test/work notebook rather than a finished-code-ready-to-put-in-production.  
I have used this code as a base to create the [Streamlit.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Streamlit.ipynb).

The **final result of this exploration was that I am not able to get such connection between both graphs**. I made a lot of research and there is not documentation or a similar use case that I can learn from.

What I finally did was to incorporate only the ``altair`` line chart to the streamlit app and leave the choropleth map as it was (with ``bokeh``)

# 1_Data preparation
In order to feed the charts with the right data source I did the following steps:
### Create a GeoDataFrame from a ``.geojson`` file.
```python
geo_json_file_loc= '../data/taxi_zones/taxi_zones.geojson'

with open(geo_json_file_loc) as json_data:
    data = json.load(json_data)
    
gdf = gpd.GeoDataFrame.from_features((data))
gdf = gdf[gdf['borough']=='Manhattan']
gdf = gdf[['location_id','zone','geometry']]
gdf = gdf.rename(columns={'location_id':'LocationID'})
gdf['LocationID'] = pd.to_numeric(gdf['LocationID'])
```

![tabla 1](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Front_End_02_1.PNG)

### Merge output data with geometry data

![tabla 2](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/Front_End_02_2.PNG)

### Change format wide to long
The map could use the 'wide' or 'long' format but the line chart needs a 'long' format. I convert it so I can use the same data source in both.

```python
long_df = pd.wide_to_long(gdf_merged, ["Passenger_{0}_".format(day3.weekday())], i='index', j="hour")
long_df = long_df.reset_index()
```

### Convert GeoDataFrame back to .geojson
Altair ``.mark_geoshape`` needs this format to work.
```python
dict_json = json.loads(long_df[long_df['hour']==0].to_json())
```

# 2_Create Altair charts
I created both the Map and the Line Chart with a selection object to get some interactions. Although it was not the desire interaction, it seemed to me that it was possible to achive.

![altair map and linechart](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/altair_map_and_linechart.gif)

I realised that there were some negative predictions. Negative pickups are not possible so I convert these values in zeros.
```python
long_df2 = long_df.copy()
long_df2.loc[(long_df2.iloc[:,5]<0), passenger_field] = 0
```

After a lot of research and effort, as I mentioned at the beggining of this section, I couldn´t get both charts to interact as expected. The .gif above shows where I got so far. Therefore **I didn´t use the code related to the Altair choropleth map, but I could make use of everything else related to the line chart to include in the Streamlit app**.