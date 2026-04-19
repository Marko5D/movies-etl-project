Markdown

# Movies ETL Project

## Overview
This project implements an ETL process in Pyhton using the pandas library.

The program:
- loads movie data from a CSV file,
- filters movies by country,
- calculates movie balance using 'box_office - budget',
- sorts movies by profitability,
- selects the top 10 most profitable movies,
- exports results into separate Excel files.

## Technologies used
- Python
- Pandas
- openpyxl

## Project structure
- 'main.py' - main ETL logic
- 'DMSP4-Task_02-movies.csv' - input dataset
- 'output/' - generated Excel reports

## Output files
The script generates:
- 'top10_USA.xlsx'
- 'top10_Russia.xlsx'
- 'top10_UK.xlsx'
- 'top10_South_Korea.xlsx'

## How to run
'''bash
python main.py

Author
    Marko Drazic