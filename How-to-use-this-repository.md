## Data extraction from AWS RDS

- Execute the [`db_utils.py`](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/blob/main/scripts/db_utils.py) script directly. You will need your own credentials (AiCore credentials are not provided here). This script contains the class and methods to connect to a remote AWS RDS database using SQLAlchemy. The script contains a `if __name__ == '__main__':` section that will be executed when running the script in the terminal (command line):
``` 
python db_utils.py
```

## Data loading, EDA and Sales Analysis
- [`scripts` folder](https://github.com/selvatica-36/Exploratory-data-analysis---Online-shopping-in-retail/tree/main/scripts): The python scripts enclosed here contain utility classes for different purposes (plotting, data cleaning, etc.). They contain methods that will be used mostly within the Jupyter notebooks for EDA and analysis. To import our custom classes into the notebooks, I included import statements at the beginning of the notebooks:
```
from scripts.transformer import DataTransform
```
I then created instances of my classes within the notebooks, and used their methods as needed.