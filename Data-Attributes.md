Many charts have special attributes you can add into your data to affect the chart, this page documents those items. 

# Custom Symbols
Symbol types to use are: https://github.com/mbostock/d3/wiki/SVG-Shapes#symbol_type, you can also add others via `nv.utils.symbolMap`, and the map is accessed by `nv.utils.symbol()`. You can see a working example of the custom symbols in the scatterChart: [code here](https://github.com/novus/nvd3/blob/master/examples/scatterChart.html#L72-L90)
Mock Example: 
```
[{
  key: 'Key',
  values: [
    { x: [x], y: [value] },
    { x: [x], y: [value] }
  ]
}]
# With Custom Symbols
[{
  key: 'Random Name',
  values: [
    { x: [x], y: [value], shape: 'cross' },
    { x: [x], y: [value], shape: 'cross' }
  ]
}]
```

# Disable tooltip for specific series in a line chart

By setting the ```disableTooltip``` option to ```true``` on the series object passed to nvd3, you can now disable tooltips for a specific series in LineChart and LineWithFocus chart.

```
//Old data object example
{
    key: "series1",
    values: []
}

//New data object example
{
    key: "series1",
    values: [],
    disableTooltip: true
}
```