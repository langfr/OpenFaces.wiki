<div class="wiki-content" style="margin-right:10px;">


<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#TagCloud2.x%28Incomplete%29-KeyFeatures">Key Features</a></li>
        <li><a href="#TagCloud2.x%28Incomplete%29-SpecifyingtheContent">Specifying the Content</a></li>
        <ul>
            <li><a href="#TagCloud2.x%28Incomplete%29-Ordering">Ordering</a></li>
            <li><a href="#TagCloud2.x%28Incomplete%29-AjaxandServerSideEventListeners">Ajax and Server-Side Event
                Listeners</a></li>
            <li><a href="#TagCloud2.x%28Incomplete%29-ClientSideEvents">Client-Side Events</a></li>
        </ul>
        <li><a href="#TagCloud2.x%28Incomplete%29-Appearance">Appearance</a></li>
        <ul>
            <li><a href="#TagCloud2.x%28Incomplete%29-Layouts">Layouts</a></li>
            <ul>
                <li><a href="#TagCloud2.x%28Incomplete%29-Spherelayout">Sphere layout</a></li>
            </ul>
            <li><a href="#TagCloud2.x%28Incomplete%29-CustomizingStyles">Customizing Styles</a></li>
        </ul>
    </ul>
</div>
<p>TOCEND</p>



<p>The <cite>TagCloud</cite> component is used to display cloud of tags in several layout types.</p>
<td class="confluenceTd" valign="top" width="40%">
<p>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/tagCloud.png"/>
    <br>
    <a href="http://www.openfaces.org/demo/tagcloud/" class="external-link" rel="nofollow">Online Demo</a>
</p>



<h4><a name="TagCloud2.x%28Incomplete%29-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#TagCloud2.x%28Incomplete%29-SpecifyingtheContent">Source of items</a></li>
    <li><a href="#TagCloud2.x%28Incomplete%29-SpecifyingtheContent">Properties of items</a></li>
    <li><a href="#TagCloud2.x%28Incomplete%29-Ordering">Ordering</a></li>
    <li><a href="#TagCloud2.x%28Incomplete%29-Appearance">Rendering with items' weight</a></li>
    <li><a href="#TagCloud2.x%28Incomplete%29-Layouts">Several types of layout</a></li>
    <li><a href="#TagCloud2.x%28Incomplete%29-CustomizingStyles">Styling</a></li>
</ul>


<h4><a name="TagCloud2.x%28Incomplete%29-SpecifyingtheContent"></a>Specifying the Content</h4>

<p>To add <cite>TagCloud</cite> component to the page, use the <u>&lt;o:tagCloud&gt;</u> tag. Then, set the source of
    items to required <b>items</b> attribute. As source of items you can use either a java collection or an array of
    objects of any type. Regardless of class which represents tag item, there are five properties of it, which you can
    set through the attributes:</p>
<ul>
    <li>The <b>itemKey</b> attribute specifies unique identifier of the item.</li>
    <li>The <b>itemText</b> attribute specifies item's text. In addition, you are able use a converter for this
        attribute: just set one to the <b>converter</b> attribute.
    </li>
    <li>The <b>itemWeight</b> attribute specifies weight of tag.</li>
    <li>The <b>itemTitle</b> is rendered to the <b>title</b> attribute of html hyperlink.</li>
    <li>The <b>itemUrl</b> should contain only EL expression that return an url string for each item. It will be
        rendered as href attribute of hyperlink.
    </li>
</ul>


<p>Also, you can get access to the current item by request-scope variable, defined in <b>var</b> attribute.</p>

<h5><a name="TagCloud2.x%28Incomplete%29-Ordering"></a>Ordering</h5>

<p>The <cite>TagCloud</cite> supports 5 different types of items ordering. Order in which items are displayed, is
    specified by <b>order</b> attribute. Available orders are given in the table below:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Values</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"alphabetically"</i></td>
            <td class="confluenceTd"> It's default order.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"original"</i></td>
            <td class="confluenceTd"> In this case, component makes no ordering and display items as they are in the
                source.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"random"</i></td>
            <td class="confluenceTd"> The TagCloud will show items randomly.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"weight"</i> and <i>"weightRevers"</i></td>
            <td class="confluenceTd"> The TagCloud will sort items by weight ascending and descending.</td>
        </tr>
        </tbody>
    </table>
</div>


<h5><a name="TagCloud2.x%28Incomplete%29-AjaxandServerSideEventListeners"></a>Ajax and Server-Side Event Listeners</h5>

<p>The TagCloud component allows you to trigger server-side actions with form submission or with Ajax (by click on tag
    item). Methods which will handle these actions should be specified in the <b>action</b> and/or <b>actionListener</b>
    attributes (to know the difference between these attributes, see the <cite><a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax+Framework+2.x"
                                                                                  title="Ajax Framework 2.x">Ajax
        Framework</a></cite> documentation page). Naturally, these methods have access to the selected tag item as shown
    in an example below.</p>

<p>You can turn on the Ajax mode and configure the TagCloud to reload the specified set of components instead of
    reloading the whole page by specifying its <b>render</b> attribute. This attribute is specified as a space-separated
    list of component Ids in the same way as the <b>render</b> attribute of the <cite><a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax+2.x"
                                                                                         title="Ajax 2.x">Ajax</a></cite>
    component. Specifying this attribute will also make action and/or actionListener specified for the component to be
    executed during the Ajax request as well. If the Ajax mode is turned on it doesn't submit data for form's components
    for processing on the server by default, so if you'd like to include some particular components into the Ajax
    request, for their data to be available during action execution or be saved through bindings, you can specify the
    <b>exeucte</b> attribute. Like the <b>render</b> attribute, this attribute is specified as a space-delimited list of
    component Ids in the same way as for the Ajax component.</p>

<p>Here is the simple example of described features:</p>


<pre>
&lt;h:form id=<span>"formID"</span>&gt;
    &lt;h:outputText value=<span>"#{ExampleBean.choosenTag}"</span>
                  id=<span>"choosenTagOutputText"</span>/&gt;
    &lt;o:tagCloud ... actionListener=<span>"#{ExampleBean.processAction}"</span>
                    render=<span>"choosenTagOutputText"</span> ... /&gt;
&lt;/h:form&gt;
</pre>


<pre><span>public</span> void processAction(AjaxActionEvent event) {
    TagCloud cloud = (TagCloud) event.getComponent();
    Map&lt;<span>String</span>, <span>Object</span>&gt; requestMap = FacesContext.getCurrentInstance()
                                   .getExternalContext().getRequestMap();
    <span>// Get the selected item
    </span>ExampleItemClass item = (ExampleItemClass) requestMap.get(cloud
                                                         .getVar());
    <span>// Set field that is defined as value of OutputText</span>
    <span>this</span>.choosenTag = items.toString();
}
</pre>



<h5><a name="TagCloud2.x%28Incomplete%29-ClientSideEvents"></a>Client-Side Events</h5>

<p>The <cite>TagCloud</cite> component supports a set of standard client-side events such as <b>onclick</b>, <b>ondblclick</b>,
    <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>,
    <b>oncontextmenu</b>. In addition, the <cite>TagCloud</cite> provides a component-specific <b>onitemclick</b> event
    which occurs when the user clicks on tag item.</p>

<h4><a name="TagCloud2.x%28Incomplete%29-Appearance"></a>Appearance</h4>

<p>By default, every tag item is rendered without its weight, however, you can customize this option with boolean <b>itemWeightVisible</b>
    attribute. Also, you can configure weight displaying format with the <b>itemWeightFormat</b> attribute, which
    accepts <u>java.text.DecimalFormat</u> String patterns.</p>

<h5><a name="TagCloud2.x%28Incomplete%29-Layouts"></a>Layouts</h5>

<p>The TagCloud component supports different layout types. Type of layout is specified by <b>layout</b> attribute that
    can take these values:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Values</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"rectangle"</i></td>
            <td class="confluenceTd"> In this case, cloud is rendered as rectangle of tag items. It's default layout.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"oval"</i></td>
            <td class="confluenceTd"> Cloud is rendered as oval.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"vertical"</i></td>
            <td class="confluenceTd"> Cloud is rendered as vertical stack of tag items.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"sphere"</i></td>
            <td class="confluenceTd"> Cloud is rendered as 3D sphere, where you can customize a couple of parameters.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h6><a name="TagCloud2.x%28Incomplete%29-Spherelayout"></a>Sphere layout</h6>

<p>Here are description of configurable properties of "sphere" layout.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>      Attributes       </pre></th>
            <th class="confluenceTh"> Descriptions</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rotationSpeed3D</b></td>
            <td class="confluenceTd"> Speed of sphere rotation degrees per second.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>shadowScale3D</b></td>
            <td class="confluenceTd"> Coefficient of the text shadowing for the farthest sphere point. Value should lie
                in the interval from 0 to 1. In case of 1, the farthest item will have the same color as background,
                otherwise, if it's 1 then shadowing will be turned off.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>stopRotationPeriod3D</b></td>
            <td class="confluenceTd"> Time in seconds between mouseout and rotation stop. Can be a fractional number.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h5><a name="TagCloud2.x%28Incomplete%29-CustomizingStyles"></a>Customizing Styles</h5>

<p>With the <cite>TagCloud</cite> component, you can define styles for the entire component as well as for individual
    tag items. The style-related attributes are given in the tables below.</p>

<p>Styles for the entire component:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attributes</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>style</b> and <b>styleClass</b></td>
            <td class="confluenceTd"> A style applied to the entire <cite>TagCloud</cite> component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverStyle</b> and <b>rolloverClass</b></td>
            <td class="confluenceTd"> A style applied to the <cite>TagCloud</cite> component in the rollover state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>minItemStyle</b></td>
            <td class="confluenceTd"> A style for the tag item with minimal weight.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>maxItemStyle</b></td>
            <td class="confluenceTd"> A style for the tag item with maximal weight.</td>
        </tr>
        </tbody>
    </table>
</div>


<p>All item-specific styles can be specified as a value-binding expression that uses variable specified in the "var"
    attribute. Here they are:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attributes</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>itemStyle</b> and <b>itemClass</b></td>
            <td class="confluenceTd"> A style applied to individual tag.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>itemRolloverStyle</b> and <b>itemRolloverClass</b></td>
            <td class="confluenceTd"> A style applied to individual tag in the rollover state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>itemTextStyle</b> and <b>itemTextClass</b></td>
            <td class="confluenceTd"> A style for the tag item when mouse is over.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>itemWeightStyle</b> and <b>itemWeightClass</b></td>
            <td class="confluenceTd"> A CSS style class for item weight.</td>
        </tr>
        </tbody>
    </table>
</div>
</div>