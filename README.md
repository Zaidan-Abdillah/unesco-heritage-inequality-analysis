# unesco-heritage-inequality-analysis
Independent Data Science project: analysis of the global distribution and concentration of UNESCO World Heritage Sites using Python.

## Overview
This project analyzes the global distribution of UNESCO World Heritage Sites across regions and countries. It uses Python for data cleaning, exploratory data analysis (EDA), geographic visualization, and statistical analysis to examine patterns in the distribution of recorded heritage sites.

## Results
- 1,271 World Heritage Sites included after data cleaning.
- Europe and North America had the highest number of sites (586), followed by Asia and the Pacific (313).
- The top 10 countries accounted for 33.50% of all country-site associations.
- The Gini coefficient was 0.584, indicating a concentration of World Heritage Site associations across countries.

## Data
- `unesco_heritage_raw.csv`: Original dataset obtained from the UNESCO World Heritage List.
- `unesco_heritage_clean.csv`: Dataset after cleaning and preprocessing.
- `unesco_heritage_inequality_analysis.ipynb`: Python notebook containing the complete analysis and visualizations.

## Method
1. Obtain the UNESCO World Heritage List dataset from UNESCO DataHub and save it as `unesco_heritage_raw.csv`.
2. Clean the dataset by processing geographic coordinates, removing records without valid coordinates, and removing duplicate records.
3. Analyze the distribution of World Heritage Sites across UNESCO regions.
4. Split and expand the participating countries for transboundary sites to examine country-site associations.
5. Calculate the Top 10 Share and Gini coefficient to examine the concentration of site associations across countries.
6. Visualize geographic distribution using Plotly and regional and country-level distributions using Matplotlib.

## Notes
- Country-level counts represent country-site associations, not necessarily unique sites within individual countries. Transboundary sites are counted for each participating country.
- The analysis examine the distribution of recorded World Heritage Sites, not the quality or effectiveness of heritage preservation.

## Author
Ahmad Zaidan Abdillah  
SMA Negeri 17 Makassar  
Independent Data Science Project, December 2026
