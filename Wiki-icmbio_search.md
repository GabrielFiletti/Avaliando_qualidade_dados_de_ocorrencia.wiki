## Attributes:

**url:** archive location

**key:** geocode key

**taxonomy_columns:** filter to taxonomy level

**location_columns:** filter to location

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

`import textdistance`

`import folium`

`import string`

`import os`

`import re`

`from statistics import mean `

`from opencage.geocoder import OpenCageGeocode`

`from unidecode import unidecode`

### Functions

`__init__`: Constructor method

`getColumns`: Function to get dataframe columns name

`checkEmpty`: Function to check empty or "Sem Informação"

`getLastFilled`: Function to search for last filled column

`addTaxonomicLevel`:

`extractTaxonomy`:

`filterFields`:

`parseFloat`: Function that implements a parseFloat function

`removeStopWords`: Function that removes stop words

`removeNonAscii`: Function that removes non ASCII character 

`reverseGeocode`: Fuction to get address informations by latitude and longitude

`setMapZoom`: Function to set map zoom by latitude and longitude

`checkCoordinates`:


