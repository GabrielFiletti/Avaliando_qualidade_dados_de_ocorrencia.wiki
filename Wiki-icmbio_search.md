## Attributes:
**url:** CSV local file path or url

**df_data:** pandas dataframe with csv content

**data_info:** shape of raw data

**df_columns:** columns of df_data

**df_dataNAN:** pandas dataframe of 0/1's being 1 for missing data in df_data

**df_data_missing:** summary of df_dataNAN in % of missing data

**df_taxonomy_info:** summary of observations by available taxonomic level

**df_taxonomy:** pandas subset of df_data containing only taxonomic info

**df_filtered:** copy of pandas filtered by the method filterFields

**filtered_info:** shape of filtered dataset

**df_location_sample:** randomly sampled dataset from df_filtered

**observations_map:** folium map object with position of each observation in the sampled dataset

## Dependencies:

### Imports:

`import pandas as pd`

`import numpy as np`

`import folium`

`from statistics import mean`

`from IPython.display import Markdown`

`from opencage.geocoder import OpenCageGeocode`




TAXONOMY_COLUMNS = ['Filo', 'Classe', 'Ordem', 'Familia', 'Genero', 'Especie']
LOCATION_COORDINATES = ['Pais', 'Estado/Provincia', 'Municipio', 'Latitude', 'Longitude']

key = '<your-opencagegeocode-key>'
geocoder = OpenCageGeocode(key)

from importlib import reload
import RUBIA; reload(RUBIA)

LOCATION_SAMPLING = 10 # number of locations to check and plot in the map

url = "<your-csv-file-path>"