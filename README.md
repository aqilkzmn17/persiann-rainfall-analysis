# PERSIANN Rainfall Analysis and Machine Learning Framework

Streamlit dashboard for the Sabah rainfall study and analysis of Malaysian station coordinates.

## Run locally

Install the dependencies in a Python environment, then start Streamlit from the repository root.

    python -m pip install -r requirements.txt
    python -m streamlit run outputs/week9_dashboard/streamlit_app.py

Open the local URL displayed by Streamlit.

## Analyze your own Malaysian locations

Obtain the PERSIANN Malaysia NetCDF archive separately. Set PERSIANN_ARCHIVE_DIR to the folder containing the PERSIANN_Malaysia_*.nc files before starting Streamlit. In PowerShell, for example:

    $env:PERSIANN_ARCHIVE_DIR = 'C:/path/to/malaysia-archive'

Under Upload your data, use the coordinate CSV template, then upload your coordinates and click Analyze locations. The archive provides satellite rainfall estimates. The bundled Sabah study views use the supplied study results.

Saved analyses are stored locally. Extract the Complete Analysis ZIP and open OPEN_REPORT.html to view the interactive report offline.
