This folder is intentionally empty (apart from this file).

The hydro importer (data-pipelines/europe/_hydro/hydro_DB.py) expects this folder.
The industrial case does not use reservoir inflow time series for NL/BE; hydro for the
neighbouring countries comes from the Pan-European dataset (hydro_db).
If no *.csv files are present here, the importer skips the inflow import.
