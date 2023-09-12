It is possible to extrapolate some data from the df:

    df.groupby('colname')['other or same column'].method()
    df.groupby(['colname1', 'colname2'])['other or same column'].method()

Methods: 
    
    mean() 
    agg() 
    count() size()     #counts number of occurence without NaN or with NaN