# My First Data Analysis Project: Crimes Against Women in India

This was my first beginner-level data analysis project. I used one CSV file to practice the basic steps of exploring, summarizing, and visualizing data with Python.

The dataset covers recorded cases across Indian states and union territories from 2001 to 2021. This is a learning exercise in exploratory data analysis (EDA), not a complete study of crime prevalence, causes, or policy outcomes.

## Start here

Open [crime_data_analysis_first_project.ipynb](crime_data_analysis_first_project.ipynb) for the clean, beginner-friendly walkthrough. It covers loading the CSV, checking its structure, standardizing state labels, reviewing missing values, summarizing counts, and creating a few charts.

## Questions I explored

- How do recorded category counts change across years?
- How do the recorded crime categories compare?
- Which states or union territories have the largest recorded counts?
- What basic patterns are visible in the charts?

## Analysis workflow

1. Load the CSV into a pandas DataFrame.
2. Inspect columns, data types, summary statistics, and missing values.
3. Remove the unused index column and standardize state/region labels.
4. Group records by year and state to summarize counts.
5. Create charts to compare trends and categories.
6. Write down observations and limitations.

## Tools

- Python
- pandas
- Matplotlib and Seaborn
- Jupyter Notebook

## Files

- `crime_data_analysis_first_project.ipynb` — the clean beginner walkthrough and recommended starting point.
- `CrimesOnWomenData.csv` — the included dataset.
- `Crimes On Women-checkpoint.ipynb` — the original exploratory notebook, preserved for reference.
- `Crimes Report.pdf` — the earlier report created with the original analysis.

## What I learned

This project helped me practice reading a dataset, checking its structure and missing values, standardizing labels, using `groupby` summaries, creating visualizations, and writing down observations. It was an early step in my learning journey and a foundation for more careful analytics projects.

## Important limitations

- The analysis uses one included CSV file; it does not combine multiple data sources.
- The values are recorded case counts, not population-adjusted crime rates. Larger counts alone do not establish that a state or union territory is less safe.
- Differences in population, reporting, and data collection can affect comparisons.
- The sum across categories may not represent unique incidents if category definitions overlap.
- Correlation and visual patterns do not establish cause and effect.
- The charts are descriptive, not forecasts or policy recommendations.

## Run the notebook

Install the required libraries if needed:

```bash
python -m pip install pandas matplotlib seaborn jupyter
```

Open `crime_data_analysis_first_project.ipynb` in Jupyter Notebook or JupyterLab from the project folder. Keep `CrimesOnWomenData.csv` beside the notebook.
