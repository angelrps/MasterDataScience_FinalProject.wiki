***This section shows the work done in the notebook [Web_Scrapping_Weather.ipynb](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/notebooks/Web_Scrapping_Weather.ipynb). If you want to read/run the whole code feel free to open it up. It is fully commented.***

In this notebook I have developed and tested the code to scrape weather data from *wunderground.com*. Once the code was working nicely, I have implemented a function that I can run within the ``streamlit_app.py`` script.

I wanted to use precipitation forecast to make the predictions.

www.wunderground.com seems to have some security feature which blocks known spider/bot user agents (like ```urllib``` used by python). I have tried it myself and I couldn´t get the page source. This makes sense because they want you to pay for their API.

If you don´t want to pay (like me) you have to simulate that you are accessing from a known browser user agent (i.e. Chrome).

This is why I use **Selenium WebDriver**. WebDriver drives a browser natively, as a user would.

### REQUIREMENTS
- Install selenium ```!pip install selenium```
- An executable file ```chromedriver.exe```is provided within the ```./notebook```folder.
- Make sure that ```chromedriver.exe``` location matches with the one specified here:<br>
```driver = webdriver.Chrome(executable_path='./chromedriver.exe', options=options)```.  
If you have cloned the repository and run the Jupyter Notebook Server from the ``notebook`` folder, all relative paths should be fine.

## ```scrape_data()``` function
**Inputs**:
- Today`s day.
- Number of days I want to scrape data of.  

**Output**:
- Data Frame with two columns: ```dayhour```and ```precipitation```

```python
def scrape_data(today, days_in):
    # import libraries
    import numpy as np
    import pandas as pd
    from datetime import date, timedelta
    from selenium import webdriver
    from selenium.webdriver.common.by import By
    from selenium.webdriver.support.ui import WebDriverWait
    from selenium.webdriver.support import expected_conditions as EC

    # Use .format(YYYY, M, D)
    lookup_URL = 'https://www.wunderground.com/hourly/us/ny/new-york-city/date/{}-{}-{}.html'

    options = webdriver.ChromeOptions();
    options.add_argument('headless'); # to run chrome in the backbroung

    driver = webdriver.Chrome(executable_path='./chromedriver.exe', options=options)

    start_date = today + pd.Timedelta(days=1)
    end_date = today + pd.Timedelta(days=days_in + 1)

    df_prep = pd.DataFrame()

    while start_date != end_date:
        timestamp = pd.Timestamp(str(date.today())+' 00:00:00')
        
        print('gathering data from: ', start_date)
        
        formatted_lookup_URL = lookup_URL.format(start_date.year,
                                                 start_date.month,
                                                 start_date.day)

        driver.get(formatted_lookup_URL)
        rows = WebDriverWait(driver, 60).until(EC.visibility_of_all_elements_located((By.XPATH, '//td[@class="mat-cell cdk-cell cdk-column-liquidPrecipitation mat-column-liquidPrecipitation ng-star-inserted"]')))
        for row in rows:
            hour = timestamp.strftime('%H')
            prep = row.find_element_by_xpath('.//span[@class="wu-value wu-value-to"]').text
            # append new row to table
            df_prep = df_prep.append(pd.DataFrame({"dayhour":[str(start_date.day)+hour], 'Precipitation':[prep]}),
                                     ignore_index = True)
            
            timestamp += pd.Timedelta('1 hour')

        start_date += timedelta(days=1)
    return df_prep
```

## Test the function
```python
from datetime import date, timedelta
import pandas as pd
pd.options.display.max_columns = None
pd.options.display.max_rows = None

d = scrape_data(date.today(), 2)
d
```
![web scraping](https://github.com/angelrps/MasterDataScience_FinalProject/blob/master/img/WebScraping_1.gif)