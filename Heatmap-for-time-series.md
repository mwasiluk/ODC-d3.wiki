#Demo
[Online demo](https://mwasiluk.github.io/ODC-d3/heatmap-timeseries)

# Sample usage

Heatmap is created using an **ODCD3.HeatmapTimeSeries** function:
```javascript

var placeholderSelector = "#plot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    ...
};

var plot = new ODCD3.HeatmapTimeSeries(placeholderSelector, data, config);  

```

#Configuration

The **ODCD3.HeatmapTimeSeries** function extends [[ODCD3.Heatmap|Heatmap]] and  takes 3 parameters:

1. selector for plot placeholder element - d3.select compatible (string or node) 
2. data to plot (array of arrays / objects)
3. optional config object

TODO