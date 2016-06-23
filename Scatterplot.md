# Sample usage

Scatterplot is created with a **D3ScatterPlot** function:
```javascript

var placeholderSelector = "#scatterplot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    ...
};

var plot = new D3ScatterPlot(placeholderSelector, data, config);  

```

#Configuration

The **D3ScatterPlot** function takes 3 parameters:

1. selector for plot placeholder element - d3.select compatible (string or node) 
2. data to plot
3. optional config object