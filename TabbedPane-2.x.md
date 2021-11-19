<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#TabbedPane2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#TabbedPane2.x-SpecifyingTabsContent">Specifying Tabs Content</a></li>
        <li><a href="#TabbedPane2.x-LoadingModes">Loading Modes</a></li>
        <li><a href="#TabbedPane2.x-CustomizingtheAppearance">Customizing the Appearance</a></li>
        <li><a href="#TabbedPane2.x-DisplayingaMirrorTabSet">Displaying a Mirror Tab Set</a></li>
        <li><a href="#TabbedPane2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#TabbedPane2.x-KeyboardSupport">Keyboard Support</a></li>
        <li><a href="#TabbedPane2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#TabbedPane2.x-ServerSideEventListeners">Server-Side Event Listeners</a></li>
        <li><a href="#TabbedPane2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <cite>TabbedPane</cite> component is a container that consists of several sub-containers called pages
    and allows the user to switch between these pages using a set of tabs. It provides flexibility in
    configuring the tabs and the page content within them and offers several ways for content loading. A
    variety of style options lets you customize the appearance of the entire TabbedPane component and its
    individual elements.</p>

<p><span class="image-wrap" style="">
                <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/tabbedPane/1-main.gif"
                     style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/tabbedpane/" class="external-link" rel="nofollow">Online Demo</a>
</p>

<h4><a name="TabbedPane2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#TabbedPane2.x-CustomizingtheAppearance">Customizable tabs placement</a></li>
    <li><a href="#TabbedPane2.x-LoadingModes">Customizable page loading mode</a></li>
    <li><a href="#TabbedPane2.x-DisplayingaMirrorTabSet">Displaying a mirror tab set</a></li>
    <li><a href="#TabbedPane2.x-SpecifyingTabsContent">Ability to embed JSF components into tabs</a></li>
    <li><a href="#TabbedPane2.x-CustomizingStyles">Flexible style customization</a></li>
    <li><a href="#TabbedPane2.x-KeyboardSupport">Keyboard support</a></li>
</ul>


<h4><a name="TabbedPane2.x-SpecifyingTabsContent"></a>Specifying Tabs Content</h4>

<p>To add the <cite>TabbedPane</cite> component to a page, use the <u>&lt;o:tabbedPane&gt;</u> tag. There are two ways
    to define the tabs and the page contents within them:</p>
<ul>
    <li>To create a fixed set of tabbed pages right on a JSF page, declare a set of <u>&lt;o:subPanel&gt;</u> tags,
        where each <u>&lt;o:subPanel&gt;</u> represents one tab and an appropriate content. The content displayed in the
        tab itself can be specified with the <b>caption</b> attribute of the <u>&lt;o:subPanel&gt;</u> tag to specify a
        text tab content, or the <b>"caption"</b> facet if you need to specify tab content that is more complex than
        just text. The components that define the page content should be specified as children of the <u>&lt;o:subPanel&gt;</u>
        tag.
    </li>
</ul>


<p>The following example shows a simple two-page <cite>TabbedPane</cite> component:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabbedPane&gt;
  &lt;o:subPanel caption=<span class="code-quote">"First tab"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"Some text on the first tab"</span> /&gt;
  &lt;/o:subPanel&gt;
  &lt;o:subPanel caption=<span class="code-quote">"Second tab"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"Some text on the second tab"</span>/&gt;
  &lt;/o:subPanel&gt;
&lt;/o:tabbedPane&gt;
</pre>
    </div>
</div>
<ul>
    <li>To specify the list of pages that needs to be calculated at run time according to application logic, use a child
        <u>&lt;o:subPanels&gt;</u> tag. The <b>value</b> attribute of this tag must be a value binding expression that
        references a collection of <tt>org.openfaces.component.panel.SubPanel</tt> objects.
    </li>
</ul>


<p>Here's an example of how you can do it:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabbedPane&gt;
  &lt;o:subPanels
          value=<span class="code-quote">"#{TabbedPaneBean.subPanels}"</span>/&gt;
&lt;/o:tabbedPane&gt;
</pre>
    </div>
</div>
<p>You can combine these two approaches by placing the <u>&lt;o:subPanel&gt;</u> and <u>&lt;o:subPanels&gt;</u> tags in
    any order you need.</p>

<p>By using the <b>selectedIndex</b> integer attribute of the <u>&lt;o:tabbedPane&gt;</u> tag, you can set a currently
    selected tab. By default, it is <i>"0"</i>, which means that the first tab will be selected on page load. The <b>selectedIndex</b>
    attribute can be specified as a constant or a value-binding expression.</p>

<p>In the example below, the third tab of the <cite>TabbedPane</cite> is selected when the page is loaded.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabbedPane selectedIndex=<span class="code-quote">"2"</span>&gt;
  &lt;o:subPanels
          value=<span class="code-quote">"#{TabbedPaneBean.subPanels}"</span>/&gt;
&lt;/o:tabbedPane&gt;
</pre>
    </div>
</div>
<p>Note that <cite>TabbbedPane</cite> tabs are indexed regardless of the <b>rendered</b> attribute. It means that the
    <b>selectedIndex</b> attribute refers to all of the tabs specified in the <cite>TabbedPane</cite> component, but not
    just visible tabs.</p>

<h4><a name="TabbedPane2.x-LoadingModes"></a>Loading Modes</h4>

<p>The way the data in the <cite>TabbedPane</cite> component is loaded depends on the <b>loadingMode</b> attribute,
    which can take one of the following values:</p>
<ul>
    <li><i>"client"</i> - The content of all tabs is loaded to the client side on the first page load. So when the user
        changes a tab, the corresponding page is not reloaded.
    </li>
    <li><i>"ajaxLazy"</i> (default) - The tab content is retrieved from the server with Ajax request on the first switch
        to the tab. Once requested, the content is stored on the client.
    </li>
    <li><i>"ajaxAlways"</i> - The tab content is retrieved from the server with Ajax request on each tab switch.</li>
    <li><i>"server"</i> - Every time a tab is switched, a corresponding tabbed page is reloaded with the appropriate tab
        content.
    </li>
</ul>


<p>The example below uses the <i>"client"</i> loading mode.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabbedPane loadingMode=<span class="code-quote">"client"</span>&gt;
  &lt;o:subPanels
          value=<span class="code-quote">"#{TabbedPaneBean.subPanels}"</span>/&gt;
&lt;/o:tabbedPane&gt;
</pre>
    </div>
</div>

<h4><a name="TabbedPane2.x-CustomizingtheAppearance"></a>Customizing the Appearance</h4>

<p>By default, the tabs appear at the top of the <cite>TabbedPane</cite>, but they can be displayed on any of the four
    sides of the component. To specify the placement of tabs, set the <b>tabPlacement</b> attribute to one of the
    following values: <i>"top"</i> (default), <i>"left"</i>, <i>"bottom"</i> or <i>"right"</i>. Also, by setting the <b>tabAlignment</b>
    attribute to <i>"topOrLeft"</i> (default) or <i>"bottomOrRight"</i>, you specify along which edge the tabs will be
    aligned. For example, you can place the tabs on the left side of the <cite>TabbedPane</cite> and align them along
    the bottom of the component.</p>

<p>The interval between the tabs is defined in pixels by the <b>tabGapWidth</b> attribute. By default, it is set to <i>"2"</i>.
    The size of the tabs depends on what is displayed in them. By default, the <cite>TabbedPane</cite> component is
    adjusted to accommodate the content of a currently selected page.</p>

<p>The following example shows a fixed-sized <cite>TabbedPane</cite> with the tabs located on the left and aligned to
    the bottom of the component, and spaced at 5 pixels apart.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabbedPane tabGapWidth=<span class="code-quote">"5"</span>
              tabPlacement=<span class="code-quote">"left"</span>
              tabAlignment=<span class="code-quote">"bottomOrRight"</span>&gt;
  &lt;o:subPanels value=<span class="code-quote">"#{TabbedPaneBean.subPanels}"</span>/&gt;
&lt;/o:tabbedPane&gt;
</pre>
    </div>
</div>

<h4><a name="TabbedPane2.x-DisplayingaMirrorTabSet"></a>Displaying a Mirror Tab Set</h4>

<p>By default, the <cite>TabbedPane</cite> component displays a single tab set in customizable place. However, you can
    configure the <cite>TabbedPane</cite> so that it will display a second one, symmetrically to the primary one.</p>

<p>This feature can be activated by setting the <b>mirrorTabSetVisible</b> attribute to <i>"true"</i>.</p>

<p>If the primary tab set is set to be displayed by the <cite>TabbedPane</cite>'s top edge, then the second one is
    displayed by the bottom edge, and, similarly, if it's displayed on the left, then the second one is on the right.
    All of the appearance options for the second tab set are the same as for the first one. Naturally, switching the
    page in any of the tabs updates both tab sets.</p>

<h4><a name="TabbedPane2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>With the <cite>TabbedPane</cite> component, you can define styles for the entire component as well as it individual
    parts in the normal and rollover states. The style-related attributes are given in the table below.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attributes</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>style</b> and <b>styleClass</b></td>
            <td class="confluenceTd"> A style applied to the entire <cite>TabbedPane</cite> component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverStyle</b> and <b>rolloverClass</b></td>
            <td class="confluenceTd"> A style applied to the <cite>TabbedPane</cite> component in the rollover state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>tabStyle</b> and <b>tabClass</b></td>
            <td class="confluenceTd"> A style applied to each individual tab.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverTabStyle</b> and <b>rolloverTabClass</b></td>
            <td class="confluenceTd"> A style applied to each individual tab in the rollover state.</td>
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
            <td class="confluenceTd"><b>tabEmptySpaceStyle</b> and <b>tabEmptySpaceClass</b></td>
            <td class="confluenceTd"> A style applied to the spaces before, after, and between the tabs.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>containerStyle</b> and <b>containerClass</b></td>
            <td class="confluenceTd"> A style for the <cite>TabbedPane</cite> pages.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverContainerStyle</b> and <b>rolloverContainerClass</b></td>
            <td class="confluenceTd"> A style for the <cite>TabbedPane</cite> pages in the rollover state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>frontBorderStyle</b></td>
            <td class="confluenceTd"> A border style for the <cite>TabbedPane</cite> component and a selected tab.</td>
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


<p><br class="atl-forced-newline">
    For example:
    <br class="atl-forced-newline"></p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">frontBorderStyle=<span class="code-quote">"2px solid red"</span>
backBorderStyle=<span class="code-quote">"2px solid blue"</span>
</pre>
    </div>
</div>
<p><br class="atl-forced-newline">
    And here is the result:<br>
    <span class="image-wrap" style=""><img
            src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/tabbedPane/2-tabbedPaneBorders.gif"
            style="border: 0px solid black"></span></p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    The TabbedPane container ignores the <b>width</b> and <b>height</b> CSS styles. It always expands to 100%.
</blockquote>

<h4><a name="TabbedPane2.x-KeyboardSupport"></a>Keyboard Support</h4>

<p>The user can switch the selected tab with the Left/Right/Up/Down keys when the <cite>TabbedPane</cite> has the
    keyboard focus. The <cite>TabbedPane</cite> can be made non-focusable and thus not having keyboard control by
    assigning <i>false</i> to its <b>focusable</b> attribute. Note that disabling focusability affects only the <cite>TabbedPane</cite>
    itself, but not its children, which retain their usual keyboard support in any case.</p>

<p>The <cite>TabbedPane</cite> has the following attributes that allow customizing its look in the focused state:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>           Attribute           </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusedStyle</b>/<b>focusedClass</b></td>
            <td class="confluenceTd"> A style for the entire <cite>TabbedPane</cite> in the focused state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusedTabStyle</b>/<b>focusedTabClass</b></td>
            <td class="confluenceTd"> A style for the <cite>TabbedPane</cite>'s caption in the focused state.</td>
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


<h4><a name="TabbedPane2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>TabbedPane</cite> component supports a set of standard client-side events such as <b>onclick</b>, <b>ondblclick</b>,
    <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>, <b>onkeydown</b>,
    <b>onkeyup</b>, <b>onkeypress</b>. In addition, the <cite>TabbedPane</cite> provides a component-specific <b>onselectionchange</b>
    event which occurs when the user selects a tab.</p>

<h4><a name="TabbedPane2.x-ServerSideEventListeners"></a>Server-Side Event Listeners</h4>

<p>To enable you to handle tab selection change on the server side, the <cite>TabbedPane</cite> component provides the
    <b>selectionChangeListener</b> attribute. This attribute is <tt>MethodBinding</tt> that must point to the method
    that accepts a <tt>org.openfaces.event.SelectionChangeEvent</tt>. <tt>SelectionChangeEvent</tt> extends <tt>javax.faces.event.FacesEvent</tt>
    and adds the <b>oldIndex</b> and <b>newIndex</b> properties to it. The specified method will be called during the
    Process Validations phase of the request processing lifecycle, when a selected tab in the <cite>TabbedPane</cite> is
    changed.</p>

<p>The following example shows the use of the <b>selectionChangeListener</b> attribute:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabbedPane selectionChangeListener=<span
        class="code-quote">"#{TPBean.selectionChanged}"</span>&gt;
  &lt;o:subPanels value=<span class="code-quote">"#{TPBean.subPanels}"</span>/&gt;
&lt;/o:tabbedPane&gt;
</pre>
    </div>
</div>
<p>You can also add a selection change listener (which is the implementation of the <tt>org.openfaces.event.SelectionChangeListener</tt>
    interface) to the <cite>TabbedPane</cite> component by using the <u>&lt;o:selectionChangeListener&gt;</u> tag:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:tabbedPane&gt;
  &lt;o:subPanels value=<span class="code-quote">"#{TPBean.subPanels}"</span>/&gt;
  &lt;o:selectionChangeListener
     type=<span class="code-quote">"my.MySelectionChangeListener"</span>/&gt;
&lt;/o:tabbedPane&gt;
</pre>
    </div>
</div>
<p>There is also <b>immediate</b> attribute that is used to specify whether or not <tt>selectionChangeListener</tt>
    should be executed immediately (during the Apply Request Values phase of the request processing lifecycle instead of
    Process Validations phase).</p>

<h4><a name="TabbedPane2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods of the <cite>TabbedPane</cite> component are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>     Method     </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getPageCount()</tt></td>
            <td class="confluenceTd"> Returns the number of pages in the <cite>TabbedPane</cite> component on which this
                method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getSelectedIndex()</tt></td>
            <td class="confluenceTd"> Returns a zero-based index of a selected tab from the <cite>TabbedPane</cite>
                component on which this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setSelectedIndex(index)</tt></td>
            <td class="confluenceTd"> Sets the index of a selected tab for the <cite>TabbedPane</cite> component on
                which this method is invoked. The <b>index</b> parameter is a zero-based index of a tab to be selected.
            </td>
        </tr>
        </tbody>
    </table>
</div>
</div>