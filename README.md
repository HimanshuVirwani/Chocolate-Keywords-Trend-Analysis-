# German Chocolate Market - Google Trends Analysis

## Description

This project analyzes Google Trends data for various chocolate and sweet-related keywords in the German market. The goal is to explore and visualize the search interest over time for different product categories, such as diabetic chocolate, fair-trade chocolate, vegan chocolate, and more. This analysis can provide insights into consumer interest and market trends. 🍫📊 🇩🇪

## Features

* **Data Ingestion**: Loads multiple CSV files containing weekly Google Trends data.
* **Data Cleaning and Preprocessing**: Converts the 'Week' column to datetime objects, sets it as the index, and handles missing values.
* **Data Transformation**: Resamples the weekly data into monthly averages for a clearer trend overview.
* **Data Aggregation**: Merges data from all keywords into a single, comprehensive DataFrame.
* **Time-Series Visualization**:
    * Generates individual time-series plots for each keyword to show its trend over time.
    * Creates a bar chart to compare the total search interest across all keywords for the entire period.
* **Temporal Heatmap**: A heatmap that visualizes the search interest for each keyword against each year, making it easy to spot annual trends and popular years for specific keywords.
* **Geospatial Analysis**: Utilizes GeoPandas to plot a map of Germany, highlighting which regions have the highest search interest for each keyword.

## Data Sources

The analysis is based on weekly Google Trends data for the following German keywords from July 2020 to July 2025:

* Diabetiker Schokolade (Diabetic Chocolate)
* Fair-Trade schokolade (Fair-Trade chocolate)
* gesunde Schokolade (healthy chocolate)
* Protein Schokolade (Protein Chocolate)
* Süßigkeiten ohne Zucker (Sweets without sugar)
* Vegan Schokolade (Vegan Chocolate)
* gummibear (gummy bear)
* zuckerfreie schokolade (sugar-free chocolate)

## Usage

To run this analysis, you will need to have Jupyter Notebook or a compatible environment installed.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd your-repository-name
    ```
3.  **Place your CSV files** in the project directory or update the file paths in the notebook.
4.  **Open the notebook and run the cells.**

## Dependencies

This project relies on the following Python libraries:

* pandas
* matplotlib
* seaborn
* geopandas

You can install them using pip:

```bash
pip install pandas matplotlib seaborn geopandas
