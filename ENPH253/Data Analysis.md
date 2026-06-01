
## Error kinds
### [[RMS (Root mean square)]]
Square all the data, adding them, then rooting the sum
This will amplify the effect of high error datapoints in the sample

### [[MAE (Mean absolute Error)]]
Just averaging the error
Less sensitive to spikes (as they are not enlarged like RMS)

### Max Error
Worst per sample

### Percentile (p50,p90,p99)
Kinda describes one distribution shape without assuming anything. 
p50 = median
p99 = 99% under, 1 % higher