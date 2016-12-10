
#####[Constructor](#section-constructor)#####

- [simpledimple.chart(svg, chartConfig, data)](#constructor)


<a name="section-constructor"></a> 
### Constructor ###

<a name="constructor"></a>**dimple.chart(svg, data)** [ [code]](/PMSI-AlignAlytics/dimple/blob/master/src/objects/chart/begin.js) - Initialise the chart with some data and an svg in which to render.

- *svg (Required)*: The [svg](/mbostock/d3/wiki/SVG) in which to render.  The object passed will be assigned to the [svg property](#svg) and used to render the chart.  The bounds of the chart will also be initialised to fit inside this svg at the point at which the constructor is called.  Bounds can be overridden manually via the individual [x](#x), [y](#y), [width](#width) and [height](#height) properties, the [setBounds](#setBounds) method or the [setMargins](#setMargins) methods.

- *data (Required)*: The data on which this chart will be based.  The object passed will be assigned to the [data property](#data). This must be a flat JSON table in which the rows are consistent and each field is a simple type.  It does not currently support nested objects.  The best way to get data in this format is using the [d3 data request methods](/mbostock/d3/wiki/Requests#convenience-methods).  

Example:

    // Get data from an external location and generate the chart when it returns
    d3.json("MyAwesomeDataSource.json", function (data) {
    	// Add an svg object to the body element
    	var svg = dimple.newSvg("body", 1200, 800);
    	// Create a new chart object based on this data and svg
    	var myChart = new dimple.chart(svg, data);
    	...
    });
