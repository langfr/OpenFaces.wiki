<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#LayeredPane2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#LayeredPane2.x-BasicInformation">Basic Information</a></li>
        <li><a href="#LayeredPane2.x-ClientSideSwitchingandLoadingModes">Client-Side Switching and Loading Modes</a>
        </li>
        <li><a href="#LayeredPane2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#LayeredPane2.x-ServerSideEventListeners">Server-Side Event Listeners</a></li>
        <li><a href="#LayeredPane2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <cite>LayeredPane</cite> component is a container which allows switching between different sets
    of displayed components. Each set of components, called a page, is declared within the <cite>LayeredPane</cite>
    component and it's possible to use both server-side and client-side API for selecting the currently
    displayed page. <cite>LayeredPane</cite> provides different page loading modes to allow quick
    client-side switching or Ajax-based page switching.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/layeredpane.jpg"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/layeredpane/" class="external-link" rel="nofollow">Online
        Demo</a></p>

<h4><a name="LayeredPane2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#LayeredPane2.x-ClientSideSwitchingandLoadingModes">Client side page switching with different
        loading modes</a></li>
    <li><a href="#LayeredPane2.x-BasicInformation">Declaring a static list of pages right within jsp/xhtml page</a>
    </li>
    <li><a href="#LayeredPane2.x-BasicInformation">Support for a dynamic list of pages constructed
        programmatically</a></li>
</ul>


<h4><a name="LayeredPane2.x-BasicInformation"></a>Basic Information</h4>

<p>The <cite>LayeredPane</cite> component can be declared using the <u>&lt;o:layeredPane&gt;</u> tag with list of
    child <u>&lt;o:subPanel&gt;</u> tags, where each <u>&lt;o:subPanel&gt;</u> specifies one page in the <cite>LayeredPane</cite>
    component. The <u>&lt;o:subPanel&gt;</u> tag should contain an arbitray set of components that will be displayed
    as the content for <cite>LayeredPane</cite> when this page is selected.</p>

<p>Here's a simple example where three pages are declared and a simple server-side page switching mechanism is
    provided:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:layeredPane id=<span class="code-quote">"layeredPane"</span> 
               selectedIndex=<span class="code-quote">"#{requestScope['pageIndex']}"</span>
               style=<span class="code-quote">"border: 1px solid black"</span>&gt;
  &lt;o:subPanel&gt;
    &lt;div&gt;Page 1 content.&lt;/div&gt;
    &lt;h:outputText value=<span class="code-quote">"Hello!"</span>/&gt;
  &lt;/o:subPanel&gt;
  &lt;o:subPanel&gt;
    &lt;div&gt;Page 2 content.&lt;/div&gt;
    &lt;o:graphicText value=<span class="code-quote">"Hi!"</span> direction=<span
            class="code-quote">"45"</span> style=<span class="code-quote">"font-size: 27px;"</span>/&gt;
  &lt;/o:subPanel&gt;
  &lt;o:subPanel&gt;
    &lt;div&gt;Page 3 content.&lt;/div&gt;
    &lt;h:inputTextarea/&gt;
  &lt;/o:subPanel&gt;
&lt;/o:layeredPane&gt;

&lt;o:spinner value=<span class="code-quote">"#{requestScope['pageIndex']}"</span> value=<span
            class="code-quote">"0"</span> minValue=<span class="code-quote">"0"</span> maxValue=<span
            class="code-quote">"2"</span>&gt;
  &lt;o:ajax event=<span class="code-quote">"change"</span> render=<span class="code-quote">"layeredPane"</span>/&gt;
&lt;/o:spinner&gt;
</pre>
    </div>
</div>

<p>As you can see from the example above, the currently displayed page is identified by the value of
    <b>selectedIndex</b>
    attribute, which should refer to the zero-based integer number. Like the standard <u>&lt;h:panelGroup&gt;</u>
    and <u>&lt;h:panelGrid&gt;</u> components, <u>&lt;o:layeredPane&gt;</u> doesn't have any visual decorations for
    the child compoenents though it's possible to apply the style for the container using the <b>style</b> and <b>styleClass</b>
    attributes, as well as the style applied when the mouse hovers over the container using the <b>rolloverStyle</b>
    and <b>rolloverClass</b> attributes.</p>

<p>It is also possible to specify the list of pages that is composed at run time. This can be achieved by adding the
    <u>&lt;o:subPanels&gt;</u> tag inside of the <u>&lt;o:layeredPane&gt;</u> tag. The <b>value</b> attribute of
    this tag must be a value binding expression that references a collection of <tt>org.openfaces.component.panel.SubPanel</tt>
    objects.</p>

<p>Here's an example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:layeredPane&gt;
  &lt;o:subPanels value=<span class="code-quote">"#{MyBean.dynamicPanels}"</span>/&gt;
&lt;/o:layeredPane&gt;
...

<span class="code-keyword">public</span> List&lt;SubPanel&gt; getDynamicPanels() {
  ...
}
</pre>
    </div>
</div>
<p>You can combine these two approaches by placing the <u>&lt;o:subPanel&gt;</u> and <u>&lt;o:subPanels&gt;</u> tags
    in any order you need.</p>

<p>Note that when referring to a page by index, e.g. with the <b>selectedIndex</b> attribute, the pages are indexed
    regardless of the value of their <b>rendered</b> attribute. In other words, the <b>selectedIndex</b> attribute
    refers to all of the tabs specified in the <cite>LayeredPane</cite> component, and not just visible tabs.</p>

<h4><a name="LayeredPane2.x-ClientSideSwitchingandLoadingModes"></a>Client-Side Switching and Loading Modes</h4>

<p>Besides the server-side page switching API with the <b>selectedIndex</b> attribute, there's the client-side API
    that works in combination with the customizible loading modes. The current page can be change using the
    client-side <tt>setSelectedIndex(index)</tt> <cite>SidePanel</cite>'s method. Invoking this method makes the
    specified page to be shown depending on the current loading mode.</p>

<p>The way the data in the <cite>LayeredPane</cite> component is loaded when invoking the
    <tt>setSelectedIndex(index)</tt>
    function depends on the <b>loadingMode</b> attribute, which can take one of the following values:</p>
<ul>
    <li><i>"client"</i> - The content of all pages is loaded to the client side on the initial page load. So when
        any <cite>LayeredPane</cite> page is selected, no content needs to be loaded from the server.
    </li>
    <li><i>"ajaxLazy"</i> (default) - The page content is retrieved from the server with Ajax request upon the first
        switch to the page. Once requested, the content is stored on the client and is shown without additional
        server requests.
    </li>
    <li><i>"ajaxAlways"</i> - The page content is retrieved from the server with Ajax request on every switch to the
        page.
    </li>
    <li><i>"server"</i> - Every time a when selecting a page, the whole browser's page is reloaded to show the
        <cite>LayeredPane</cite>'s page content.
    </li>
</ul>


<p>Below is a modification of the previous example which has with the <i>"client"</i> loading mode and uses the <tt>setSelectedIndex</tt>
    function, so when a page is selected it is shown immediately without any server requests.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:layeredPane id=<span class="code-quote">"layeredPane"</span> loadingMode=<span
        class="code-quote">"client"</span>
               style=<span class="code-quote">"border: 1px solid black"</span>&gt;
  &lt;o:subPanel&gt;
    &lt;div&gt;Page 1 content.&lt;/div&gt;
    &lt;h:outputText value=<span class="code-quote">"Hello!"</span>/&gt;
  &lt;/o:subPanel&gt;
  &lt;o:subPanel&gt;
    &lt;div&gt;Page 2 content.&lt;/div&gt;
    &lt;o:graphicText value=<span class="code-quote">"Hi!"</span> direction=<span
            class="code-quote">"45"</span> style=<span class="code-quote">"font-size: 27px;"</span>/&gt;
  &lt;/o:subPanel&gt;
  &lt;o:subPanel&gt;
    &lt;div&gt;Page 3 content.&lt;/div&gt;
    &lt;h:inputTextarea/&gt;
  &lt;/o:subPanel&gt;
&lt;/o:layeredPane&gt;

&lt;o:spinner value=<span class="code-quote">"0"</span> minValue=<span class="code-quote">"0"</span> maxValue=<span
            class="code-quote">"2"</span>
           onchange=<span class="code-quote">"O$('form:layeredPane').setSelectedIndex(<span
            class="code-keyword">this</span>.getValue());"</span>/&gt;
</pre>
    </div>
</div>

<p>Note that the <cite>LayeredPane</cite> includes the current page number when the form is submitted, so even with
    if a page was switched without any server requests with a <b>loadingMode</b> of <u>"client"</u> explicit page
    submission (or Ajax submission) will save the current page in the server-side <cite>SidePanel</cite> instance
    and if its <b>pageIndex</b> attribute is declared as binding that binding will be updated as well.</p>

<h4><a name="LayeredPane2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>LayeredPane</cite> component supports a set of standard client-side events such as <b>onclick</b>, <b>ondblclick</b>,
    <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>,
    <b>onkeydown</b>, <b>onkeyup</b>, <b>onkeypress</b>.</p>

<h4><a name="LayeredPane2.x-ServerSideEventListeners"></a>Server-Side Event Listeners</h4>

<p>To enable you to handle tab selection change on the server side, the <cite>LayeredPane</cite> component provides
    the <b>selectionChangeListener</b> attribute. This attribute is <tt>MethodBinding</tt> that must point to the
    method that accepts a <tt>org.openfaces.event.SelectionChangeEvent</tt>. <tt>SelectionChangeEvent</tt> extends
    <tt>javax.faces.event.FacesEvent</tt> and adds the <b>oldIndex</b> and <b>newIndex</b> properties to it. The
    specified method will be called during the Process Validations phase of the request processing lifecycle, when a
    selected tab in the <cite>LayeredPane</cite> is changed.</p>

<p>You can also add a selection change listener (which is the implementation of the <tt>org.openfaces.event.SelectionChangeListener</tt>
    interface) to the <cite>LayeredPane</cite> component by using the <u>&lt;o:selectionChangeListener&gt;</u> tag:
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:layeredPane ...&gt;
  ...
  &lt;o:selectionChangeListener type=<span class="code-quote">"my.MySelectionChangeListener"</span>/&gt;
&lt;/o:layeredPane&gt;
</pre>
    </div>
</div>
<p>There is also <b>immediate</b> attribute that is used to specify whether or not <tt>selectionChangeListener</tt>
    should be executed immediately (during the Apply Request Values phase of the request processing lifecycle
    instead of Process Validations phase).</p>

<h4><a name="LayeredPane2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods of the <cite>LayeredPane</cite> component are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><pre>getPageCount()</pre></td>
            <td class="confluenceTd"> Returns the number of pages in the <cite>LayeredPane</cite> component on which
                this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><pre>getSelectedIndex()</pre></td>
            <td class="confluenceTd"> Returns a zero-based index of a selected tab from the <cite>LayeredPane</cite>
                component on which this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><pre>setSelectedIndex(index)</pre></td>
            <td class="confluenceTd"> Sets the index of a selected tab for the <cite>LayeredPane</cite> component on
                which this method is invoked. The <b>index</b> parameter is a zero-based index of a tab to be
                selected.
            </td>
        </tr>
        </tbody>
    </table>
</div>
</div>