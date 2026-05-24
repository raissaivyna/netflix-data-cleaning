# Netflix Data Cleaning

Cleaning and preprocessing the Netflix shows dataset using Python and Pandas.

## Dataset

Netflix Movies and TV Shows dataset from Kaggle.
Source: https://www.kaggle.com/datasets/shivamb/netflix-shows

Place the dataset at: data/netflix_titles.csv

## What was cleaned

- Missing values in director, cast, country filled with "Unknown"
- Rows with missing date_added, rating, duration removed (17 rows)
- duration column split into duration_int and duration_type
- date_added converted from string to datetime
- year_added and month_added extracted from date_added

## Results

- Original rows: 8807
- Clean rows: 8790
- Original columns: 12
- Final columns: 16
- Missing values remaining: 0

## Technologies

- Python 3
- Pandas
- Jupyter Notebook

## How to run

    jupyter notebook

Open netflix-data-cleaning.ipynb and run all cells.
