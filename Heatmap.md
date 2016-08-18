#Demo
[Online demo](https://mwasiluk.github.io/ODC-d3/heatmap)

# Sample usage

Heatmap is created using an **ODCD3.Heatmap** function:
```javascript

var placeholderSelector = "#plot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    ...
};

var plot = new ODCD3.CorrelationMatrix(placeholderSelector, data, config);  

```

#Configuration

The ODCD3.Heatmap function takes 3 parameters:

1. selector for plot placeholder element - d3.select compatible (string or node) 
2. data to plot (array of arrays / objects)
3. optional config object

Configuration object properties:
* **width** - svg width (default: computed using cell size and margins)
* **showTooltip** - show tooltip on dot hover, boolean (default: true)
* **showLegend** - show legend, boolean (default: true)
* **highlightLabels** - highlight labels on cell hover, boolean (default: true)
* **margin** - object containing plot margins:
  * **left** - default: 60
  * **right** - default: 50
  * **top** - default: 30 
  * **bottom** - default: 80
* **cell** - object containing plot cell configuration:
  * **width** - cell width, default: undefined (cell width is computed),
  * **height** - cell height, default: undefined (cell height is computed),
  * **sizeMin** - min computed cell size (width and height), default: 15,
  * **sizeMax** - max computed cell size (width and height), default: 250,
  * **padding** - padding between cells, default: 0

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
