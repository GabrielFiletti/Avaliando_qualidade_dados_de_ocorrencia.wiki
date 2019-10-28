# Attributes:



# Dependencies:

### Imports:

`import streamlit as st`

`import icmbio_search as bio`

`import pandas as pd`

`import numpy as np`

`from IPython.display import Markdown, display`

### Required files:

* PortalBio 00002.csv

* PortalBio 00043.csv

* PortalBio 00555.csv

* PortalBio 03912.csv

* PortalBio 58411.csv

### Program Definitions

* `TAXONOMY_COLUMNS = ['Filo', 'Classe', 'Ordem', 'Familia', 'Genero', 'Especie']`

* `LOCATION_COLUMNS = ['Pais', 'Estado/Provincia', 'Municipio', 'Latitude', 'Longitude']`

* `FILTER_FIELDS = ['Municipio','Filo']`

* `FILTER_VALUES = [['Nova Friburgo','Niquelândia','Vitoria','Natal'],['Mollusca','Magnoliophyta']]`
