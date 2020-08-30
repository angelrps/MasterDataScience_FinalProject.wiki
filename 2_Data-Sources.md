This is the data that I wanted to collect to help my predictions:
* [Taxi pickups](#Taxi-pickups)
* [Weather](#Weather)
* [City zones classification](#City-zones-classification)
* [Massive events: date and location](#Massive-events-dates)
* [Other data sources](#Other-data-sources)

# Taxi pickups
My initial intention was to use data from Madrid taxis. I contacted Uber and Cabify asking for any data they could provide. Unfortunately, after several weeks and exchange of emails they rejected my request.

Then, I discover this amazing free public data source of New York City: [NYC Open Data](https://opendata.cityofnewyork.us/), and decided to go ahead with it.

There are several vehicles regulated by the New York City Taxi and Limousine Commission (TLC): yellow taxis, green taxis, commuter vans and paratransit vehicles. The TLC collects trip record information for each trip of those taxis and for-hire vehicles. Each of the four vehicle types have different client profiles and objectives.

Yellow taxis are traditionally hailed by signaling to a driver who is on duty and seeking a passenger (street hail). Also, yellow taxis are the only vehicles permitted to respond to a street hail from a passenger in all five NY boroughs. **For this reason I decided to focus on yellow taxis. They would be the users of my app.**<br>

I downloaded datasets from 2017, 2018 and 2019, in case I needed more training data, but only with **2019 data was enough to successfully train the models**. You can download the dataset from [here](https://data.cityofnewyork.us/Transportation/2019-Yellow-Taxi-Trip-Data/2upf-qytp), although you don´t need it to run this app.<br>

The dataset includes 17 fields (have a look at the [data dictionary here](https://data.cityofnewyork.us/api/views/2upf-qytp/files/4a7a18af-bfc8-43d1-8a2e-faa503f75eb5?download=true&filename=data_dictionary_trip_records_yellow.pdf)). I was only interested in:

Field Name|Description
-|-
VendorID | A code indicatingtheTPEP provider that provided the record.
-|-
tpep_pickup_datetime | The date and time when the meter was engaged.
-|-
-|-
-|-
-|-
-|-
-|-
-|-
-|-
-|-
-|-

* ``tpep_pickup_datetime``: The date and time when the meter was engaged.
* ``PULocationID``: TLC Taxi Zone in which the taximeter was engaged. These id's correspond with one of these city zones:

<img src="https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/taxi_zone_map_manhattan.jpg" width="400">

Other data sources:
- [Polygon shapefile](https://archive.nyu.edu/handle/2451/36743): Represents the boundaries zones for taxi pickups as delimited by the New York City Taxi and Limousine Commission (TLC).
- Weather (precipitation forecast): scraped from [www.wunderground.com](https://www.wunderground.com/hourly/us/ny/new-york-city)

# Weather
# City zones classification
# Massive events: date and location
# Other data sources