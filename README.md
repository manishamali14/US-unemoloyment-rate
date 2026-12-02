# US County Unemployment Rate Analysis

## About the Project

In this project I explored monthly unemployment rates for US counties from 1990 to 2016. I wanted to understand how unemployment changed over time, which states and counties were hit the hardest, whether there is a seasonal pattern, and how recessions affected unemployment across the country.

The project covers the full process from loading a messy nested JSON file, cleaning and checking the data, to analysing it and writing up what I found.

## Objectives

* Clean and prepare county level unemployment data for analysis
* Check how complete the data is for each state
* Compare unemployment before, during and after recessions
* Find the states and counties with the highest and lowest unemployment
* Look for seasonal patterns across the months of the year
* Measure how big the gap is between counties within the same state

## Dataset

The data is a nested JSON file (`result.json`) organised by year, month, state and county. It is too large to upload here, so it is available on Kaggle: [US Unemployment Rate Analysis dataset](https://www.kaggle.com/datasets/manishamali/us-unployment-rate-analysis).

After flattening the file I ended up with:

* 885,548 monthly records
* 2,885 counties across 47 states
* 27 years of data (1990 to 2016)

Alaska, Florida and Georgia are not included in the dataset.

## Requirements

* Python 3
* Jupyter Notebook (or a Kaggle notebook)
* Libraries: pandas, matplotlib, seaborn

## Tools and Technologies

* **Python** for all the analysis
* **Pandas** for loading, cleaning and grouping the data
* **Matplotlib and Seaborn** for the charts
* **Jupyter Notebook / Kaggle** to run and present the work
* **GitHub** to share the project

## Project Process

**1. Data Loading**

The JSON file was nested several levels deep, so I wrote a loop to flatten it into a table with Year, Month, State, County and Unemployment Rate. I skipped the yearly averages because they would count every county twice.

**2. Data Cleaning**

* Trimmed extra spaces in the text columns
* Converted Year and Unemployment Rate to numbers
* Checked for missing values, invalid month names and rates outside 0 to 100
* Removed exact duplicate rows
* Created a proper Date column and set the months in calendar order
* Kept the very high rates (above 50%) and the 0% rates because they are real values from very small counties

None of the checks found any problems, so no rows were dropped. However, about 49,000 county months (5.3%) are simply not in the source file, mostly in Louisiana and Texas. I decided not to impute them because most of the gaps are full missing years, and filling them in would mean making up data.

**3. Feature Creation**

I added a recession label to every record using three recession periods: the early 1990s recession, the 2001 recession and the Great Recession (December 2007 to June 2009).

**4. Exploratory Analysis**

* Data coverage by state
* Average unemployment over time with recessions highlighted
* States with the highest and lowest average unemployment
* Monthly seasonality using a boxplot
* Top 15 highest county unemployment rates
* Yearly gap between the highest and lowest county rates within each state

## Key Insights

* **Recessions push unemployment up.** The highest monthly average was 10.6% in January 2010, just after the Great Recession, and the lowest was 3.76% in October 2000.
* **Location matters.** Nebraska had the lowest average rate (3.11%) and Arizona the highest (9.27%).
* **Unemployment is seasonal.** January had the highest average (7.22%) and October the lowest (5.47%).
* **Some counties hit extreme levels.** San Juan County, Colorado reached 58.4% in January 1992.
* **County gaps narrowed over time.** The gap within states was widest in 1992 and smallest in 2007.
* **Coverage is uneven.** 41 states are complete, but Louisiana has only 31% and Texas is missing 2008 and 2009.

## Recommendations for Reducing Unemployment

* **Act early in recessions.** Unemployment kept rising after the Great Recession ended, so support should continue into the recovery.
* **Target the hardest hit areas.** Counties like San Juan, CO and Starr, TX went above 40%, which national averages hide.
* **Invest in high unemployment regions.** States like Arizona, California and Mississippi stayed well above the Plains states throughout.
* **Plan for seasonal job losses.** Unemployment peaks every January, so off season work and training could help.
* **Improve data collection.** Missing years, especially during recessions, make it harder to spot problems early.

## Future Improvements to This Project

* Add the missing states and years from Bureau of Labor Statistics data
* Weight counties by labour force size instead of treating them equally
* Extend the data past 2016 to include the COVID 19 period
* Add a county level map and test whether the recession increases are statistically significant

## How to Run

Download `result.json` from the Kaggle link above, install pandas, matplotlib and seaborn, update the file path in the first code cell, then run the notebook. You can also run it directly on Kaggle by adding the dataset to a notebook there.

## Author

**Manisha Mali**

[LinkedIn](https://www.linkedin.com/in/manisha-mali-970b44129/)
