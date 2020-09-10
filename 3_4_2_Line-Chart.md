***This section explains the work done in the notebook [FrontEnd_02.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/FrontEnd_02.ipynb). If you want to read/run the whole code feel free to open it up. It is fully commented.***

In this notebook I explore how to create the choropleth map that I want to show in my Streamlit app with ``altair`` (instead of ``bokeh``) and a line chart besides showing pickups evolution over a day. I want both to interact with each other, i.e. if I select a zone in the map, the correspondent line gets selected in the line chart, and viceversa.

This is more of a test/work notebook rather than a finished-code-ready-to-put-in-production.  
I have used this code as a base to create the [Streamlit.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Streamlit.ipynb).

The **final result of this exploration was that I am not able to get such connection between both graphs**. I made a lot of research and there is not documentation or a similar use case that I can learn from.

What I finally did was to incorporate only the ``altair`` line chart to the streamlit app and leave the choropleth map as it was (with ``bokeh``)

* [Data preparation](#Data-preparation)
* [Plot charts](#Plot charts)

