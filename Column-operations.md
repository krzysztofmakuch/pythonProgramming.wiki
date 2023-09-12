It is possible to extrapolate some data from the df:

    df.groupby('colname')['other or same column'].method()
    df.groupby(['colname1', 'colname2'])['other or same column'].method()

Methods: 
    
    mean() 
    count() size()     #counts number of occurrences without NaN or with NaN
    agg()     # allows to use users functions

