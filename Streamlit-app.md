I have created an Streamlit application to develop the front end. This application scrapes weather precipitation data from ```www.wunderground.com``` prior to calculate and show predictions on the screen. The web scraping takes about 20 seconds but it just needs to be done once.  

This 'waiting time' is the reason I have divided the work into two notebooks:
1. **```Streamlit.ipynb```**: contains code and creates script file ```streamlit_app.py```.
2. **```Streamlit_JustRun.ipynb```**: it just run the ```.py```script to build the local server.

This way I can keep ```Streamlit_JustRun.ipynb``` running (with the server open) while I do tests or edit the script ```.py``` file and see the changes in real time, without having to scrape data every time I change the script.

* [```Streamlit.ipynb```](#Streamlit.ipynb)
    * [1_Requirements](#1_Requirements)

# Streamlit.ipynb
***If you want to read/run the whole code feel free to open the notebook: [Streamlit.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Streamlit.ipynb). It is fully commented.***


## 1_Requirements