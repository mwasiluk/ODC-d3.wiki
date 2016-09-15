#Demo
[Online demo](https://mwasiluk.github.io/ODC-d3/box-plot)

# Sample usage

Box Plot is created using an **ODCD3.BoxPlot** function:
```javascript

var placeholderSelector = "#plot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    ...
};

var plot = new ODCD3.BoxPlot(placeholderSelector, data, config);  

```

#Configuration

The **ODCD3.BoxPlot** function takes 3 parameters:

1. selector for plot placeholder element - d3.select compatible (string or node) 
2. data to plot (array of numbers; array of arrays / objects)
3. optional config object

TODO