# Attributes:



# Dependencies:

### Imports:

`import pandas as pd`

`import numpy as np`

`import textdistance`

`import folium`

`import string`

`import os`

`import re`

from statistics import mean 
from opencage.geocoder import OpenCageGeocode
from unidecode import unidecode


### Required files:

* PortalBio 00002.csv

* PortalBio 00043.csv

* PortalBio 00555.csv

* PortalBio 03912.csv

* PortalBio 58411.csv

### Program Definitions

* `taxonomy_columns #filter to taxonomy level`

* `location_columns #filter to location`

* `key #geocode key`

* `url #archive location`
