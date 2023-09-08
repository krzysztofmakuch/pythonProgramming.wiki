Import as: `import pandas as pd`
Data in dataframes. Basic operations:

    dataframe.head() - first few rows
    df.info() # column names, data types, are there any NaN
    df.shape() # (number of rows, columns)
    df.describe() # mean, median etc.
    df. values()
    df.columns() # column names
    df. index # cols numbers


    df.sort_values("col_name")
    df.sort_values("col_name", ascending = False)

    df.sort_values("size", ascending = False)
    df.sort_values(["name","surname"], ascending = False)