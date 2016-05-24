
### Flag and data calculation for 5 minute aggregated data

The datapoint will be calculated as the average of the available data points for the whole period.

Only if 75% of all data points in the period the data point will be flagged with a "K"(valid).

If there are not enough valid data points, the algorithm checks the flags of the 10 second data for the whole period and finds out which flag is the majority. The calculated data point will be flagged according to the majority.