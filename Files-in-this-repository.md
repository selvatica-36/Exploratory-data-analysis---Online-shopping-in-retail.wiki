## [Python scripts](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/tree/main/scripts)
- [`db_utils.py`](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/blob/main/scripts/db_utils.py): Contains utility class and methods to connect to AWS RDS and download the dataset locally. 
- [`info_extractor.py`](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/blob/main/scripts/info_extractor.py): Contains class with methods to extract dataframe information and slice the dataframe as needed.
- [`transformer.py`](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/blob/main/scripts/transformer.py): Contains class with methods to perform data cleaning and transformations on the dataframe.
- [`plotter.py`](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/blob/main/scripts/plotter.py): Contains class with methods to perform some data visualisations such as discrete and continuous distributions, correlation matrices and quantile-quantile plots.
- [`statistical_tests.py`](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/blob/main/scripts/statistical_tests.py): Contains class with methods to perform sstatistical tests on the data, such as chi2 or Agostino's K2 normality test.
- [`outlier_detector.py`](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/blob/main/scripts/outlier_detector.py): Contains class with methods to perform statistical tests and detect outliers in the data.

## Jupyter notebooks
- [`EDA_customer_activity.ipynb`](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/blob/main/EDA_customer_activity.ipynb): Notebook containing the full EDA process and the data cleaning and transformations: handling of nulls, skewness and collinearity analysis.
- [`business_analysis_report.ipynb`](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/blob/main/business_analysis_report.ipynb): Notebook containing the final business analysis and visualisations, in response to various queries  of interest.

## [Data files](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/tree/main/data)
- `customer_activity.csv`: Raw dataset downloaded from RDS.
- `ML_preprocessed_data.csv`: preprocessed dataset ready for ML algorithms. Processing has dealt with data types, missing data (imputing nulls/dropping rows) and overly correlated columns (by dropping column). Data has also been transformed to fit a normal distribution.
- `cleaned_skewed_data.csv`: preprocessed dataset for data analysis and visualisation. Processing has dealt with data types and missing data (imputing nulls/dropping rows) only.