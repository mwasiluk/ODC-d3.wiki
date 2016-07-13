#Demo
[Online demo](https://mwasiluk.github.io/ODC-d3/correlation-matrix)

# Sample usage

Correlation matrix is created using an **ODCD3.CorrelationMatrix** function:
```javascript

var placeholderSelector = "#plot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    cell:{
        shape: 'ellipse'
    }
    ...
};

var plot = new ODCD3.CorrelationMatrix(placeholderSelector, data, config);  

```

#Configuration

The ODCD3.CorrelationMatrix function takes 3 parameters:

1. selector for plot placeholder element - d3.select compatible (string or node) 
2. data to plot (array of arrays or objects)
3. optional config object

Configuration object properties:
* **width** - svg width (default: computed using cell size and margins)
* **tooltip** - show tooltip on dot hover, boolean (default: true)
* **margin** - object containing plot margins:
  * **left** - default: 30 
  * **right** - default: 30 
  * **top** - default: 30 
  * **bottom** - default: 30 
* **variables** - plot variables configuration object:
  * **labels** - array of variable labels (for the diagonal of the plot)
  * **keys** - optional array of variable keys in datum (object properties / array indices), used for selecting plot variables
  * **value** - variable value accessor function, may be used to override default accessor:
```javascript
      function (datum, variableKey) {
         return datum[variableKey];
      }
```
* **cell** - object containing plot cell configuration:
  * **shape** - shape, available values: rect, circle, ellipse
  * **size** - cell size

# Data format
Array of arrays or objects, e.g.:
```javascript
var data = [
    [1, 2, 1],
    [2, 3, 2],
    [3, 4, 1]
];
```
or
```javascript
var data = [
    {a: 1, b: 2, c: 1},
    {a: 2, b: 3, c: 2},
    {a: 3, b: 4, c: 1},
];
```
