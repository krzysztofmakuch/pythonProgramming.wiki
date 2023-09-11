Import as: `import pandas as pd`. Pandas data is in dataframes. 

Basic operations:

    dataframe.head() - first few rows
    df.info()   # column names, data types, are there any NaN
    df.shape()   # (number of rows, columns)
    df.describe()   # mean, median etc.
    df.values()
    df.columns()   # column names
    df.index   # cols numbers

Sorting by 1 or multiple cols:

    df.sort_values("col_name")
    df.sort_values("col_name", ascending = False)

    df.sort_values("size", ascending = False)
    df.sort_values(["name","surname"], ascending = False)

Write out only values form one or multiple columns:

    df["col_name"]
    df[["name", "surname"]]

Write out data by criteria:

    df[df["pieces"] > 50]    # write out only if there are more then 50 pieces
    df[df["name"] == "Ala"]
    df[df["date"] == "1998-12-24"]
    df[(df["name"] == "Ala") & df["date"] == "1998-12-24"]    # multiple criteria, several col.
    df[df["color"].isin(["red","black"])]    # multiple criteria, 1 col.

    df.iloc(:,:5)    # cols 0 to 5
    df.iloc(1:4, 3:8)    # cols 2 to 4, cols 4 to 8

Adding new column:

    df["new_col"] = df["some_col"]
    df["BMI"] = df["weight"]/df["height"]

Column operations (basic):

    df.sort_values('colname', ascending=True)    # 
    df.drop_duplicates(subset='colname',keep='first')    # keep first/last/False

If series not df, no arguments in brackets for drop_duplicates.


