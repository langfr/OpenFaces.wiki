<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#Chart2.x-Overview">Overview</a></li>
        <li><a href="#Chart2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#Chart2.x-QuickStart">Quick Start</a></li>
        <ul>
            <li><a href="#Chart2.x-Step1">Step 1</a></li>
            <li><a href="#Chart2.x-Step2">Step 2</a></li>
        </ul>
        <li><a href="#Chart2.x-CreatingaChart">Creating a Chart</a></li>
        <ul>
            <li><a href="#Chart2.x-SpecifyingaDataModel">Specifying a Data Model</a></li>
            <li><a href="#Chart2.x-SpecifyingTimeSeriesGranularity">Specifying Time Series Granularity</a></li>
            <li><a href="#Chart2.x-SpecifyingChartTypes">Specifying Chart Types</a></li>
            <li><a href="#Chart2.x-RequestScopeVariables">Request-Scope Variables</a></li>
        </ul>
        <li><a href="#Chart2.x-CustomizingChartElements">Customizing Chart Elements</a></li>
        <ul>
            <li><a href="#Chart2.x-3DModeSupport">3D Mode Support</a></li>
            <li><a href="#Chart2.x-ChartBackgroundandTitleBackground">Chart Background and Title Background</a></li>
            <li><a href="#Chart2.x-ChartAreas">Chart Areas</a></li>
            <li><a href="#Chart2.x-ChartAxes">Chart Axes</a></li>
            <li><a href="#Chart2.x-PieSlices">Pie Slices</a></li>
            <li><a href="#Chart2.x-CustomizingBarChartAppearance">Customizing Bar Chart Appearance</a></li>
            <li><a href="#Chart2.x-Lines">Lines</a></li>
            <li><a href="#Chart2.x-ShapesFillandOutlineCustomization">Shapes Fill and Outline Customization</a></li>
            <li><a href="#Chart2.x-LineAreaFill">Line Area Fill</a></li>
            <li><a href="#Chart2.x-Gridlines">Gridlines</a></li>
            <li><a href="#Chart2.x-BarOutlineCustomization">Bar Outline Customization</a></li>
            <li><a href="#Chart2.x-Shadowcustomization">Shadow customization</a></li>
            <li><a href="#Chart2.x-DataSeries">Data Series</a></li>
            <li><a href="#Chart2.x-Labels">Labels</a></li>
            <li><a href="#Chart2.x-Markerssupport">Markers support</a></li>
            <li><a href="#Chart2.x-Legend">Legend</a></li>
            <li><a href="#Chart2.x-ChartTitle">Chart Title</a></li>
            <li><a href="#Chart2.x-ChartToolTips">Chart ToolTips</a></li>
            <li><a href="#Chart2.x-SpecifyingTransparency">Specifying Transparency</a></li>
        </ul>
        <li><a href="#Chart2.x-DisplayingaMessageforEmptyData">Displaying a Message for Empty Data</a></li>
        <li><a href="#Chart2.x-BuiltInContextMenuSupport">Built In Context Menu Support</a></li>
        <li><a href="#Chart2.x-CustomItemPopups">Custom Item Popups</a></li>
        <li><a href="#Chart2.x-InteractiveSelectionSupport">Interactive Selection Support</a></li>
        <li><a href="#Chart2.x-ClientsideEvents">Client-side Events</a></li>
        <li><a href="#Chart2.x-KnownIssues">Known Issues</a></li>
    </ul>
</div>
<p>TOCEND</p>

<h4><a name="Chart2.x-Overview"></a>Overview</h4>

<p>The <b><cite>Chart</cite></b> component is used to present data in a graphical form enabling the user to
                see trends, make comparisons, or view percentage of the whole. The component represents the entire chart
                area, including the chart graph and all pertinent elements (title, legend, background). The <b><cite>Chart</cite></b>
                component is based on the JFreeChart engine and exposes a friendly API with JSF-specific features and
                enhancements.</p>
<p><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/Chart%202.x/chart.gif"
                    style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/chart/" class="external-link" rel="nofollow">Online Demo</a></p>

<h4><a name="Chart2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#Chart2.x-SpecifyingChartTypes">Support for various chart types (pie, line, bar charts)</a></li>
    <li><a href="#Chart2.x-ClientsideEvents">Standard client-side events for chart elements</a></li>
    <li><a href="#Chart2.x-SpecifyingaDataModel">Easy-to-configure data model</a></li>
    <li><a href="#Chart2.x-3DModeSupport">3D mode support</a></li>
    <li><a href="#Chart2.x-BuiltInContextMenuSupport">Printing and saving chart image</a></li>
    <li><a href="#Chart2.x-CustomItemPopups">Custom item popups</a></li>
    <li><a href="#Chart2.x-InteractiveSelectionSupport">Interactive selection support</a></li>
    <li><a href="#Chart2.x-ChartAreas">CSS-like style definition for chart elements</a></li>
</ul>


<h4><a name="Chart2.x-QuickStart"></a>Quick Start</h4>

<p>There is support for the three chart types in OpenFaces library: pie, bar, and line charts. Let's start creating a
    pie chart using a simple example. Then, we will improve it step-by-step.</p>

<h5><a name="Chart2.x-Step1"></a>Step 1</h5>

<p>Add the <u>&lt;o:chart&gt;</u> tag to where you want to place the chart on the JSP page. To specify the chart type,
    use the <b>view</b> attribute. In this example the <i>"pie"</i> value for the <b>view</b> attribute is used. This
    example also works if specify the <i>"line"</i> or <i>"bar"</i> value (for more details please see the section <a
            href="#Chart2.x-SpecifyingChartTypes">Specifying Chart Types</a>).</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span> view=<span
        class="code-quote">"pie"</span>
         titleText=<span class="code-quote">"Largest Cities of the European Union by Population"</span> /&gt;
</pre>
    </div>
</div>
<p>In the backing bean, specify the method that will provide data for the chart. The data for the chart is provided in
    the backing bean as shown in the example below:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> ChartModel getPopulation() {

    Map data = <span class="code-keyword">new</span> HashMap();
    data.put(<span class="code-quote">"London, United Kingdom"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(7615000));
    data.put(<span class="code-quote">"Berlin, Germany"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(3396990));
    data.put(<span class="code-quote">"Madrid, Spain"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(3155359));
    data.put(<span class="code-quote">"Rome, Italy"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(2542003));
    data.put(<span class="code-quote">"Paris, France"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(2142800));

    PlainSeries series = <span class="code-keyword">new</span> PlainSeries();
    series.setData(data);
    series.setKey(<span class="code-quote">"Largest cities of the European Union"</span>);

    PlainModel model = <span class="code-keyword">new</span> PlainModel();
    model.addSeries(series);
    <span class="code-keyword">return</span> model;
  }
</pre>
    </div>
</div>
<p>As a result, you will see the following pie chart on your page:<br>
    <span class="image-wrap" style=""><img
            src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/Chart%202.x/simple-pie-chart-default.png"
            style="border: 0px solid black"></span><br>
    In this example, the background color, font and color of labels will be rendered based on the default values
    provided by the <b><cite>Chart</cite></b> component.</p>

<h5><a name="Chart2.x-Step2"></a>Step 2</h5>

<p>An alternative way to specify the same chart is by using the <u>&lt;o:pieChartView&gt;</u> tag instead of the
    <b>view</b> attribute of the <u>&lt;o:chart&gt;</u> tag. It gives you the ability to customize the chart type in
    many ways. For example, you can hide percentage labels or apply specific style attributes to the plot area. For more
    information about the chart areas and their styling, see the section <a href="#Chart2.x-CustomizingChartElements">Customizing
        Chart Elements</a>.</p>

<p>Now let's change the way the chart type is declared. Instead of the <b>view</b> attribute, we will use a specific <u>
    &lt;o:pieChartView&gt;</u> tag. Unless we provide any additional information, the output will be the same as in the
    previous example. However, in this case, you will be given more options to change the chart display.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>
         titleText=<span class="code-quote">"#{PopulationBean.title}"</span>&gt;
  &lt;o:pieChartView /&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>
<p>If necessary, you can turn off the visibility of slice labels and display this information as a tooltip for each
    slice.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>
         titleText=<span class="code-quote">"#{PopulationBean.title}"</span>&gt;
  &lt;o:pieChartView labelsVisible=<span class="code-quote">"<span class="code-keyword">false</span>"</span>
              tooltip=<span class="code-quote">"#{sector.key} - #{sector.value}"</span> /&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>
<p>The <b><cite>sector</cite></b> variable is a request-scope variable which is provided by the engine and accesses each
    pie slice one after another when it is requested. This means that for different pie slices, the tooltip value will
    be calculated separately. In our example, the following tooltip values will be shown:<br>
    1) London, United Kingdom - 7615000<br>
    2) Berlin, Germany" - 3396990<br>
    3) Madrid, Spain - 3155359<br>
    4) Rome, Italy - 2542003<br>
    5) Paris, France - 2142800</p>

<p>If you want to specify a different function for calculating tooltip values, you can use the standard JSF expression
    language or a method specified in the backing bean. For example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> <span class="code-object">String</span> getTooltip(){
    PieSectorInfo sector = Faces.<span class="code-keyword">var</span>(<span class="code-quote">"sector"</span>, PieSectorInfo.class);
    DecimalFormat format = <span class="code-keyword">new</span> DecimalFormat(<span class="code-quote">"#,###"</span>);
    <span class="code-keyword">return</span> (<span class="code-object">String</span>)sector.getKey() + <span
            class="code-quote">" - "</span> + format.format(sector.getValue());
}
</pre>
    </div>
</div>
<p>In this case, the tooltip values will be shown in the following formatted way:<br>
    1) London, United Kingdom - 7,615,000<br>
    2) Berlin, Germany - 3,396,990<br>
    3) Madrid, Spain - 3,155,359<br>
    4) Rome, Italy - 2,542,003<br>
    5) Paris, France - 2,142,800</p>

<p>To know whether an attribute is calculated dynamically, like a tooltip, or its value is the same for all pie slices
    (i.e. <b><cite>labelsVisible</cite></b> is a common attribute for all the slices), see the section <a
            href="#Chart2.x-PieSlices">Pie Slices</a>.</p>

<h4><a name="Chart2.x-CreatingaChart"></a>Creating a Chart</h4>

<p>To add the <b><cite>Chart</cite></b> component to a page, use the <u>&lt;o:chart&gt;</u> tag. There are two basic
    things that essentially affect the final chart visualization: a data model and a chart type. The data model is a
    dataset that is used for processing and displaying in the chart (see the section below). The
    <b><cite>Chart</cite></b> component provides three chart types for plotting data: pie, bar, line (see the section <a
            href="#Chart2.x-SpecifyingChartTypes">Specifying Chart Types</a>).</p>

<h5><a name="Chart2.x-SpecifyingaDataModel"></a>Specifying a Data Model</h5>

<p>To specify a data model for a chart, use the <b>model</b> attribute of the <u>&lt;o:chart&gt;</u> tag. This attribute
    should be specified as a value-binding expression that references a
    <tt>org.openfaces.component.chart.ChartModel</tt> instance.</p>

<p>The data model represents a set of the <tt>org.openfaces.component.chart.Series</tt> instances and their series IDs.
    The series ID is used as the description of a single data series and also serves to sort series in the order they
    will be displayed in the legend. By default, they are shown as a legend in a chart. Each series represents a set of
    <tt>org.openfaces.component.chart.Tuple</tt> instances that is sorted by the key (a key is plotted in the key axis).
    Every tuple is a pair of key and value.</p>

<h5><a name="Chart2.x-SpecifyingTimeSeriesGranularity"></a>Specifying Time Series Granularity</h5>

<p>If you are specifying a model with time series, i.e. series whose tuples have keys of type <tt>java.util.Date</tt> or
    <tt>java.util.Calendar</tt>, the default granularity is set to days. This means that chart axis will display days
    and it won't be possible to specify two points for the same day (albeit with a different time). If you'd like to
    specify time series with a different granularity, for example if you'd like to specify data points for minutes,
    hours, or years instead of days, you can specify the <b>timePeriodPrecision</b> attribute of <u>&lt;o:chart&gt;</u>
    tag. The default value is <i>"day"</i>, but you can specify one of the following values:<br>
    <i>"millisecond"</i>, <i>"fixedMillisecond"</i>, <i>"second"</i>, <i>"minute"</i>, <i>"hour"</i>, <i>"day"</i>, <i>"week"</i>,
    <i>"month"</i>, <i>"quarter"</i>, <i>"year"</i>.</p>

<h5><a name="Chart2.x-SpecifyingChartTypes"></a>Specifying Chart Types</h5>

<p>There are three chart types supported by the <b><cite>Chart</cite></b> component: pie, bar, and line charts. The
    easiest way to specify a chart type is through the <b>view</b> attribute of <u>&lt;o:chart&gt;</u> tag. In this
    case, the default properties that are available for a specific chart type will be used for rendering this chart, and
    you will not be able to customize it. The <b>view</b> attribute can take values of <i>"pie"</i>, <i>"line"</i>, <i>"bar"</i>
    for a corresponding chart type.</p>

<p>If you want to have more fine-grained control over chart customization, use specific chart type tags: <u>&lt;o:pieChartView&gt;</u>,
    <u>&lt;o:lineChartView&gt;</u>, <u>&lt;o:barChartView&gt;</u>. There is no difference in specifying a model for each
    chart type. Note, however, that you can use a pie chart for only one data series.</p>

<p>No matter whether you use the <b>view</b> attribute or specific chart type tags, the data will be treated in the same
    way.</p>

<p>Line and bar charts can be vertically or horizontally oriented. To specify the orientation, set the
    <b>orientation</b> attribute to <i>"vertical"</i> (default) or <i>"horizontal".</i></p>

<p>The following example demonstrates the one of the ways to specify a chart type:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span> view=<span
        class="code-quote">"pie"</span>/&gt;
</pre>
    </div>
</div>
<p>The data for the chart is provided in the backing bean as shown in the example below:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> ChartModel getPopulation() {

    Map data = <span class="code-keyword">new</span> HashMap();
    data.put(<span class="code-quote">"London, United Kingdom"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(7615000));
    data.put(<span class="code-quote">"Berlin, Germany"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(3396990));
    data.put(<span class="code-quote">"Madrid, Spain"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(3155359));
    data.put(<span class="code-quote">"Rome, Italy"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(2542003));
    data.put(<span class="code-quote">"Paris, France"</span>, <span class="code-keyword">new</span> <span
            class="code-object">Integer</span>(2142800));

    PlainSeries series = <span class="code-keyword">new</span> PlainSeries();
    series.setData(data);
    series.setKey(<span class="code-quote">"Largest cities of the European Union"</span>);

    PlainModel model = <span class="code-keyword">new</span> PlainModel();
    model.addSeries(series);
    <span class="code-keyword">return</span> model;
  }
</pre>
    </div>
</div>

<h5><a name="Chart2.x-RequestScopeVariables"></a>Request-Scope Variables</h5>

<p>When customizing the <b><cite>Chart</cite></b> component, you can use request-scope variables that reference a
    particular slice or data point. There are two such variables:</p>
<ul>
    <li><tt>point</tt> - References a data point of a line or bar chart. This variable has the <tt>org.openfaces.component.chart.view.GridPointInfo</tt>
        type.
    </li>
    <li><tt>sector</tt> - References a slice of a pie chart. This variable has the <tt>org.openfaces.component.chart.view.PieSectorInfo</tt>
        type.
    </li>
</ul>


<p>The <tt>point</tt> variable has the following properties:</p>
<ul>
    <li><tt>series</tt> - The data series the data point belongs to.</li>
    <li><tt>key</tt> - The key of the data point.</li>
    <li><tt>value</tt> - The value of the data point.</li>
</ul>


<p>The <tt>sector</tt> variable has the following properties:</p>
<ul>
    <li><tt>series</tt> - The data series the slice belongs to.</li>
    <li><tt>key</tt> - The key of the slice.</li>
    <li><tt>value</tt> - The value of the slice.</li>
    <li><tt>proportionalValue</tt> - The percentage of the slice's value relative to the entire data series' value.</li>
    <li><tt>seriesTotal</tt> - The total value of the entire data series.</li>
    <li><tt>index</tt> - The number of the slice in the data series.</li>
</ul>


<p>Moreover, the <tt>sector.series</tt> and <tt>point.series</tt> objects have the following properties:</p>
<ul>
    <li><tt>key</tt> - the description of the series.</li>
</ul>


<h4><a name="Chart2.x-CustomizingChartElements"></a>Customizing Chart Elements</h4>

<p>The major output of the <b><cite>Chart</cite></b> component is a graph which is rendered on the server side and then
    is embedded in the page within a standard HTML <u>&lt;img&gt;</u> tag. The graph represents an entire chart area
    which includes the following:</p>
<ul>
    <li>Plot area (for the line and bar charts only)</li>
    <li>Slices and data point label areas (for a pie chart only)</li>
    <li>Chart legend area</li>
    <li>Chart title area</li>
</ul>


<p>The plot area is an area bound by the chart axes with all data series. A pie chart doesn't have axes.</p>

<h5><a name="Chart2.x-3DModeSupport"></a>3D Mode Support</h5>

<p>3D mode in charts can be enabled or disabled using the <b>enable3D</b> attribute of a corresponding chart view tag.
    This attribute can be specified as a boolean literal, or a value binding expression that points to a property of
    type boolean.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>&gt;
    &lt;o:barChartView enable3D=<span class="code-quote">"<span class="code-keyword">true</span>"</span>/&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<p>In bar charts and line charts, it is also possible to customize the color of left and bottom "walls" that are
    displayed in 3D mode for these charts. It can be done using the <b>wallColor</b> attribute of <u>&lt;o:barChartView&gt;</u>
    and <u>&lt;o:lineChartView&gt;</u> tags. The <b>wallColor</b> attribute can be specified as a literal color value
    such as "red", "green", or "#8040ff", or as a value binding expression that points to a property of type <tt>java.awt.Color</tt>.
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>&gt;
    &lt;o:lineChartView enable3D=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> wallColor=<span class="code-quote">"dimgray"</span>/&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<h5><a name="Chart2.x-ChartBackgroundandTitleBackground"></a>Chart Background and Title Background</h5>

<p>It is possible to customize the backgrounds of the chart itself and its title. This can be done using the <b>backgroundPaint</b>
    and <b>titlePaint</b> attributes of chart view tags. Both of these attributes can be specified as a literal color
    value such as "red", "green", or "#8040ff", or as a value binding expression that points to a property of type <tt>java.awt.Paint</tt>.
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>&gt;
      &lt;o:chartTitle text=<span class="code-quote">"Chart Title"</span> style=<span class="code-quote">"font-size: 14px; color: black;"</span>/&gt;
      &lt;o:barChartView backgroundPaint=<span class="code-quote">"#{PopulationBean.backgroundGradientPaint}"</span>
                      titlePaint=<span class="code-quote">"green"</span>&gt;
      &lt;/o:barChartView&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<h5><a name="Chart2.x-ChartAreas"></a>Chart Areas</h5>

<p>Each chart area can be styled separately, but if no explicitly defined style for a certain area is provided, its
    parent style will be used. A standard CSS-like style definition is used for setting a visual property for the chart
    elements. Also, the CSS principle is applied, i.e. if you specify <b>style</b>=<i>"background: red;"</i> for the
    chart area and do not use any style definition for the plot area which is nested in the chart area, <b>style</b>=<i>"background:
        red;"</i> will be used for the plot area too.</p>

<p>The same principle applies to the standard HTML document. If you provide a set of nested <u>&lt;div&gt;</u> elements
    and style properties are provided for an outer <u>&lt;div&gt;</u> , an inner <u>&lt;div&gt;</u> element will be
    rendered following the rules of the outer <u>&lt;div&gt;</u>. So, for a better understanding of the chart area
    styling, you can interpret these areas as a set of nested HTML block elements like <u>&lt;div&gt;</u> or <u>&lt;span&gt;</u>.
</p>

<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
As the <b><cite>Chart</cite></b> component generates the chart image on the server side, it's possible
                to use only the <b>style</b> attributes (or the <b>textStyle</b> attribute for the <u>
                    &lt;o:chart&gt;</u> tag). Use of <b>styleClass</b> attributes for specifying CSS class names is not
                allowed. CSS styles and classes defined for the entire page and other HTML elements on the page do not
                affect the chart area. The cascading rules are applied starting with the chart area.
</blockquote>

<p>The following CSS properties are supported:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Name</th>
            <th class="confluenceTh"> Example</th>
            <th class="confluenceTh"> Variations</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>background</b></td>
            <td class="confluenceTd"> backgound: #ff0000;</td>
            <td class="confluenceTd"> background-color: #ff0000;</td>
            <td class="confluenceTd"> The color used to draw the background of the area for which it is defined.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>border</b></td>
            <td class="confluenceTd"> border: 1px solid #0000ff;</td>
            <td class="confluenceTd">&nbsp;</td>
            <td class="confluenceTd"> The color used to draw the border of the area for which it is defined. If this
                property is used for a line style, it describes the visual property of the line.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>color</b></td>
            <td class="confluenceTd"> color: #0000ff;</td>
            <td class="confluenceTd">&nbsp;</td>
            <td class="confluenceTd"> The color used for the text within the area.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>margin</b></td>
            <td class="confluenceTd"> margin: 5px 5px 5px 5px;</td>
            <td class="confluenceTd">&nbsp;</td>
            <td class="confluenceTd"> The margin of the area.</td>
        </tr>
        </tbody>
    </table>
</div>

<p>If you use other CSS properties, no error will occur but they will take no effect.</p>

<p>By default, the <b><cite>Chart</cite></b> component has the width and height equal to 400px. To change them, use the
    <b>width</b> and <b>height</b> attributes. You can also define these attributes as value-binding expressions that
    reference <tt>int</tt> values.</p>

<h5><a name="Chart2.x-ChartAxes"></a>Chart Axes</h5>


<p>You can specify which axes are shown on the chart with the <b>showAxes</b> attribute of the <u>&lt;o:lineChartView&gt;</u>
    and <u>&lt;o:barChartView&gt;</u> tags. The <b><cite>pieChartView</cite></b> component cannot have axes. The <b>showAxes</b>
    attribute can take the following values:</p>
<ul>
    <li><i>"key"</i> - only the "key" axis is shown.</li>
    <li><i>"value"</i> - only the "value" axis is shown.</li>
    <li><i>"both"</i> (default) - both axes are shown.</li>
    <li><i>"none"</i> - there is no any axis on the chart.</li>
</ul>


<p>If you specify axes with the <b>showAxes</b> attribute, the axes will have default look-and-feel. If you need more
    customization options, you can use the following tags:</p>
<ul>
    <li><u>&lt;o:chartAxis&gt;</u> - a chart axis of any type.</li>
    <li><u>&lt;o:numberAxis&gt;</u> - an axis with numeric values or keys.</li>
    <li><u>&lt;o:dateAxis&gt;</u> - an axis with date values or keys.</li>
    <li><u>&lt;o:categoryAxis&gt;</u> - an axis for a chart with discrete data.</li>
</ul>


<p>These tags should be nested within a particular chart type component: <b><cite>lineChartView</cite></b> and <b><cite>barChartView</cite></b>.
</p>

<p>You can specify both axes with the same parameters or customize each axis separately. The <b>domain</b> attribute
    lets you specify to which axes the values of the attributes specified in the axes tags are actually applied. The
    attribute can take the following values:</p>
<ul>
    <li><i>"both"</i> (default) - attribute values are applied for both axes.</li>
    <li><i>"value"</i> - attribute values are applied for the "value" axis only.</li>
    <li><i>"key"</i> - attribute values are applied for the "key" axis only.</li>
</ul>


<p>For the <u>&lt;o:numberAxis&gt;</u> and <u>&lt;o:dateAxis&gt;</u> tags, you can specify the minimum and maximum scale
    values on the axis by using the <b>lowerBound</b> and <b>upperBound</b> attributes. These attributes should be used
    if you need that axes are displayed in the same way, independent of data.</p>

<p>In the following example, you can see <b><cite>NumberAxis</cite></b> and <b><cite>CategoryAxis</cite></b> specified
    and a style applied to both axes:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart width=<span class="code-quote">"350"</span> height=<span
        class="code-quote">"300"</span>
                 model=<span class="code-quote">"#{AverageTemp}"</span>&gt;
  &lt;o:barChartView binding=<span class="code-quote">"#{ChartDemo.barView}"</span>&gt;
    &lt;o:categoryAxis domain=<span class="code-quote">"key"</span> position=<span class="code-quote">"up_45"</span>/&gt;
    &lt;o:numberAxis domain=<span class="code-quote">"value"</span> lowerBound=<span class="code-quote">"-30"</span> upperBound=<span
            class="code-quote">"45"</span>/&gt;
    &lt;o:chartAxis domain=<span class="code-quote">"all"</span> style=<span class="code-quote">"color:#4747B3"</span>/&gt;
  &lt;/o:barChartView&gt;
  &lt;o:chartTitle text=<span class="code-quote">"Average Temperature During the Year"</span>/&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<h5><a name="Chart2.x-PieSlices"></a>Pie Slices</h5>

<p>One of the slices in a pie chart can be pulled out on a mouse click or according to some condition. The <u>&lt;o:pieSectorProperties&gt;</u>
    tag is used to apply a style to pie slices and specify whether or not a pie slice is pulled out upon a mouse click.
    This tag should be placed inside the <b><cite>pieChartView</cite></b> component.</p>

<p>The condition according to which a style is applied to pie sector and pie sector is pulled out is specified in the
    <b>condition</b> attribute. This attribute should be specified as value-binding expression. When you define the <b>condition</b>
    attribute, you can use request-scope variables that are described in the appropriate section.</p>

<p>A pie slice that meets the condition specified in the <b>condition</b> attribute can be pulled out. You can specify
    whether or not a pie sector that meets the condition is pulled out by using the <b>pulled</b> attribute. It defines
    the distance at which this sector is moved away from the center of the pie. To indicate how far from the center a
    pie slice should be pulled out, set the <b>pulled</b> attribute to a float-pointing value from "0" to "1", as a
    percentage of the radius. Setting a value greater than 1 will move the pie slice outside the chart graph.</p>

<p>The following example shows the usage of the <u>&lt;o:pieSectorProperties&gt;</u> tag:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart width=<span class="code-quote">"500"</span> height=<span
        class="code-quote">"300"</span>
               model=<span class="code-quote">"#{ChartView.pieChartModel}"</span>&gt;
  &lt;o:pieChartView binding=<span class="code-quote">"#{ChartView.pieView}"</span>&gt;
     &lt;o:pieSectorProperties condition=<span class="code-quote">"#{ChartView.selectedSector || ChartView.defaultSector}"</span>
                           pulled=<span class="code-quote">"0.1f"</span>&gt;
      &lt;/o:pieSectorProperties&gt;
   &lt;/o:pieChartView&gt;
   &lt;o:chartTitle text=<span class="code-quote">"Total Income"</span>/&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<h5><a name="Chart2.x-CustomizingBarChartAppearance"></a>Customizing Bar Chart Appearance</h5>

<p>Using the <b>showGradient</b> attribute of the <u>&lt;o:barChartView&gt;</u> tag, it is possible to turn on or off
    painting bars' content with gradient fill. The <b>showGradient</b> attribute can be set to "true", "false" or
    defined as a value binding expression that points to a property of type boolean.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{ChartView.barChartModel}}"</span>&gt;
  &lt;o:barChartView showGradient=<span class="code-quote">"<span class="code-keyword">false</span>"</span>&gt;
  &lt;/o:barChartView&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<p>In addition, it is possible to customize the parameters used to display the bar's gradient. These parameters allow
    customizing how the "shiny" part of the bar gradient is displayed. It can be done using three attributes of <u>&lt;o:barChartView&gt;</u>
    tag: <b>g1WhitePosition</b>, <b>g2FullIntensityPosition</b>, <b>g3LightIntensityPosition</b>. These attributes
    should be specified as numbers in range [0..1], which correspond to the position of the appropriate gradient portion
    within a bar. </p>

<p>Here's a more detailed description of how these attributes are processed. Let's consider a chart with vertical bars.
    The background for each of the bars is in fact always painted with several adjacent gradients, and it's possible to
    customize the size of each gradient. Positions within a bar are specified as double numbers in range [0..1], where
    <i>0</i> corresponds to the left bar's edge and <i>1</i> corresponds to the right bar's edge. The colors for
    gradients are derived from the current series' color, referred to as main color below. Here's a list of gradients
    from left to right with their positions:</p>
<ul class="alternate" type="square">
    <li>a gradient from the main color to white, which spans from <i>0</i> to <b>g1WhitePosition</b>;</li>
    <li>a gradient from white to the main color, which spans from <b>g1WhitePosition</b> to
        <b>g2FullIntensityPosition</b>;
    </li>
    <li>a gradient from the main color to a lightened main color, which spans from <b>g2FullIntensityPosition</b> to <b>g3LightIntensityPosition</b>;
    </li>
    <li>a gradient from the lightened main color to the main color, which spans from <b>g3LightIntensityPosition</b> to
        <i>1</i>.
    </li>
</ul>


<p>Here's an example of customizing these gradient parameters:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{ChartView.barChartModel}"</span>&gt;
    &lt;o:barChartView showGradient=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                    g1WhitePosition=<span class="code-quote">"0.01"</span>
                    g2FullIntensityPosition=<span class="code-quote">"0.05"</span>
                    g3LightIntensityPosition=<span class="code-quote">"0.85"</span>&gt;
    &lt;/o:barChartView&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<h5><a name="Chart2.x-Lines"></a>Lines</h5>

<p>Lines in a line chart can be customized using the <b>defaultLineStyle</b> or <b>lineStyles</b> attribute of the <u>
    &lt;o:lineChartView&gt;</u> tag. The <b>defaultLineStyle</b> attribute can be specified with a simple CSS-like
    declaration, such as "3px dotted green", or using a value biding expression that points to a property of type <tt>org.openfaces.component.chart.LineStyle</tt>
    , which allows specifying an arbitrary line pattern using the <tt>java.awt.BasicStroke</tt> class (or other <tt>java.awt.Stroke</tt>
    implementation), which is the standard way of specifying line styles in Java2D. See the <a
            href="http://java.sun.com/javase/6/docs/api/java/awt/BasicStroke.html" class="external-link" rel="nofollow"><tt>BasicStroke</tt>
        JavaDoc</a>}} for instructions on constructing its instances.</p>

<p>The <b>lineStyles</b> attribute can be specified as a value binding expression that points to a property that
    represents a collection of <tt>org.openfaces.component.chart.LineStyle</tt> type. This attribute can be used instead
    of the <b>defaultLineStyle</b> if a chart displays multiple series and you'd like to specify different line styles
    for each of the series. The usage of the <b>lineStyles</b> attribute will override the settings defined in <b>defaultLineStyle</b>
    attribute.</p>

<p>Also, lines in a line chart can be customized by declaring the <u>&lt;o:lineProperties&gt;</u> tag. This tag should
    be defined as a child for <u>&lt;o:lineChartView&gt;</u> tag.</p>

<p>The condition according to which the properties from the <u>&lt;o:lineProperties&gt;</u> tag are applied can be
    specified by using the <b>condition</b> attribute. This attribute should be specified as a value-binding expression.
    When you define the <b>condition</b> attribute, you can use request-scope variables that are described in the
    appropriate section.</p>

<p>The data series that meets the condition can be hidden on a chart. You can specify whether or not to show the series
    using the <b>hideSeries</b> boolean attribute. By default, it is <i>"false"</i>.</p>

<p>You can also specify whether or not to show the legend for the lines of the data series that meet the condition by
    using the <b>showInLegend</b> attribute. By default, it is set to <i>"true"</i>. The <b>shapesVisible</b> attribute
    specifies whether or not data markers on the lines of data series that meets the condition are visible. By default,
    it is set to <i>"true"</i>.</p>

<p>You can also specify whether or not to show data markers on the line chart for all visible data series by using the
    <b>shapesVisible</b> attribute. By default, it is set to <i>"true"</i>.</p>

<p>The following example shows the usage of the <u>&lt;o:lineProperties&gt;</u> tag:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart width=<span class="code-quote">"500"</span> height=<span
        class="code-quote">"400"</span>
           model=<span class="code-quote">"#{WeatherData}"</span>&gt;
  &lt;o:lineChartView shapesVisible=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                 binding=<span class="code-quote">"#{TestView.lineView}"</span>&gt;
    &lt;o:lineProperties condition=<span class="code-quote">"#{point.series.key=='Ukraine'}"</span>
                          shapesVisible=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                          showInLegend=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                          style=<span class="code-quote">"border:none;"</span>&gt;
    &lt;/o:lineProperties&gt;
  &lt;/o:lineChartView&gt;
  &lt;o:chartTitle text=<span class="code-quote">"Temperature Distribution During a Year <span
            class="code-keyword">for</span> #{TestView.pieInfo.key}"</span>/&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<h5><a name="Chart2.x-ShapesFillandOutlineCustomization"></a>Shapes Fill and Outline Customization</h5>

<p>It is possible to customize fill and outline styles of shapes used to represent chart items in line charts. Shape
    outline style can be customized using <b>defaultOutlineStyle</b> or <b>outlines</b> attributes of <u>&lt;o:lineChartView&gt;</u>
    tag, if you'd like to specify outline styles for multiple series. Similar to the line style customization the <b>defaultOutlineStyle</b>
    attribute can be specified with a simple CSS-like line style declaration, like "3px dotted green", or using the
    value biding expression that points to the property of type <tt>org.openfaces.component.chart.LineStyle</tt> class,
    which allows a more flexible line style customization because of using any <tt>java.awt.BasicStroke</tt> (or other
    <tt>java.awt.Stroke</tt>) implementation, which is the standard way of specifying line styles in Java2D.</p>

<p>The <b>outlines</b> attribute can be specified with a value binding expression that points to a property that
    represents a collection of <tt>org.openfaces.component.chart.LineStyle</tt> type. The usage of the <b>outlines</b>
    attribute will override the settings defined in <b>defaultOutlineStyle</b> attribute.</p>

<p>Shape fill paint can be customized using <b>defaultFillColor</b>, or <b>fillPaints</b> attributes in case of
    customizing multiple series, of <u>&lt;o:lineChartView&gt;</u> tag. The <b>defaultFillColor</b> attribute can be
    specified with an in-place color literal, like "green", "red", or "#8040ff", or as a value biding expression that
    points to a property of type <tt>java.awt.Paint</tt>.</p>

<p>The <b>fillPaints</b> attribute can be specified as a value binding expression that points to a property that
    represents a collection of <tt>java.awt.Paint</tt> instances. The usage the <b>fillPaints</b> attribute will
    override the settings defined in <b>defaultFillColor</b> attribute.</p>

<h5><a name="Chart2.x-LineAreaFill"></a>Line Area Fill</h5>

<p>Line charts has an advanced customization that enables an ability to fill the area below the line with a gradient or
    a flat color. This functionality can be enabled by adding either <u>&lt;o:gradientLineAreaFill&gt;</u> or <u>&lt;o:solidLineAreaFill&gt;</u>
    tag as a child of <u>&lt;o:lineChartView&gt;</u> tag.</p>

<p>The <u>&lt;o:gradientLineAreaFill&gt;</u> tag is used to fill the area with a gradient from current line's color to
    the chart's background color.</p>

<p>It is possible to customize the level of transparency of both sides of a gradient using the
    <b>maxValueTransparency</b> and <b>minValueTransparency</b> attributes.</p>

<p>The <u>&lt;o:solidLineAreaFill&gt;</u> tag can be used as an alternative to <u>&lt;o:gradientLineAreaFill&gt;</u> in
    order to fill the area with current line's color. It is also possible to customize the transparency of the color
    using the <u>transparency</u> attribute of <u>&lt;o:solidLineAreaFill&gt;</u> tag.</p>

<h5><a name="Chart2.x-Gridlines"></a>Gridlines</h5>

<p>Gridlines for a line and bar chart can be customized with the <u>&lt;o:chartGridLines&gt;</u> tag which you should
    place inside <u>&lt;o:lineChartView&gt;</u> or <u>&lt;o:barChartView&gt;</u>. To specify whether the gridlines are
    visible or not, use the <b>visible</b> attribute. By default, it is <i>"true"</i>.</p>

<p>You can customize both vertical and horizontal gridlines at the same time or separately. The <b>domain</b> attribute
    specifies to which gridlines a style is applied. This attribute can take the <i>"key"</i>, <i>"value"</i> and <i>"both"</i>
    values. By default, the <b>domain</b> attribute is set to <i>"both"</i>.</p>

<p>A style for the gridlines can be applied by setting the <b>style</b> attribute of the <u>&lt;o:chartGridLines&gt;</u>
    tag.</p>

<h5><a name="Chart2.x-BarOutlineCustomization"></a>Bar Outline Customization</h5>

<p>It is possible to customize outline styles for bars in bar charts. Bar outline style can be customized using <b>defaultOutlineStyle</b>
    or <b>outlines</b> attributes of <u>&lt;o:barChartView&gt;</u> tag. The <b>defaultOutlineStyle</b> attribute can be
    specified with a simple CSS-like declaration, such as "3px dotted green", or using the value biding expression that
    points to a property of type <tt>org.openfaces.component.chart.LineStyle</tt>. The <tt>org.openfaces.component.chart.LineStyle</tt>
    class has <tt>color</tt> and <tt>stroke</tt> properties. The <tt>stroke</tt> property sallows specifying an
    arbitrary line pattern by creating appropriate <tt>java.awt.BasicStroke</tt> instances, which is the standard way of
    specifying line styles in Java2D. See the <a href="http://java.sun.com/javase/6/docs/api/java/awt/BasicStroke.html"
                                                 class="external-link" rel="nofollow"><tt>BasicStroke</tt> JavaDoc</a>}}
    for instructions on constructing its instances.</p>

<p>The <b>outlines</b> attribute can be used when a chart displays several series, and it should be specified as a value
    binding expression that points to a collection of <tt>org.openfaces.component.chart.LineStyle</tt> instances. The
    usage of the <b>outlines</b> attribute will override the settings defined in <b>defaultOutlineStyle</b> attribute.
</p>

<h5><a name="Chart2.x-Shadowcustomization"></a>Shadow customization</h5>

<p>Using the <b>showShadow</b> attribute of the <u>&lt;o:barChartView&gt;</u> or <u>&lt;o:pieChartView&gt;</u> tag, it
    is possible to turn on or off shadows displayed on the chart. The <b>showShadow</b> attribute can be set to "true",
    "false" or defined with a value binding expression that points to a property of type boolean.</p>

<p>Both <u>&lt;o:barChartView&gt;</u> and <u>&lt;o:pieChartView&gt;</u> tags have a <b>shadowColor</b> attribute that
    can be used to customize the color of shadow. This attribute can be defined with as in-place CSS color literals,
    like "red", "blue", or "#8040ff", or defined as a value binding expression that points to a property of type <tt>java.awt.Color</tt>.
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>&gt;
    &lt;o:barChartView showShadow=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> shadowColor=<span class="code-quote">"blue"</span>/&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<p>Also, it is possible to customize offsets for the shadow by specifying the <b>shadowXOffset</b> and
    <b>shadowYOffset</b> attributes of <u>&lt;o:barChartView&gt;</u> or <u>&lt;o:pieChartView&gt;</u> tags. These
    attributes should be specified as double-type values or as a value binding expression that points to the property of
    type double.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>&gt;
    &lt;o:pieChartView showShadow=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> shadowColor=<span class="code-quote">"blue"</span>
                    shadowXOffset=<span class="code-quote">"10.0"</span> shadowYOffset=<span
            class="code-quote">"5.0"</span>/&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<h5><a name="Chart2.x-DataSeries"></a>Data Series</h5>

<p>By default, data series use default colors of the <b><cite>JFreeChart</cite></b> component. You can apply custom
    colors to the data series with the <b>colors</b> attribute, by specifying a comma-separated list of colors. The <b>colors</b>
    attribute can be specified for all chart types supported by the <b><cite>Chart</cite></b> component: <u>&lt;o:pieChartView&gt;</u>,
    <u>&lt;o:lineChartView&gt;</u>, and <u>&lt;o:barChartView&gt;</u>.</p>

<p>For a line and bar chart, colors will be applied in the order the data series are defined in the backing bean. For a
    pie chart, colors are applied clockwise.</p>

<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
Colors for data series and pie slices can be specified <em>only</em> as RGB values.
</blockquote>

<p>The following example shows a pie chart with custom colors for each slice:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>
         titleText=<span class="code-quote">"#{PopulationBean.title}"</span>&gt;
  &lt;o:pieChartView colors=<span class="code-quote">"#3E8EB3, #5ACAFF, #B3773E, #FFC559"</span> /&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<h5><a name="Chart2.x-Labels"></a>Labels</h5>

<p>To identify data plotted in the chart, the <b><cite>Chart</cite></b> component provides the following labels:</p>
<ul>
    <li>Data labels displayed next to data points of the data series (in the line and bar charts).</li>
    <li>Callouts, or percentage labels, that point to the slices of a pie chart.</li>
    <li>Axis title that identify each axis on the line or bar charts.</li>
    <li>Tick-mark labels that identify values on the axis on the line or bar charts.</li>
</ul>


<p>You can specify whether or not to show labels with the <b>labelsVisible</b> boolean attribute of a corresponding
    chart type: <u>&lt;o:lineChartView&gt;</u>, <u>&lt;o:barChartView&gt;</u>, or <u>&lt;o:pieChartView&gt;</u>. By
    default, data labels are hidden. To apply a style to data labels, nest the <u>&lt;o:chartLabels&gt;</u> tag within a
    required chart type.</p>

<p>To specify whether to show axis titles, use the <b>labelVisible</b> attribute of any axis type: <u>&lt;o:chartAxis&gt;</u>,
    <u>&lt;o:numberAxis&gt;</u>, <u>&lt;o:dateAxis&gt;</u>, <u>&lt;o:categoryAxis&gt;</u>. By default, it is set to <i>"true"</i>.
    Text for the axis titles can be set with the <b>keyAxisLabel</b> and <b>valueAxisLabel</b> attributes of the <u>&lt;o:lineChartView&gt;</u>
    or <u>&lt;o:barChartView&gt;</u> tags. For more information about the axes, read the section <a
            href="#Chart2.x-ChartAxes">Chart Axes</a>.</p>

<p>Tick marks on the axes can be specified with the <b>ticksVisible</b> and <b>ticksLabelsVisible</b> boolean attributes
    of a specific axis type. The <b>ticksVisible</b> attribute defines whether to show ticks on the axis, and the <b>ticksLabelsVisible</b>
    attribute is responsible for displaying tick-mark labels. By default, both attributes are set to <i>"true"</i>. A
    style for the ticks can be specified with the <u>&lt;o:chartAxisTicks&gt;</u> tag that should be defined as a child
    of <u>&lt;o:barChartView&gt;</u> and <u>&lt;o:lineChartView&gt;</u> chart types.</p>

<p>If your chart has a time-scale axis, you can specify the date format of tick-mark labels by using the
    <b>dateFormat</b> attribute of the <u>&lt;o:dateAxis&gt;</u> tag. The <b>dateFormat</b> attribute should be bound to
    an <tt>java.text.DateFormat</tt> instance.</p>

<p>The following example shows all the chart labels specified:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>
         titleText=<span class="code-quote">"#{PopulationBean.title}"</span>&gt;
  &lt;o:lineChartView labelsVisible=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
               keyAxisLabel=<span class="code-quote">"Cities"</span>
               valueAxisLabel=<span class="code-quote">"Population"</span>&gt;
    &lt;o:chartLabels style=<span class="code-quote">"color:gray; font-size: 8pt;"</span>/&gt;
    &lt;o:chartAxis labelsVisible=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                 ticksVisible=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                 ticksLabelsVisible=<span class="code-quote">"<span class="code-keyword">true</span>"</span>/&gt;
  &lt;/o:lineChartView&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>
<p>You can change the way axis labels are aligned and rotated by using the <b>position</b> attribute of the <u>&lt;o:categoryAxis&gt;</u>
    tag. The attribute can take the following values:</p>
<ul>
    <li><i>"standard"</i> (default) - Data labels are aligned horizontally.</li>
    <li><i>"up_90"</i> - Data labels are rotated bottom-up by 90 degrees.</li>
    <li><i>"up_45"</i> - Data labels are rotated bottom-up by 45 degrees.</li>
    <li><i>"down_90"</i> - Data labels are rotated top-to-bottom by 90 degrees.</li>
    <li><i>"down_45"</i> - Data labels are rotated top-to-bottom by 45 degrees.</li>
</ul>

<p>In addition to the above customization, it is possible to customize label positions for <u>
    &lt;o:lineChartView&gt;</u> and <u>&lt;o:barChartView&gt;</u> chart types. It can be done using the <b>defaultLabelsPosition</b>,
    <b>positiveLabelsPosition</b>, <b>negativeLabelsPosition</b> attributes. Each of these attributes specifies label
    alignment for the appropriate group of items (all, positive and negative respectively) using one of the following
    values: </p>
<ul class="alternate" type="square">
    <li><i>"center"</i></li>
    <li><i>"outsideTop"</i></li>
    <li><i>"outsideLeft"</i></li>
    <li><i>"outsideRight"</i></li>
    <li><i>"outsideBottom"</i></li>
    <li><i>"insideTop"</i></li>
    <li><i>"insideLeft"</i></li>
    <li><i>"insideRight"</i></li>
    <li><i>"insideBottom"</i></li>
</ul>


<p>In addition, it is possible to define these attributes as a value binding expression that points to a property of
    type <tt>org.openfaces.component.chart.ChartLabelPosition</tt>.</p>

<h5><a name="Chart2.x-Markerssupport"></a>Markers support</h5>

<p>In Line and Bar charts it is possible to add chart markers in order to highlight specific value or range of values on
    a chart. </p>

<p><b><cite>Marker</cite></b> is a sub-component, represented by <u>&lt;o:marker&gt;</u> tag, that provides a support
    for displaying markers on line and bar charts. </p>

<p>In order to display markers on a chart, the appropriate <u>&lt;o:marker&gt;</u> tags should be placed inside of one
    of the following two container tags:</p>
<ul class="alternate" type="square">
    <li><u>&lt;o:domainMarkers&gt;</u> tag – represents a container for markers of chart's key axis;</li>
    <li><u>&lt;o:rangeMarkers&gt;</u> tag – represents a container for markers of chart's value axis.</li>
</ul>


<p>Both of these container tags should in turn be added as a children of <u>&lt;o:barChartView&gt;</u> or <u>&lt;o:lineChartView&gt;</u>
    tags, and, as mentioned above, filled with a <u>&lt;o:marker&gt;</u> tags in order to display them on the chart.</p>

<p>You can use the <b>startValue</b> and <b>endValue</b> attributes of the <u>&lt;o:marker&gt;</u> tag to specify a
    range that should be displayed by this marker, or just a <b>value</b> attribute, which allows displaying a single
    value instead of a range. You can specify a text label that should be displayed for the marker using the
    <b>label</b> attribute of <u>&lt;o:marker&gt;</u> tag. Label style can be customized with the <b>textStyle</b>
    attribute, and its position relative to the marker itself is specified using the <b>labelAnrchor</b> attribute,
    which can take the following values:</p>
<ul class="alternate" type="square">
    <li><i>center</i></li>
    <li><i>top</i></li>
    <li><i>bottom</i></li>
    <li><i>left</i></li>
    <li><i>right</i></li>
    <li><i>topLeft</i></li>
    <li><i>topRight</i></li>
    <li><i>bottomLeft</i></li>
    <li><i>bottomRight</i></li>
</ul>


<p>Please also refer to the the <u></u> tag reference for the full list of customization attributes.</p>

<p>Here's an example of defining a bar chart with two markers – one domain marker that highlights a bar with a key of
    <i>"twenty"</i> as a vertical stripe labeled with "Special" text, and one range marker, which highlights value of
    <i>35.0</i> as a horizontal line.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span
        class="code-quote">"#{DefaultTestBean.defaultChartModel}"</span> width=<span class="code-quote">"400"</span> height=<span
        class="code-quote">"400"</span>&gt;
  &lt;o:barChartView&gt;
    &lt;o:domainMarkers&gt;
      &lt;o:marker value=<span class="code-quote">"twenty"</span> label=<span class="code-quote">"Special"</span>/&gt;
    &lt;/o:domainMarkers&gt;
    &lt;o:rangeMarkers&gt;
      &lt;o:marker value=<span class="code-quote">"35.0"</span>/&gt;
    &lt;/o:rangeMarkers&gt;
  &lt;/o:barChartView&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>
<h5><a name="Chart2.x-Legend"></a>Legend</h5>

<p>You can specify whether or not to show the chart legend by setting the <b>legendVisible</b> attribute of the
    <b><cite>Chart</cite></b> component. By default, it is set to <i>"true"</i>.</p>

<p>To apply a style to the legend and specify its position, use the <u>&lt;o:chartLegend&gt;</u> tag. The legend
    position relative to the chart is specified by setting the <b>position</b> attribute to one of the following values:
    <i>top</i>, <i>bottom</i> (default), <i>left</i>, and <i>right.</i></p>

<h5><a name="Chart2.x-ChartTitle"></a>Chart Title</h5>

<p>The chart title is specified by setting the text in the <b>title</b> attribute of the <b><cite>Chart</cite></b>
    component. If you want to customize the chart title, use the <b>text</b> attribute of the <u>
        &lt;o:chartTitle&gt;</u> tag.</p>

<p>There are also the <b>tooltip</b>, <b>url</b>, <b>action</b>, and <b>actionListener</b> attributes which you can use
    for making the chart title respond to user actions (for more details, see the section <a
            href="#Chart2.x-ChartToolTips">Chart ToolTips</a>).</p>

<h5><a name="Chart2.x-ChartToolTips"></a>Chart ToolTips</h5>

<p>Certain chart elements can respond to user actions. For example, when the mouse pointer is placed over a specific
    chart element, a tooltip can appear. To specify text for the tooltip, use the <b>tooltip</b> attribute. It can be
    also specified as a value-binding expression.</p>

<p>The user can be redirected after clicking on a specific chart element. To specify the destination URL, use the
    <b>url</b> attribute. The <b>action</b> and <b>actionListener</b> attributes are similar to the corresponding
    attributes of the <b><cite>HTMLCommandButton</cite></b> component, i.e. are specified as a method-binding.</p>

<p>Almost all chart elements have the <b>tooltip</b>, <b>url</b>, <b>action</b>, <b>actionListener</b> attributes. You
    can specify them for the <u>&lt;o:pieChartView&gt;</u>, <u>&lt;o:lineChartView&gt;</u>, <u>
        &lt;o:barChartView&gt;</u>, <u>&lt;o:chartTitle&gt;</u> tags.</p>

<p>The following example shows the usage of all these attributes:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>
         titleText=<span class="code-quote">"#{PopulationBean.title}"</span>&gt;
  &lt;o:pieChartView tooltip=<span class="code-quote">"#{sector.key}"</span>
              action=<span class="code-quote">"#{TestView.onSectorClickAction}"</span>
              actionListener=<span class="code-quote">"#{TestView.onSectorClickActionListener}"</span>
              url=<span class="code-quote">"detailInfo.jsp"</span>/&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<h5><a name="Chart2.x-SpecifyingTransparency"></a>Specifying Transparency</h5>

<p>You can specify transparency for the plot area or pie graph with the <b>foregroundAlpha</b> attribute of the <u>&lt;o:lineChartView&gt;</u>
    , <u>&lt;o:barChartView&gt;</u> or <u>&lt;o:pieChartView&gt;</u> tag. Transparency should be specified as a
    percentage, from "0" to "1". The default value is <i>"1"</i>.</p>

<h4><a name="Chart2.x-DisplayingaMessageforEmptyData"></a>Displaying a Message for Empty Data</h4>

<p>If there is no data to be plotted in a chart, the <b><cite>Chart</cite></b> component is not displayed. You can
    specify message text to be displayed in place of the chart using the <b>text</b> attribute of the <u>&lt;o:chartNoDataMessage&gt;</u>
    tag. To apply a style to the text, use the <b>style</b> attribute. The <u>&lt;o:chartNoDataMessage&gt;</u> tag
    should be placed inside any chart type: <b><cite>pieChartView</cite></b>, <b><cite>barChartView</cite></b>,
    <b><cite>lineChartView</cite></b>.</p>

<h4><a name="Chart2.x-BuiltInContextMenuSupport"></a>Built In Context Menu Support</h4>

<p>It is possible to enable the standard chart context menu to allow performing useful actions on chart, like saving and
    printing the chart. The context menu support can be turned on by adding the <u>&lt;o:chartMenu&gt;</u> tag inside of
    the <u>&lt;o:chart&gt;</u> tag.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>&gt;
    &lt;o:chartMenu/&gt;
    &lt;o:barChartView/&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<p>It is possible to customize the content and appearance of the standard menu by customizing the <u>
    &lt;o:chartMenu&gt;</u> tag's attributes and child tags. Adding any menu item tags inside of the <u>&lt;o:chartMenu&gt;</u>
    tag will replace the standard structure with the custom menu item hierarchy. This provides the full flexibility for
    reordering, restyling or removing the standard items and adding the custom ones. The standard menu items can be
    specified with the following tags:</p>
<ul class="alternate" type="square">
    <li><u>saveChartMenuItem</u> tag as the name says allows saving the chart as an image;</li>
    <li><u>printChartMenuItem</u> tag provides a functionality for displaying the print dialog in order to print the
        chart.
    </li>
</ul>


<p>Additionally, you can place a <u>&lt;o:menuSeparator&gt;</u> tag to insert separators and a <u>&lt;o:menuItem&gt;</u>
    tag to add custom menu items.</p>

<h4><a name="Chart2.x-CustomItemPopups"></a>Custom Item Popups</h4>

<p>It is possible to add custom popups to the charts to allow displaying extended content for each chart item, which can
    be useful for example when implementing a drill down functionality. Custom item popups can be enabled by specifying
    the <u>&lt;o:chartPopup&gt;</u> tag as a child of chart view tags.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>&gt;
    &lt;o:pieChartView&gt;
        &lt;o:chartPopup&gt;
             &lt;o:chart model=<span class="code-quote">"#{PopulationBean.detailedPopulation}"</span>&gt;
                 &lt;o:chartTitle text=<span class="code-quote">"#{sector.key}"</span>/&gt;
                 &lt;o:barChartView/&gt;
             &lt;/o:chart&gt;
        &lt;/o:chartPopup&gt;
    &lt;/o:pieChartView&gt;
&lt;/o:chart&gt;
</pre>
    </div>
</div>

<p>As a container, the <b><cite>ChartPopup</cite></b> lets you place any kind of JSF components inside it to build its
    content. You can use the <tt>"sector"</tt> (for pie charts) and <tt>"point"</tt> (for bar and line charts) request
    scope variables when defining the child components of <u>&lt;o:chartPopup&gt;</u> tag to specify the item-dependent
    content. For example the <tt>PopulationBean.getDetailedPopulation()</tt> function can retrieve the <tt>"sector"</tt>
    variable using the <tt>Faces.var("sector", PieSectorInfo.class)</tt> function and return different model for each
    respective sector.</p>

<p>By default, the <b><cite>ChartPopup</cite></b> component is adjusted to accommodate its content. However, you can set
    fixed width and height in any units (px, mm, em, etc) by using the <b>width</b> and <b>height</b> attributes of <u>
        &lt;o:chartPopup&gt;</u> tag.</p>

<p>You can customize a style for the <b><cite>ChartPopup</cite></b> component in the normal and rollover states using
    the <b>style</b> and <b>styleClass</b> and the <b>rolloverStyle</b> and <b>rolloverClass</b> attributes
    respectively.</p>

<p>The <b><cite>ChartPopup</cite></b> component supports a set of standard client-side events such as <b>onclick</b>,
    <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>,
    <b>onkeydown</b>, <b>onkeypress</b>, <b>onkeyup</b>.</p>

<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
Note that the keyboard events such as <b>onkeydown</b>, <b>onkeypress</b>, and <b>onkeyup</b> are fired
                only if the <b><cite>ChartPopup</cite></b> component contains elements that provide these events, for
                example <b><cite>HTMLInputText</cite></b>.
</blockquote>
            
<h4><a name="Chart2.x-InteractiveSelectionSupport"></a>Interactive Selection Support</h4>

<p>Adding the <u>&lt;o:chartSelection&gt;</u> tag <u>&lt;o:chart&gt;</u> tag turns on an ability for interactive chart
    item selection. This means that a user can select a chart item (sector in pie charts, bar in bar charts, or shape in
    line charts) by clicking on it, and application developer has an ability to detect the selected item and optionally
    update the dependent content with Ajax on selection change.</p>

<p>Here's a simple example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:chart model=<span class="code-quote">"#{PopulationBean.population}"</span>&gt;
    &lt;o:chartSelection item=<span class="code-quote">"#{PopulationBean.selectedCategory}"</span> render=<span
            class="code-quote">"detailTable"</span>/&gt;
    &lt;o:pieChartView/&gt;
&lt;/o:chart&gt;

&lt;o:dataTable id=<span class="code-quote">"detailTable"</span> ...&gt;
</pre>
    </div>
</div>

<p>When the user clicks on a chart item to select it, an appropriate Ajax request is issued to the server to load a
    chart with the new selection. There is a possibility of invoking a server action during this Ajax request. This can
    be done using the <b>actionListener</b> attribute. This attribute should be specified as a method binding expression
    pointing at an action listener to be invoked. The referred method should receive one parameter of type <tt>javax.faces.event.ActionEvent</tt>.
    The other possible way to invoke server-side listener is to use the <b>action</b> attribute. This attribute should
    be specified as a method binding expression pointing to an action listener to be invoked. In this case the referred
    method shouldn't receive any arguments.</p>

<p>Chart item selection performed using the <b><cite>Ajax</cite></b> component may need some additional data entered on
    the page to be submitted to the server for processing. Here are the rules that are used to determine the components
    whose data should be submitted and processed on the server:</p>
<ul class="alternate" type="square">
    <li>All reloaded components specified in the <b>render</b> attribute are submitted to the server.</li>
    <li>It is possible to specify the list of components that should be submitted in addition to the ones mentioned
        above by explicitly specifying their ids in the <b>execute</b> attribute. These components will be submitted to
        the server for processing their data, but they won't be reloaded as a result of Ajax request. This feature is
        useful for a quite common case when the reloaded components and/or the executed action depends on the data
        entered elsewhere on the page.
    </li>
</ul>


<p>Using the <b>lineStyle</b> and <b>fillPaint</b> attributes of the <u>&lt;o:chartSelection&gt;</u> tag it is possible
    to customize the selection highlighting displaying. The <b>lineStyle</b> attribute can be specified as a CSS-like
    line style, for example "3px solid red", or as a value binding expression that points to the property of type <tt>org.openfaces.component.chart.LineStyle</tt>.
</p>

<p>The <b>fillPaint</b> attribute can be specified as a simple color name, like "yellow" or with a value binding
    expression that points to the property of type <tt>java.awt.Paint</tt>.</p>

<h4><a name="Chart2.x-ClientsideEvents"></a>Client-side Events</h4>

<p>You can specify <b>onclick</b>, <b>onmouseover</b> and <b>onmouseout</b> client-side events for the plot areas for
    each chart type:<u>&lt;o:pieChartView&gt;</u>, <u>&lt;o:lineChartView&gt;</u> and <u>&lt;o:barChartView&gt;</u>.</p>

<h4><a name="Chart2.x-KnownIssues"></a>Known Issues</h4>

<ul class="alternate" type="square">
    <li>The <b><cite>Chart</cite></b> component does not work on Jetspeed-2 Enterprise Portal server.</li>
</ul>