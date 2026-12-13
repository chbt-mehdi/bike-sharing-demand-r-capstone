# Bike-Sharing Demand Prediction in Seoul (IBM Data Science with R Capstone)

> Predicting the hourly number of rented bikes in Seoul from weather and time data with R (rvest, httr, tidyverse, SQL, tidymodels, Shiny): the best regularized linear model reaches an R-squared of 0.77 and an RMSE of about 301 bikes per hour on the test set.

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![tidyverse](https://img.shields.io/badge/tidyverse-1A162D?logo=tidyverse&logoColor=white)
![tidymodels](https://img.shields.io/badge/tidymodels-CA225E)
![Shiny](https://img.shields.io/badge/Shiny-13A6E0?logo=rstudioide&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?logo=sqlite&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

![Shiny dashboard showing the weather forecast and predicted bike demand for Seoul](images/shiny-dashboard-seoul-forecast.png)

## Business Question

A bike-sharing operator needs enough bikes available at every hour of the day without keeping too many idle. This capstone project of the IBM "Data Science with R" course (part of the IBM Data Analytics with Excel and R certificate) works through that problem in five weeks:

1. Which weather and time variables drive the hourly number of rented bikes in Seoul?
2. How well can a linear regression model predict that number?
3. Can the model be combined with a weather forecast to show the expected demand in other cities on a map?

## Data

- **Seoul bike-sharing demand** (course dataset): `raw_seoul_bike_sharing.csv`, 8,760 hourly rows and 14 columns, from 1 December 2017 to 30 November 2018. After removing rows without a bike count, 8,465 rows remain.
- **Key fields:** `RENTED_BIKE_COUNT` (target), `DATE`, `HOUR`, `TEMPERATURE`, `HUMIDITY`, `WIND_SPEED`, `VISIBILITY`, `DEW_POINT_TEMPERATURE`, `SOLAR_RADIATION`, `RAINFALL`, `SNOWFALL`, `SEASONS`, `HOLIDAY`, `FUNCTIONING_DAY`.
- **Bike-sharing systems worldwide:** table scraped from the Wikipedia page [List of bicycle-sharing systems](https://en.wikipedia.org/wiki/List_of_bicycle-sharing_systems) (`raw_bike_sharing_systems.csv`).
- **Weather forecasts:** 5-day forecasts in 3-hour steps collected from the [OpenWeather API](https://openweathermap.org/api) (`raw_cities_weather_forecast.csv`).
- **World cities** (course dataset): name, coordinates and population of about 26,500 cities (`raw_worldcities.csv`).
- All CSV files are in the repository. The two modelling scripts of week 4 read the prepared dataset directly from the course's cloud storage URL.

## Approach

1. **Week 1, data collection.** Scraped the Wikipedia table with `rvest` and wrote a function that calls the OpenWeather forecast API with `httr` for a list of cities and returns one data frame.
2. **Week 2, data wrangling.** With regular expressions and `stringr`: standardized column names, removed reference links such as `[12]` and extracted the numeric part of the bicycle counts. With `dplyr`: dropped rows with a missing bike count, filled missing temperatures with the summer average, created indicator columns for season, holiday, functioning day and hour, and rescaled the numeric columns.
3. **Week 3, exploratory analysis.** SQL queries run from R (`RODBC`, IBM Db2) on the four tables, including aggregations, a subquery and a join between cities and bike-sharing systems. Then `ggplot2` charts: time series, histogram with density curve, scatter plots and boxplots by hour and season.
4. **Week 4, modelling with `tidymodels`.** Baseline linear regressions on a 75/25 split (weather variables only, then all variables). Refinements on an 80/20 train/test split (seed 1234): polynomial terms, interaction terms, and elastic net regularization with `glmnet` (penalty 0.2, mixture 0.5). Five candidate models were compared on R-squared and RMSE.
5. **Week 5, Shiny dashboard.** A Leaflet map of five cities (Seoul, Suzhou, London, New York, Paris). The app requests the 5-day forecast for each city, applies a saved regression model (`model.csv`: temperature, humidity, wind speed, visibility, season and hour) and classifies the predicted demand as small, medium or large. Selecting a city shows its temperature trend, predicted bike count trend and predicted demand against humidity.

## Key Results

Exploration (SQL and ggplot2 notebooks):

- The busiest hour in the data is 19 June 2018 at 18:00, with 3,556 bikes rented.
- Average hourly rentals by season: summer 1,034, autumn 924, spring 746, winter 225.
- The highest average by season and hour is summer at 18:00 (2,135 bikes). Demand shows two daily peaks, around 8:00 and 18:00, in every season.

![Boxplots of rented bike count by hour, one panel per season](images/hourly-demand-by-season-boxplots.png)

![Rented bike count against temperature, by season and hour](images/temperature-vs-demand-by-season.png)

Modelling (test set, 20% of the data). The notebook and the R script contain two separate runs with slightly different formulas for some candidates, so both sets of scores are shown:

| Model | Notebook run: R-squared | Notebook run: RMSE | `model_results_df.csv` (R script): R-squared | `model_results_df.csv`: RMSE |
|---|---|---|---|---|
| Model 1: polynomial + interaction terms, elastic net | 0.774 | 301 | 0.785 | 294 |
| Model 2: main effects only (no polynomial or interaction terms), elastic net | 0.610 | 396 | 0.671 | 366 |
| Model 3: fewer polynomial and interaction terms, elastic net | 0.665 | 366 | 0.667 | 366 |
| Model 4: other combination of polynomial and interaction terms, elastic net | 0.739 | 324 | 0.760 | 310 |
| Model 5: other combination of polynomial and interaction terms, elastic net | 0.725 | 332 | 0.733 | 329 |

- Model 1 is the best in both runs and meets the targets set by the course (RMSE below 330, R-squared above 0.72).
- The same formula fitted with plain `lm` (no regularization) scores almost the same on the test set (R-squared 0.7735, RMSE 301.5 against 0.7736 and 301.4 with elastic net), so the penalty changed very little here.
- The baseline notebook of week 4 is stored without its outputs, so no baseline score is reported here.
- The Q-Q plot of the best model shows that predictions (red) stay below the actual values (green) for the highest demand levels: the model underestimates peak hours.

![R-squared of the five candidate models](images/model-r-squared-comparison.png)

![Q-Q plot of actual values (green) and predictions (red) for the best model](images/qq-plot-best-model.png)

Takeaway: demand follows hour of day, season and temperature. A linear model with polynomial and interaction terms explains about 77% of the variance on the test set but underestimates the busiest hours.

## Repository Structure

```
bike-sharing-demand-r-capstone/
├── week 1/
│   ├── task 1/scraping/
│   │   ├── lab-jupyter-data-collection-webscraping.ipynb   scraping the Wikipedia table with rvest
│   │   └── raw_bike_sharing_systems.csv                    scraped table
│   └── task 2/API/
│       ├── lab-jupyter-data-collection-apicall.ipynb       OpenWeather API calls with httr
│       ├── raw_cities_weather_forecast.csv                 5-day forecasts
│       ├── raw_seoul_bike_sharing.csv                      hourly rentals and weather in Seoul
│       └── raw_worldcities.csv                             world cities
├── week 2/
│   ├── task 1/1 regex/
│   │   ├── lab-jupyter-data-wrangling-with-regex (1).ipynb cleaning with regular expressions
│   │   └── bike_sharing_systems.csv                        cleaned systems table
│   └── task 2/2 dplyr/
│       ├── lab-jupyter-data-wrangling-with-dplyr.ipynb     missing values, indicator columns, scaling
│       ├── seoul_bike_sharing.csv                          cleaned data
│       ├── seoul_bike_sharing_converted.csv                with indicator columns
│       ├── seoul_bike_sharing_converted_normalized.csv     with indicator and rescaled columns
│       └── final/
│           ├── seoul_bike_sharing (1).csv
│           ├── seoul_bike_sharing_converted.csv
│           └── seoul_bike_sharing_converted_normalized (1).csv
├── week 3/
│   ├── 4 csv/                                              the four tables loaded into the database
│   │   ├── bike_sharing_systems.csv
│   │   ├── cities_weather_forecast.csv
│   │   ├── seoul_bike_sharing.csv
│   │   └── world_cities.csv
│   ├── task 1/sql eda/Lab-SQL-EDA.ipynb                    exploratory analysis with SQL
│   └── task 2/ggplot2 eda/Lab-ggplot2-EDA.ipynb            exploratory analysis with ggplot2
├── week 4/
│   ├── task 1/
│   │   ├── lab-jupyter-linear-models-baselinse.ipynb       baseline linear models (stored without outputs)
│   │   └── R jupyter-linear-models-baselinse.R             same code as an R script
│   └── task 2/
│       ├── lab-jupyter-linear-models-refinments.ipynb      polynomial, interaction and regularized models
│       ├── r.R                                             same steps as an R script
│       └── model_results_df.csv                            R-squared and RMSE of the five models
├── week 5/
│   └── shiny app/
│       ├── ui.R                                            layout: map, city selector, three plots
│       ├── server.R                                        map and plot logic
│       ├── model_prediction.R                              forecast API call and demand prediction
│       ├── model.csv                                       coefficients of the saved regression model
│       └── selected_cities.csv                             the five cities shown on the map
├── images/                                                 figures used in this README
└── README.md
```

## How to Run

**Notebooks (weeks 1 to 4).** They are Jupyter notebooks with an R kernel. Install R, Jupyter and the `IRkernel` package, then the packages used: `tidyverse`, `rvest`, `httr`, `tidymodels`, `glmnet`, `caret`, `RODBC`. Open the notebooks in week order. The two `.R` scripts in `week 4` can be run directly in RStudio. The SQL notebook of week 3 needs your own IBM Db2 instance loaded with the four files of `week 3/4 csv`.

**OpenWeatherMap key.** The API notebook of week 1 and the Shiny app need a free key from [openweathermap.org](https://openweathermap.org/api). In the notebook, replace `YOUR_API_KEY` with your key. The Shiny app reads the key from the `OWM_API_KEY` environment variable: either run `Sys.setenv(OWM_API_KEY = "your_key")` in the R session before starting the app, or add the line `OWM_API_KEY=your_key` to your `.Renviron` file and restart R.

**Shiny dashboard (week 5).** The app is not hosted online; run it locally:

```r
install.packages(c("shiny", "leaflet", "tidyverse", "httr", "scales"))
Sys.setenv(OWM_API_KEY = "your_key")
shiny::runApp("week 5/shiny app")
```

## Author

**Mehdi Chaibat** — Data Analyst

[Portfolio](https://c-mehdi.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/chaibat-mehdi-data-analyst/) · [GitHub](https://github.com/chbt-mehdi)
