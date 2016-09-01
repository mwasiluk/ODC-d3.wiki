#Demo
[Online demo](https://mwasiluk.github.io/ODC-d3/histogram)

# Sample usage

Histogram is created using an **ODCD3.Histogram** function:
```javascript

var placeholderSelector = "#plot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    ...
};

var plot = new ODCD3.Histogram(placeholderSelector, data, config);  

```

#Configuration

The **ODCD3.Histogram** function takes 3 parameters:

1. selector for plot placeholder element - d3.select compatible (string or node) 
2. data to plot (array of numbers; array of arrays / objects)
3. optional config object

TODO