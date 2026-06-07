# Netflix 1990s Movie EDA

A small exploratory data-analysis project focused on Netflix movies released between 1990 and 1999. The notebook practices filtering, cleaning, and summarizing a movie dataset with Python.

## Project Status

This is a learning project from a data-science practice workflow. It is best presented as an exploratory notebook that demonstrates basic pandas analysis and visualization.

## Questions Answered

1. What was the most frequent movie duration in the 1990s?
2. How many short action movies under 90 minutes were released in the 1990s?

## Tech Stack

- Python
- pandas
- matplotlib
- seaborn
- Jupyter Notebook

## Features

- Loads and inspects the Netflix dataset
- Cleans the `duration` column by extracting numeric minutes
- Filters movies released from 1990 through 1999
- Calculates the most common 1990s movie duration
- Counts short action movies under 90 minutes
- Visualizes movie duration distribution and top genres

## Key Results

- Most common 1990s movie duration: 94 minutes
- Includes a count of short action movies under 90 minutes

## Project Structure

```text
.
|-- netflix-1990s-movie-eda/
|   `-- data/
|       `-- notebooks/
|           `-- 01_netflix_1990s_eda.ipynb
|-- requirements.txt
`-- README.md
```

## How to Run

```bash
git clone https://github.com/Maxi3010/netflix-1990s-movie-eda.git
cd netflix-1990s-movie-eda
python -m venv .venv
python -m pip install -r requirements.txt
jupyter notebook
```

Open `netflix-1990s-movie-eda/data/notebooks/01_netflix_1990s_eda.ipynb` and run the notebook cells.

## Learning Focus

- Filtering DataFrames with multiple conditions
- Extracting numeric data from text fields
- Using `.mode()` to find common values
- Creating basic exploratory visualizations
- Organizing a small notebook project for GitHub

## License

No license file has been added yet.
