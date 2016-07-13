#Demo
[Online demo](https://mwasiluk.github.io/ODC-d3/regression)

# Sample usage

Scatterplot with **regression lines** and confidence intervals is created with an **ODCD3.Regression** function:
```javascript

var placeholderSelector = "#plot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    ...
};

var plot = new ODCD3.Regression(placeholderSelector, data, config);  

```

