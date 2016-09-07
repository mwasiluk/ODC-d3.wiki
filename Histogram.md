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

Configuration object properties:

* **width** - svg width (default: computed to fill parent container)
* **height** - svg height (default: computed to fill parent container)
* **showTooltip** - show tooltip on dot hover, boolean (default: true)
* **margin** - object containing plot margins:
  * **left** - default: 50 
  * **right** - default: 30 
  * **top** - default: 30 
  * **bottom** - default: 50 
* **color** - css color string or function returning color's value for color scale
* **d3ColorCategory** - d3 color scale name, default: category10
* **x** - X axis configuration object:
  * **label** - axis label, default: ''
  * **key** - object property name or array index with X axis value, default: 0
  * **value** - X value accessor function, may be used to override default accessor:
```javascript
      function (d, key) {
         Utils.isNumber(d) ? d : d[key]
      }
```
* **y** - Y axis configuration object:
  * **label** - axis label, default: ''
* **groups** - groups configuration object:
  * **key** - object property name or array index with grouping variable, default: 1
  * **value** - grouping value accessor, may be used to override default accessor
* **showLegend** - show legend, boolean (default: true)
* **legend** - legend configuration object:
  * **width** - number, default: 80
  * **margin** - number, default: 10
  * **shapeWidth** - number, default: 20
* **transition** - use transition, boolean (default: true)