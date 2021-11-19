<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#TabSet2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#TabSet2.x-SpecifyingtheTabs">Specifying the Tabs</a></li>
        <li><a href="#TabSet2.x-CustomizingtheAppearance">Customizing the Appearance</a></li>
        <li><a href="#TabSet2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#TabSet2.x-KeyboardSupport">Keyboard Support</a></li>
        <li><a href="#TabSet2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#TabSet2.x-ServerSideEventListeners">Server-Side Event Listeners</a></li>
        <li><a href="#TabSet2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <cite>TabSet</cite> is a component that displays a set of tabs that look like the ones used in the
    <cite>TabbedPane</cite> component. As opposed to <cite>TabbedPane</cite>, the <cite>TabSet</cite>
    component is not a container and doesn't display any data when the user switches the tab. Instead it
    just serves as a selector that can be used to introduce a content switching on pages where <cite>TabbedPane</cite>
    can't be used because of special layout or some other reason. The <cite>TabSet</cite> component provides
    means for configuring tabs, their content, placement and appearance.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/tabSet/1-main.gif"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/tabset/" class="external-link" rel="nofollow">Online Demo</a></p>


<h4><a name="TabSet2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#TabSet2.x-CustomizingtheAppearance">Customizable tabs placement</a></li>
    <li><a href="#TabSet2.x-SpecifyingtheTabs">Ability to embed JSF components into tabs</a></li>
    <li><a href="#TabSet2.x-CustomizingStyles">Flexible style customization</a></li>
    <li><a href="#TabSet2.x-KeyboardSupport">Keyboard support</a></li>
</ul>


<h4><a name="TabSet2.x-SpecifyingtheTabs"></a>Specifying the Tabs</h4>

<p>To add the <cite>TabSet</cite> component to a page, use the <u>&lt;o:tabSet&gt;</u> tag. There are two ways of
    specifying the tabs for the <cite>TabSet</cite> component:</p>
<ul>
    <li>To define a fixed set of tabs, use the <u>&lt;o:tabSetItem&gt;</u> tag for representing one tab. Child
        components of the <u>&lt;o:tabSetItem&gt;</u> tag are rendered as the tab contents.
    </li>
</ul>


<p>The following example shows a four-tab <cite>TabSet</cite> component:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabSet&gt;
  &lt;o:tabSetItem&gt;
    &lt;h:outputText value=<span class="code-quote">"Client"</span> /&gt;
  &lt;/o:tabSetItem&gt;
  &lt;o:tabSetItem&gt;
    &lt;h:outputText value=<span class="code-quote">"Server"</span> /&gt;
  &lt;/o:tabSetItem&gt;
  &lt;o:tabSetItem&gt;
    &lt;h:outputText value=<span class="code-quote">"Custom"</span> /&gt;
  &lt;/o:tabSetItem&gt;
  &lt;o:tabSetItem&gt;
    &lt;h:outputText value=<span class="code-quote">"Default"</span> /&gt;
  &lt;/o:tabSetItem&gt;
&lt;/o:tabSet&gt;
</pre>
    </div>
</div>
<ul>
    <li>To dynamically change the set of tabs, use the <u>&lt;o:tabSetItems&gt;</u> tag. The <b>value</b> attribute of
        the <u>&lt;o:tabSetItems&gt;</u> tag should be specified as a value-binding expression that references a list of
        items of one of the following types:
        <ul>
            <li><cite>TabSetItem</cite> component - Its children will be rendered as the tab content.</li>
            <li>JSF component - The component will be rendered as the tab content.</li>
            <li>Object - The tab content will be set to a string retrieved by the <tt>toString()</tt> method of the
                object.
            </li>
        </ul>
    </li>
</ul>


<p>The following example shows the tabs specified through binding:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabSet&gt;
  &lt;o:tabSetItems value=<span class="code-quote">"#{TabSetBean.items}"</span>/&gt;
&lt;/o:tabSet&gt;
</pre>
    </div>
</div>
<p>By using the <b>selectedIndex</b> integer attribute, you can set a currently selected tab. By default, it is
    <i>"0"</i>, which means that the first tab will be selected on page load. The <b>selectedIndex</b> attribute can be
    specified as a constant or a value-binding expression.</p>

<p>In the following example, the second tab is selected when the page is loaded.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabSet selectedIndex=<span class="code-quote">"1"</span>&gt;
</pre>
    </div>
</div>
<p>Note, that <cite>TabSet</cite> tabs are indexed regardless of the <b>rendered</b> attribute. It means that the <b>selectedIndex</b>
    attribute refers to the tabs specified in the <cite>TabSet</cite> component, not only visible tabs.</p>

<p>Given the fact that the <cite>TabSet</cite> extends the <cite>UIInput</cite> class, it has <b>value</b> attribute.
    This attribute should refer to the value of the selected tab. And the <cite>TabSetItem</cite> component has <b>itemValue</b>
    attribute which should refer to the object associated with this item.</p>

<p>Like the JSF <cite>UIInput</cite> component, the <cite>TabSet</cite> supports the standard <b>validator</b>, and <b>immediate</b>
    attributes. For more details about these attributes, see JavaServer Faces specification (section
    "EditableValueHolder").</p>

<h4><a name="TabSet2.x-CustomizingtheAppearance"></a>Customizing the Appearance</h4>

<p>By default, the tabs appear at the top of the <cite>TabSet</cite> component. To specify the position of the tabs
    relative to the components they switch, set the <b>placement</b> attribute to one of these values: <i>"top"</i>
    (default), <i>"left"</i>, <i>"bottom"</i> and <i>"right"</i>. Also, by setting the <b>alignment</b> attribute to <i>"topOrLeft"</i>
    (default) or <i>"bottomOrRight"</i>, you can define the alignment of the tabs. The interval between the tabs is
    defined in pixels by the <b>gapWidth</b> integer attribute. By default, it is set to <i>"2"</i>. The size of
    individual tabs depends on what is displayed in them. If necessary, you can set their size with appropriate styles
    (see the section <a href="#TabSet2.x-CustomizingStyles">Customizing Styles</a> below).<br>
    The following example shows a <cite>TabSet</cite> whose tabs are placed on the left and aligned to the bottom and
    are spaced 5 pixels apart.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabSet gapWidth=<span class="code-quote">"5"</span>
          placement=<span class="code-quote">"left"</span>
          alignment=<span class="code-quote">"bottomOrRight"</span>&gt;
  &lt;o:tabSetItems value=<span class="code-quote">"#{TabSetBean.items}"</span> /&gt;
&lt;/o:tabSet&gt;
</pre>
    </div>
</div>

<h4><a name="TabSet2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>The <cite>TabSet</cite> component provides a number of styles enabling you to customize the appearance of the entire
    component and its individual parts, both in the normal and rollover states. The following table lists all
    style-related attributes.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attributes</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>tabStyle</b> and <b>tabClass</b></td>
            <td class="confluenceTd"> A style applied to each tab of the <cite>TabSet</cite> component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverTabStyle</b> and <b>rolloverTabClass</b></td>
            <td class="confluenceTd"> A style applied to each <cite>TabSet</cite> tab in the rollover state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>selectedTabStyle</b> and <b>selectedTabClass</b></td>
            <td class="confluenceTd"> A style for a selected tab.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverSelectedTabStyle</b> and <b>rolloverSelectedTabClass</b></td>
            <td class="confluenceTd"> A style for a selected tab in the rollover state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>emptySpaceStyle</b> and <b>emptySpaceClass</b></td>
            <td class="confluenceTd"> A style applied to the spaces before, after, and between the tabs of the <cite>TabSet</cite>.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>frontBorderStyle</b></td>
            <td class="confluenceTd"> A border style for a selected tab and the <cite>TabSet</cite> component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>backBorderStyle</b></td>
            <td class="confluenceTd"> A border style for not selected tabs.</td>
        </tr>
        </tbody>
    </table>
</div>

<p><br class="atl-forced-newline"></p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    You should specify the <b>frontBorderStyle</b> and <b>backBorderStyle</b> attributes in the same way as
    the CSS border property but without the "border:" prefix.
</blockquote>

<p>For example,
    <br class="atl-forced-newline"></p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">frontBorderStyle=<span class="code-quote">"2px solid red"</span>
backBorderStyle=<span class="code-quote">"2px solid blue"</span>
</pre>
    </div>
</div>
<p><br class="atl-forced-newline">
    And here is the result:</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/tabSet/2-tabSetBorders.gif"
        style="border: 0px solid black"></span></p>

<h4><a name="TabSet2.x-KeyboardSupport"></a>Keyboard Support</h4>

<p>The user can switch the selected tab with the the Left/Right/Up/Down keys when the <cite>TabSet</cite> has the
    keyboard focus. The <cite>TabSet</cite> can be made non-focusable and thus not having keyboard control by assigning
    <i>false</i> to its <b>focusable</b> attribute. </p>

<p>The <cite>TabSet</cite> has the following attributes that allow customizing its look in the focused state:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>          Attribute           </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusedStyle</b>/<b>focusedClass</b></td>
            <td class="confluenceTd"> A style for the entire <cite>TabSet</cite> in the focused state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusedTabStyle</b>/<b>focusedTabClass</b></td>
            <td class="confluenceTd"> A style for the <cite>TabSet</cite>'s caption in the focused state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusAreaStyle</b>/<b>focusAreaClass</b></td>
            <td class="confluenceTd"> A style for the focus area inside of the focused tab. A focus area is an area
                inside a tab that contains tab text.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="TabSet2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>TabSet</cite> component supports a set of the standard client-side events that allow you to alter the
    behavior of the component. These are <b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>,
    <b>onmouseout</b>, <b>onmousemove</b>, <b>onchange</b> events.</p>

<h4><a name="TabSet2.x-ServerSideEventListeners"></a>Server-Side Event Listeners</h4>

<p>To enable you to handle tab selection change on the server side, the <cite>TabSet</cite> provides the <b>selectionChangeListener</b>
    attribute. This attribute is <tt>MethodBinding</tt> that must point to the method that accepts a <tt>org.openfaces.event.SelectionChangeEvent</tt>.
    <tt>SelectionChangeEvent</tt> extending <tt>javax.faces.event.FacesEvent</tt> and adds the <b>oldIndex</b> and <b>newIndex</b>
    properties to it. The specified method will be called during the Process Validations phase of the request processing
    lifecycle when tab selection in the <cite>TabSet</cite> is changed.</p>

<p>The following example shows the use of the <b>selectionChangeListener</b> attribute:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabSet selectionChangeListener=<span class="code-quote">"#{TSBean.selChanged}"</span> /&gt;
</pre>
    </div>
</div>
<p>You can also add a selection change listener (which is the implementation of <tt>org.openfaces.event.SelectionChangeListener</tt>
    interface) to the <cite>TabSet</cite> component by using the <u>&lt;o:selectionChangeListener&gt;</u> tag:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabSet&gt;
  &lt;o:selectionChangeListener
     type=<span class="code-quote">"my.MySelectionChangeListener"</span>/&gt;
&lt;/o:tabSet&gt;
</pre>
    </div>
</div>
<p>Given the fact that the <cite>TabSet</cite> is actually a <cite>UIInput</cite> component, it fires <tt>javax.faces.event.ValueChangeEvent</tt>
    just like the <cite>HTMLInputText</cite> component does. The <b>valueChangeListener</b> attribute should be used to
    handle a value change event on the server side in the same way as for the <cite>HTMLInputText</cite>. You can also
    add a value change listener to the component by using the <u>&lt;f:valueChangeListener&gt;</u> tag.</p>

<h4><a name="TabSet2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods of the <cite>TabSet</cite> component are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>       Method       </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getTabCount()</tt></td>
            <td class="confluenceTd"> Returns the number of tabs in the <cite>TabSet</cite> component on which this
                method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getSelectedIndex()</tt></td>
            <td class="confluenceTd"> Returns a zero-based index of a selected tab from the <cite>TabSet</cite>
                component on which this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setSelectedIndex(index)</tt></td>
            <td class="confluenceTd"> Sets a selected tab for the <cite>TabSet</cite> component on which this method is
                invoked. The <b>index</b> parameter is a zero-based index of a tab to be selected.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>focus()</tt></td>
            <td class="confluenceTd"> Gives the keyboard focus to the component on which this method is invoked.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>blur()</tt></td>
            <td class="confluenceTd"> Removes the keyboard focus from the component on which this method is invoked.
            </td>
        </tr>
        </tbody>
    </table>
</div>
</div>