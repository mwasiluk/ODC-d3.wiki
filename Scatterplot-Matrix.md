#Demo
[Online demo](https://mwasiluk.github.io/ODC-d3/scatterplot-matrix)

# Sample usage

Scatterplot matrix is created using an **ODCD3.ScatterPlotMatrix** function:
```javascript

var placeholderSelector = "#scatterplot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    size: 200,
    guides: true,
    ...
};

var plot = new ODCD3.ScatterPlotMatrix(placeholderSelector, data, config);  

```

#Configuration

The ODCD3.ScatterPlotMatrix function takes 3 parameters:

1. selector for plot placeholder element - d3.select compatible (string or node) 
2. data to plot (array of arrays or objects)
3. optional config object

Configuration object properties:

* **size** - scatter plot cell size (default: 200)
* **padding** - scatter plot cell padding (default: 20)
* **width** - svg width (default: computed using cell size and margins)
* **brush** - enable brushing, boolean (default: true)
* **guides** - show axis guides, boolean (default: true)
* **showTooltip** - show tooltip on dot hover, boolean (default: true)
* **ticks** - ticks number, (default: computed using cell size)
* **showLegend** - show legend, boolean (default: true)
* **legend** - legend configuration object:
  * **width** - number, default: 80
  * **margin** - number, default: 10
  * **shapeWidth** - number, default: 20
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
* **groups** - groups configuration object:
  * **key** - object property name or array index with grouping variable
  * **includeInPlot** - include group as variable in plot, boolean (default: false)
* **dot** - point dot configuration object:
  * **radius** - number, default: 2
  * **color** - css color string or function returning color's value for color scale
  * **d3ColorCategory** - d3 color scale name, default: category10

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
