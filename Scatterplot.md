#Demo
[Online demo](https://mwasiluk.github.io/ODC-d3/scatterplot)

# Sample usage

Scatterplot is created with an **ODCD3.ScatterPlot** function:
```javascript

var placeholderSelector = "#scatterplot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    ...
};

var plot = new ODCD3.ScatterPlot(placeholderSelector, data, config);  

```

#Configuration

The **ODCD3.ScatterPlot** function takes 3 parameters:

1. selector for plot placeholder element - d3.select compatible (string or node) 
2. data to plot
3. optional config object

Configuration object properties:

* **width** - svg width (default: computed to fill parent container)
* **height** - svh height (default: computed to fill parent container)
* **guides** - show axis guides, boolean (default: false)
* **tooltip** - show tooltip on dot hover, boolean (default: true)
* **margin** - object containing plot margins:
  * **left** - default: 50 
  * **right** - default: 30 
  * **top** - default: 30 
  * **bottom** - default: 30 
* **dot** - point dot configuration object:
  * **radius** - number, default: 2
  * **color** - css color string or function returning color's value for color scale
  * **d3ColorCategory** - d3 color scale name, default: category10
* **showLegend** - show legend, boolean (default: true)
* **legend** - legend configuration object:
  * **width** - number, default: 80
  * **margin** - number, default: 10
  * **shapeWidth** - number, default: 20
* **x** - X axis configuration object:
  * **label** - axis label, default: 'X'
  * **scale** - axis scale, default: 'linear'
  * **value** - X value accessor function, may be used to override default accessor:
```javascript
      function (datum) {
         return datum[0];
      }
```
* **y** - Y axis configuration object:
  * **label** - axis label, default: 'Y'
  * **scale** - axis scale, default: 'linear'
  * **value** - Y value accessor function, may be used to override default accessor:
```javascript
      function (datum) {
         return datum[1];
      }
```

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