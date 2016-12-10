This is the fundamental object in simpledimple.  This wraps the entire functionality of dimple.js library and offers hooks to plug in extensions.

#####[Constructor](#section-constructor)#####

- [simpledimple.chart(svg, chartConfig, data)](#constructor)

#####[Chart Configuration Properties](#section-chartconfigproperties)#####

- [bounds](#axes)
  - [x](#x)
  - [y](#y)
  - [width](#width)
  - [height](#height)

<a name="section-constructor"></a> 
### Constructor ###

<a name="constructor"></a>**simpledimple.chart(svg, chartConfig, data)** [ [code]](/PMSI-AlignAlytics/dimple/blob/master/src/objects/chart/begin.js) - Initialise the chart with svg where the chart needs to be rendered, configuration of the chart to be rendered and the data on which the chart will be baed.

- *svg (Required)*: The [svg](/mbostock/d3/wiki/SVG) in which to render.  The object passed will be assigned to the [svg property](#svg) and used to render the chart.

- *chartConfig (Required)*: The (typically but not necessarily externalized) configuration that details the properties of the chart to be rendered.  

- *data (Required)*: The data on which this chart will be based.  The object passed will be assigned to the [data property](#data). This must be a flat JSON table in which the rows are consistent and each field is a simple type.  It does not currently support nested objects.  The best way to get data in this format is using the [d3 data request methods](/d3/d3-3.x-api-reference/blob/master/Requests.md).  

Example:

    // Get data from an external location
    d3.json("MyAwesomeDataSource.json", function (data) {
        // Get the chart configuration from external location
        d3.json("chartconfig/advanced_animated_multiple_pie_bubbles.json", function(chartConfig) {
            // Add an svg object to the element that is to contain the chart
            var svg = dimple.newSvg("#chartContainer", 590, 400);
            // Create a new chart object based on this svg, chart configuration and  data
            var myChart = new simpledimple.chart(svg, chartConfig, data);
            myChart.draw();
        });
    });
