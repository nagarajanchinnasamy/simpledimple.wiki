This is the fundamental object in simpledimple.  This wraps the entire functionality of dimple.js library and offers hooks to plug in extensions.

<a name="section-constructor"></a> 
### Constructor ###

<a name="constructor"></a>**simpledimple.chart(svg, chartConfig, data)** - Initialise the chart with svg where the chart needs to be rendered, configuration of the chart to be rendered and the data on which the chart will be baed.

- *svg (Required)*: The [svg](/mbostock/d3/wiki/SVG) in which to render.  The object passed will be assigned to the [svg property](#svg) and used to render the chart.

- *[chartConfig (Required)](/nagarajanchinnasamy/simpledimple/wiki/)*: The (typically but not necessarily externalized) configuration that details the properties of the chart to be rendered. See *[ChartConfig Properties](/nagarajanchinnasamy/simpledimple/wiki/)*.   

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


<a name="section-chartconfigproperties"></a> 
### Chart Configuration Properties ###

- [bounds](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#setBounds)
  - [x](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#setBounds)
  - [y](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#setBounds)
  - [width](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#setBounds)
  - [height](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#setBounds)
- [axes](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#axes)
  - [position](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#position)
  - [categoryFields](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#categoryFields)
  - [measure](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#measure)
  - [timeField](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#timeField)
  - [inputFormat](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#addTimeAxis)
  - [outputFormat](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#addTimeAxis)
  - [floatingBarWidth](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#floatingBarWidth)
  - [hidden](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#hidden)
  - [showPercent](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#showPercent)
  - [colors](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#colors)
  - [overrideMin](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#overrideMin)
  - [overrideMax](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#overrideMax)
  - [showGridlines](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#showGridlines)
  - [dateParseFormat](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#dateParseFormat)
  - [tickFormat](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#tickFormat)
  - [timePeriod](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#timePeriod)
  - [timeInterval](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#timeInterval)
  - [useLog](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#useLog)
  - [logBase](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#logBase)
  - [title](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#title)
  - [clamp](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#clamp)
  - [ticks](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#ticks)
  - [fontSize](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#fontSize)
  - [fontFamily](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#fontFamily)
  - [autoRotateLabel]()
  - [groupOrderRules](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#addGroupOrderRule)
    - [ordering](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#addGroupOrderRule)
    - [desc](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#addGroupOrderRule)
  - [orderRules](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#addOrderRule)
    - [ordering](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#addOrderRule)
    - [desc](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.axis#addOrderRule) 
- [legends](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#legends)
  - [series](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.legend#series)
  - [x](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.legend#x)
  - [y](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.legend#y)
  - [width](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.legend#width)
  - [height](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.legend#height)
  - [horizontalAlign](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.legend#horizontalAlign)
  - [fontSize](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.legend#fontSize)
  - [fontFamily](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.legend#fontFamily)
- [series](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#series)
  - [categoryFields](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#categoryFields)
  - [plot](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#plotFunction)
  - [axes](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#addSeries)
  - [x](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#x)
  - [y](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#y)
  - [z](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#z)
  - [c](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#c)
  - [p](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#p)
  - [aggregate](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#aggregate)
  - [stacked](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#stacked)
  - [barGap](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#barGap)
  - [clusterBarGap](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#clusterBarGap)
  - [lineWeight](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#lineWeight)
  - [lineMarkers](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#lineMarkers)
  - [afterDraw](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#afterDraw)
  - [interpolation](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#interpolation)
  - [tooltipFontSize](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#tooltipFontSize)
  - [tooltipFontFamily](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#tooltipFontFamily)
  - [radius](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#radius)
  - [innerRadius](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#innerRadius)
  - [outerRadius](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#outerRadius)
  - [orderRules](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#addOrderRule)
    - [ordering](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#addOrderRule)
    - [desc](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#addOrderRule)
  - [eventHandlers](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#addEventHandler)
    - [event](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#addEventHandler)
    - [handler](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.series#addEventHandler)
- [storyboard](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.chart#series)
  - [categoryFields](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.storyboard#categoryFields)
  - [autoplay](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.storyboard#autoplay)
  - [frameDuration](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.storyboard#frameDuration)
  - [onTick](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.storyboard#onTick)
  - [storyLabel](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.storyboard#storyLabel)
  - [orderRules](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.storyboard#addOrderRule)
    - [ordering](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.storyboard#addOrderRule)
    - [desc](https://github.com/PMSI-AlignAlytics/dimple/wiki/dimple.storyboard#addOrderRule)



