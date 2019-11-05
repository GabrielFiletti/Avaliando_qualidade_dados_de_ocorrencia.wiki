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

**geo:** geocode reverse address information 

**df_location_sample:** sampled dataset from df_filtered

**stopwords:** variable that contains stopwords.txt content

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

`addTaxonomicLevel`: Function that returns the sum of the missing values by columns

`extractTaxonomy`: Functin that gets a copy of df_data columns

`filterFields`: Function that search for species in df_data

`getTaxonomy`:Function that gets the name of columns from TAXONOMY_COLUMNS

`parseFloat`: Function that implements a parseFloat function

`removeStopWords`: Function that removes stop words

`removeNonAscii`: Function that removes non ASCII character 

`reverseGeocode`: Fuction to gets address informations by latitude and longitude

`setMapZoom`: Function to sets map zoom by latitude and longitude

`checkCoordinates`:


