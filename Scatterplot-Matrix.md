# Sample usage

Scatterplot matrix is created using an D3ScatterPlotMatrix function:
```javascript

var placeholderSelector = "#scatterplot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    size: 200,
    guides: true,
    ...
};

var plot = new D3ScatterPlotMatrix(placeholderSelector, data, config);  

```

#Configuration

The D3ScatterPlotMatrix function takes 3 parameters:

1. selector for plot placeholder element - d3.select compatible (string or node) 
2. data to plot (array of arrays or objects)
3. optional config object

Configuration object properties:

* size - scatter plot cell size (default: 200)
* padding - scatter plot cell padding (default: 20)
* width - svg width (default: computed using cell size and margins)
* brush - enable brushing, boolean (default: true)
* guides - show axis guides, boolean (default: true)
* tooltip - show tooltip on dot hover, boolean (default: true)
* ticks - ticks number, (default: computed using cell size)
* margin - object containing plot margins:
  * left - default: 30 
  * right - default: 30 
  * top - default: 30 
  * bottom - default: 30 


# Data format