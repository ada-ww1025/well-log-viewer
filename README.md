# Well Log Viewer

An interactive well log viewer built with Python and HTML from scratch.

## What it does
- Loads a real LAS file from the Volve North Sea oil field
- Cleans and exports the data using Python and lasio
- Displays 5 petrophysical curves in a browser-based viewer

## How to run it
1. Install dependencies: `pip install lasio pandas numpy jupyter`
2. Download the LAS file from Andy McDonald's dataset
3. Run `explore.ipynb` to generate `well_log_data.json`
4. Open `viewer.html` in your browser and load the JSON file

## Data
Volve field open dataset, well 15/9-19, North Sea (Equinor)

## Built with
Python, lasio, pandas, HTML, CSS, JavaScript