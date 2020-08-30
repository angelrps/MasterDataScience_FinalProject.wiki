All files are stored in this repo under the ``./data`` folder, although I will provide links of the original sources.

* [Taxi pickups](#Taxi-pickups)
* [City zones classification](#City-zones-classification)
* [Polygon Shapefile](#Polygon-Shapefile)
* [Weather](#Weather)
* [Massive events](#Massive-events)
* [Classification of city areas](#Classification-of-city-areas)

# Taxi pickups
### File
File |name|size
-|-|-
Original | ``2019_Yellow_Taxi_Trip_Data.csv`` | 7,63 GB
Compressed | ``2019_Yellow_Taxi_Trip_Data.csv.bz2`` | 797 MB

Even compressed the dataset was too heavy to be hosted in GitHub but you can download it from my Google Drive here: [``2019_Yellow_Taxi_Trip_Data.csv.bz2``](https://drive.google.com/file/d/16g4C3YeAhTEr5Y-sJipCow0gYIrG3Erx/view?usp=sharing).

### Description
My initial intention was to use data from Madrid taxis. I contacted Uber and Cabify asking for any data they could provide. Unfortunately, after several weeks and exchange of emails they rejected my request.

Then, I discover this amazing free public data source of New York City: [NYC Open Data](https://opendata.cityofnewyork.us/), and decided to go ahead with it.

There are several vehicles regulated by the New York City Taxi and Limousine Commission (TLC): yellow taxis, green taxis, commuter vans and paratransit vehicles. The TLC collects trip record information for each trip of those taxis and for-hire vehicles. Each of the four vehicle types have different client profiles and objectives.

Yellow taxis are traditionally hailed by signaling to a driver who is on duty and seeking a passenger (street hail). Also, yellow taxis are the only vehicles permitted to respond to a street hail from a passenger in all five NY boroughs. **For this reason I decided to focus on yellow taxis. They would be the users of my app.**<br>

I downloaded datasets from 2017, 2018 and 2019, in case I needed more training data, but only with **2019 data was enough to successfully train the models**. You can download the dataset from [here](https://data.cityofnewyork.us/Transportation/2019-Yellow-Taxi-Trip-Data/2upf-qytp), although you don´t need it to run this app.<br>

The dataset includes 17 fields (have a look at the [data dictionary here](https://data.cityofnewyork.us/api/views/2upf-qytp/files/4a7a18af-bfc8-43d1-8a2e-faa503f75eb5?download=true&filename=data_dictionary_trip_records_yellow.pdf)):
*Field Name*|*Description*
-|-
**VendorID** | A code indicatingtheTPEP provider that provided the record.
**tpep_pickup_datetime** | The date and time when the meter was engaged.
**tpep_dropoff_datetime**|The date and time when the meter was disengaged.
**Passenger_count**|The number of passengers in the vehicle. 
**Trip_distance**|The elapsed trip distance in miles reported by the taximeter
**PULocationID**|TLC Taxi Zone in which the taximeter was engaged
**DOLocationID**|TLC Taxi Zone in which the taximeter was disengaged
**RateCodeID**|The final rate code in effect at the end of the trip.
**Store_and_fwd_flag**|This flag indicates whether the trip record was held in vehicle memory before sending to the vendor, aka “store and forward,” because the vehicle did not have a connection to the server.
**Payment_type**|A numeric code signifying how the passenger paid for the trip. 
**Fare_amount**|The time-and-distance fare calculated by the meter.
**Extra**|Miscellaneous extras and surcharges.
**MTA_tax**|$0.50 MTA tax that is automatically triggered based on the metered rate in use.
**Improvement_surcharge**|$0.30 improvement surcharge assessed trips at the flag drop.The improvement surcharge began being levied in 2015.
**Tip_amount**|Tip amount –This field is automatically populated for credit card tips. Cash tips are not included.
**Tolls_amount**|Total amount of all tolls paid in trip. 
**Total_amount**|The total amount charged to passengers. Does not include cash tips.

For the purpose of my project I was only interested in:

* ``tpep_pickup_datetime``: The date and time when the meter was engaged.
* ``PULocationID``: TLC Taxi Zone in which the taximeter was engaged.
In  regards to the number of pickups, each row of the dataset is a trip, so I just had to count the rows (per zone, per hour).

These are Manhattan taxi zones and LocationID's:

<img src="https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/taxi_zone_map_manhattan.jpg" width="400">


# City zones classification
### File
[``./data/NY_taxi_zones.csv``](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/data/NY_taxi_zones.csv): downloaded from [here](https://data.cityofnewyork.us/api/views/755u-8jsi/rows.csv?accessType=DOWNLOAD).

### Description
There were relatively isolated small areas (a couple of islands) with zero pickups most of the time, and therefore absent from my taxis dataset. I needed a separate dataset with the city zones in order to fill those absent timeframes and zones with zeros, so the model could learn.
The dataset includes a couple of fields but for the purpose of my project I was only interested in:

* ``LocationID``: equivalent to the ``PULocationID`` from ``2019_Yellow_Taxi_Trip_Data.csv.bz2``.
* ``borough``: New York City boroughs (EWR, Queens, Bronx, Manhattan, Staten Island).


# Polygon Shapefile
[``./data/taxi_zones/taxi_zones.shp``](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/data/taxi_zones/taxi_zones.shp): downloaded from [here](https://archive.nyu.edu/bitstream/2451/36743/2/nyu_2451_36743.zip).

It represents the geometric boundary zones for taxi pickups as delimited by the New York City Taxi and Limousine Commission (TLC). It is necessary to plot the Manhattan maps.


# Weather
I wanted to use precipitation history to help predictions. I believed that rain could influence the number of taxi pickups (the analysis showed me afterwards that this wasn´t true).
I requested this data (2017-2019) for free to the [NOAA](https://www.ncdc.noaa.gov/cdo-web/datasets#LCD) (National Centers for Environmental Information). After a couple of days they sent me this file:

[``./data/NOAA_CentralPark_Weather.csv``](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/data/NOAA_CentralPark_Weather.csv)

It contains 124 fields (you can check the data dictionary here: [``./data/LCD_documentation.pdf``](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/data/LCD_documentation.pdf)

# Massive events
Isolated massive events such as concerts or hockey games may centainly influence taxi demand in specific times and areas. I searched a lot on the internet and thought about how to include this information in my prediction models. The conclusions were the following:
- It does not exist (or is extremly difficult to find) a centralized dataset with "Massive Event Venues", which includes capacity, events calendar, etc.
- I could manually create a list of main Manahttan venues and their capacity but it would take me a lot of time.
- Even if I had this list, the events calendar would be scattered throughout multiple websites.
- On the other hand, such venues tend to host events regularly (daily, weekly, etc.). Therefore, the influx of people due to these events demanding taxis, is indirectly catched in the ``2019_Yellow_Taxi_Trip_Data.csv`` dataset.
- **Assuming the point above is truth, and given the difficulty of finding a reliable "Manhattan Massive Events" dataset I decided to not include this data in my predictive models.**


# Classification of city areas
It seems reasonable to think that having city areas classified by 'comercial', 'turism', 'businesses', 'nightlife', etc., would help algorithms to predict taxi demand. However, I haven´t found such dataset and it is also reasonable to think that this information is already indirectly contained within the ``2019_Yellow_Taxi_Trip_Data.csv`` dataset. Thus, **this data would be redundant, and will not use it in the project.**