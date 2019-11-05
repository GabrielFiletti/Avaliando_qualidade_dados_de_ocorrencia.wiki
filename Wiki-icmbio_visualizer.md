### Attributes:

* `key`: geocode key

* `url`: archive location

* `biodiversity = bio.getBiodiversity`: class from icmbio_search

* `biodiversity.checkEmpty()`: missing data analysis

* `biodiversity.getTaxonomy()`: run taxonomic analysis

* `biodiversity.getTaxonomy()`: gets taxonomy level from FILTER_VALUES

* `biodiversity.checkCoordinates`: check if latitude and longitude are correct or not

* `biodiversity.df_location_sample`: show map with sampled observations


### Dependencies:

### Imports:

`import package.icmbio_search as bio`

`import streamlit as st`

`import pandas as pd`

`import numpy as np `

`import textdistance`

`import math `

`import os`

### Required files:

* PortalBio 00002.csv

* PortalBio 00043.csv

* PortalBio 00555.csv

* PortalBio 03912.csv

* PortalBio 58411.csv

* TAXONOMY_COLUMNS: List with taxonomy  columns to analyse

* LOCATION_COLUMNS: List with Locations columns to analyse




