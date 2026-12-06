# My First Data Analysis Project: Crimes Against Women in India

This was my first beginner-level data analysis project. I used a single CSV dataset to practice the basic steps of exploring, summarizing, and visualizing data with Python.

The dataset covers recorded cases across Indian states from 2001 to 2021. This project is a learning exercise in exploratory data analysis (EDA), not a complete study of crime prevalence, causes, or policy outcomes.

## Questions I explored

- How do recorded case counts change across years?
- How do the recorded crime categories compare?
- Which states have the highest recorded counts in selected categories?
- How do the category counts move together in the dataset?

## My analysis workflow

1. Loaded the CSV into a pandas DataFrame.
2. Inspected the columns, data types, summary statistics, and missing values.
3. Removed an index column that was not part of the analysis.
4. Grouped records by year and state to summarize counts.
5. Created charts to compare trends and categories.
6. Used a correlation matrix as a basic exploratory check.
7. Collected the analysis and visuals in a Jupyter notebook and report.

## Tools

- Python
- pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- Jupyter Notebook

## Files

- `CrimesOnWomenData.csv` — the dataset used in the notebook.
- `Crimes On Women-checkpoint.ipynb` — the exploratory analysis.
- `Crimes Report.pdf` — the project report.

## What I learned

This project helped me practice reading a dataset, checking its structure and missing values, using `groupby` summaries, creating visualizations, and writing down observations. It was an early step in my learning journey, and it gave me a foundation to build more careful analytics projects.

## Important limitations

- The analysis uses one included CSV file; it does not combine multiple data sources.
- The values are recorded case counts, not population-adjusted crime rates. Larger counts alone do not establish that a state is less safe.
- Differences in reporting, population, and data collection can affect comparisons.
- Correlation between columns does not show that one factor caused another.
- The charts are descriptive and should not be treated as forecasts or policy recommendations.

## Run the notebook

Install the libraries if needed:

```bash
python -m pip install pandas numpy matplotlib seaborn plotly jupyter
```

Then open `Crimes On Women-checkpoint.ipynb` in Jupyter Notebook or JupyterLab from the project folder.
