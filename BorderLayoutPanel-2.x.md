<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#BorderLayoutPanel2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#BorderLayoutPanel2.x-DefiningtheContent">Defining the Content</a></li>
        <ul>
            <li><a href="#BorderLayoutPanel2.x-PositioningSidePanels">Positioning Side Panels</a></li>
            <li><a href="#BorderLayoutPanel2.x-Resizing">Resizing</a></li>
        </ul>
        <li><a href="#BorderLayoutPanel2.x-SidePanelPlacementRules">SidePanel Placement Rules</a></li>
        <li><a href="#BorderLayoutPanel2.x-Nested%3F%3FBorderLayoutPanel%3F%3Fs">Nested <cite>BorderLayoutPanel</cite>s</a></li>
        <li><a href="#BorderLayoutPanel2.x-CustomizingtheAppearance">Customizing the Appearance</a></li>
        <li><a href="#BorderLayoutPanel2.x-ClientSideEvents">Client-Side Events</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <b><cite>BorderLayoutPanel</cite></b> component is a container used to layout groups of components by
                container's edges. The separators between component groups can either be fixed to introduce a static
                layout, or can be made draggable and/or collapsible to make a dynamic layout.</p><br>
<p><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/borderlayout.png"
                    style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/borderlayoutpanel/" class="external-link" rel="nofollow">Online Demo</a></p>


<h4><a name="BorderLayoutPanel2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li>Static border layout</li>
    <li>Side panel resizing</li>
    <li>Side panel collapsing</li>
    <li>Side panel captions</li>
    <li>Nesting BorderLayoutPanels for complex layouts</li>
</ul>


<h4><a name="BorderLayoutPanel2.x-DefiningtheContent"></a>Defining the Content</h4>

<p>The <u>&lt;o:borderLayoutPanel&gt;</u> tag can be used to add the <b><cite>BorderLayoutPanel</cite></b> component to
    a page. You can create a group of components aligned within a <b><cite>BorderLayoutPanel</cite></b> component using
    a <b><cite>SidePanel</cite></b>.</p>

<p><b><cite>SidePanel</cite></b> is a container that can be placed inside of <b><cite>BorderLayoutPanel</cite></b> to
    layout one or more components near one of <b><cite>BorderLayoutPanel's</cite></b> edges. The user can change
    <b><cite>SidePanel</cite></b>'s size by dragging its splitter if <b><cite>SidePanel</cite></b> is configured to be
    resizable (see the <a href="#BorderLayoutPanel2.x-Resizing">Resizing</a> section below). A <b><cite>SidePanel</cite></b>
    is created by placing the <u>&lt;o:sidePanel&gt;</u> tag inside of the <u>&lt;o:borderLayoutPanel&gt;</u> tag and
    specifying its <b>alignment</b> attribute to specify the <b><cite>BorderLayoutPanel</cite></b>'s edge where this
    panel should be placed. It is possible to place several <cite>SidePanel</cite>s with the same alignment, which will result
    placing these components side by side in the specified alignment area (see <a
            href="#BorderLayoutPanel2.x-SidePanelPlacementRules">SidePanel Placement Rules</a> section below).</p>

<p>You can also add any content to the area in the center of <b><cite>BorderLayoutPanel</cite></b> that is not occupied
    by any <cite>SidePanel</cite>s by adding child components right into the <u>&lt;o:borderLayputPanel&gt;</u> tag.</p>

<p>In the example below, the <b><cite>BorderLayoutPanel</cite></b> component is split into two parts by placing one
    <b><cite>SidePanel</cite></b> and specifying child components of <b><cite>BorderLayoutPanel</cite></b> component.
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:borderLayoutPanel&gt;

  &lt;o:sidePanel alignment=<span class="code-quote">"left"</span> size=<span class="code-quote">"50%"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"Left side content area"</span>/&gt;
  &lt;/o:sidePanel&gt;

  &lt;h:outputText value=<span class="code-quote">"Right side content area"</span>/&gt;

&lt;/o:borderLayoutPanel&gt;
</pre>
    </div>
</div>
<p>You can specify the caption of <b><cite>SidePanel</cite></b> component using by using the <b>caption</b> attribute
    for text caption or <b>"caption"</b> facet for more complex caption content.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:sidePanel caption=<span class="code-quote">"SidePanel caption"</span>&gt;

  &lt;h:outputText value=<span class="code-quote">"SidePanel content"</span>&gt;

&lt;/o:sidePanel&gt;
</pre>
    </div>
</div>

<h5><a name="BorderLayoutPanel2.x-PositioningSidePanels"></a>Positioning Side Panels</h5>

<p>The <u>&lt;o:sidePanel&gt;</u> tag has two special attributes: <b>alignment</b> and <b>size</b>.<br>
    The <b>alignment</b> attribute specifies an edge of <b><cite>BorderLayoutPanel</cite></b> to which this <b><cite>SidePanel</cite></b>
    should be aligned. It can take one of the following values: <i>"left"</i>, <i>"right"</i>, <i>"top"</i> or <i>"bottom"</i>.
    By default, it is set to <i>"left"</i>.<br>
    The <b>size</b> attribute specifies width of <b><cite>SidePanel</cite></b> when its <b>alignment</b> is
    <i>"left"</i> or <i>"right"</i> or height when its <b>alignment</b> is <i>"top"</i> or <i>"bottom"</i>. You can
    specify <b>size</b> attribute in any CSS units including percent values. The <b><cite>SidePanel</cite></b>'s size
    can also be limited using <b>minSize</b> or <b>maxSize</b> attributes, which is useful for resizable panels (see the
    <a href="#BorderLayoutPanel2.x-Resizing">Resizing</a> section below). By default, <b>size</b> is set to <i>"50%"</i>,
    <b>maxSize</b> is set to <i>"100%"</i> and <b>minSize</b> is equal to zero.</p>

<p>Here's an example of using these attributes:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:borderLayoutPanel&gt;

  &lt;o:sidePanel alignment=<span class="code-quote">"top"</span> size=<span
            class="code-quote">"150px"</span> minSize=<span class="code-quote">"300px"</span> maxSize=<span
            class="code-quote">"50%"</span>&gt;
   ...
  &lt;/o:sidePanel&gt;

&lt;/o:borderLayoutPanel&gt;
</pre>
    </div>
</div>

<h5><a name="BorderLayoutPanel2.x-Resizing"></a>Resizing</h5>

<p>Each <b><cite>SidePanel</cite></b> can optionally be configured to have resizing capability by dragging the panel's
    separator, and/or expanding/collapsing capability by clicking on the separator.</p>

<p>By default, resizing capability is turned on, so no additional actions are required if you intend to make a dynamic
    layout. Though if you're creating a static layout, you can disable the resizing capability by setting the <b><cite>SidePanel</cite></b>'s
    <b>resizable</b> attribute to <i>"false"</i>.<br>
    The expanding/collapsing capability is turned on by default as well. Though you can disable this feature by
    specifying the <b><cite>SidePanel</cite></b>'s <b>collapsible</b> attribute to <i>"false"</i>.</p>

<p>Here's an example of how to create "collapsible only" and "fixed size" <cite>SidePanel</cite>s:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:borderLayoutPanel&gt;

  &lt;o:sidePanel resizable=<span class="code-quote">"<span class="code-keyword">false</span>"</span>&gt;
    This is a collapsible, but non-resizable SidePanel
  &lt;/o:sidePanel&gt;

  &lt;o:sidePanel resizable=<span class="code-quote">"<span class="code-keyword">false</span>"</span> collapsible=<span
            class="code-quote">"<span class="code-keyword">false</span>"</span>&gt;
    This is a fixed size SidePanel
  &lt;/o:sidePanel&gt;
&lt;/o:borderLayoutPanel&gt;
</pre>
    </div>
</div>

<h4><a name="BorderLayoutPanel2.x-SidePanelPlacementRules"></a>SidePanel Placement Rules</h4>

<p>The <b><cite>BorderLayoutPanel</cite></b> is a container for <b><cite>SidePanel</cite></b> components, and here are
    the <b><cite>SidePanel</cite></b> placement rules:</p>
<ul>
    <li>Any <b><cite>BorderLayoutPanel</cite></b> can contain any number of <cite>SidePanel</cite>s.</li>
    <li><i>"top"</i> and <i>"bottom"</i> aligned <b><cite>SidePanel</cite></b> components have a priority over the <i>"left"</i>
        and <i>"right"</i> aligned ones, so they occupy 100% of <b><cite>BorderLayoutPanel</cite></b> inner width,
        whereas <i>"left"</i> or <i>"right"</i> aligned <b><cite>SidePanel</cite></b> components will occupy <b><cite>BorderLayoutPanel</cite></b>'s
        space that remained after placing the top and bottom-aligned areas.
    </li>
    <li>In a case when several <b><cite>SidePanel</cite></b> components with the same alignment were placed into the
        same <b><cite>BorderLayoutPanel</cite></b> the <b><cite>SidePanel</cite></b> that are declared earlier in the
        list of <b><cite>BorderLayoutPanel</cite></b> children will be placed closer to the appropriate edge of the
        <b><cite>BorderLayoutPanel</cite></b> component.
    </li>
</ul>


<h4><a name="BorderLayoutPanel2.x-Nested%3F%3FBorderLayoutPanel%3F%3Fs"></a>Nested <cite>BorderLayoutPanel</cite>s</h4>

<p>The <b><cite>BorderLayoutPanel</cite></b> component provides an ability to create quite common kind of layouts where
    components are aligned by container's edges, though in some cases this basic layout is not enough. An example is a
    typical layout of desktop mail reading applications, where a screen is separated onto three parts: the left area
    contains the list of mail folders, and the right area is vertically separated onto two areas, where the the top one
    lists e-mails in the current folder, and the bottom one displays the selected e-mail. These use cases can be
    addressed using the feature of nested <b><cite>BorderLayoutPanel</cite></b> components.</p>

<p>Here's an example demonstrating the E-mail reader layout described above:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:borderLayoutPanel&gt;

  &lt;o:sidePanel id=<span class="code-quote">"folderList"</span> alignment=<span class="code-quote">"left"</span> size=<span
            class="code-quote">"35%"</span>&gt;
    ...
  &lt;/o:sidePanel&gt;

  &lt;o:borderLayoutPanel&gt;
    &lt;o:sidePanel id=<span class="code-quote">"emilList"</span> alignment=<span class="code-quote">"top"</span>&gt;
      ...
    &lt;/o:sidePanel&gt;

    &lt;f:panelGroup id=<span class="code-quote">"emailPreview"</span>&gt;
      ...
    &lt;/f:panelGroup&gt;
  &lt;/o:borderLayoutPanel&gt;

&lt;/o:borderLayoutPanel&gt;
</pre>
    </div>
</div>
<p>This way you can place <u>&lt;o:borderLayoutPanel&gt;</u> tags inside of <b><cite>SidePane</cite></b>s to make an arbitrary
    hierarchy of <b><cite>BorderLayoutPanel</cite></b> components.</p>

<h4><a name="BorderLayoutPanel2.x-CustomizingtheAppearance"></a>Customizing the Appearance</h4>

<p>You can customize a style for any element of <b><cite>SidePanel</cite></b> or <b><cite>BorderLayoutPanel</cite></b>
    using the following attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"><b><cite>BorderLayoutPanel</cite></b> attributes</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>style</b> and <b>styleClass</b></td>
            <td class="confluenceTd"> A style used for theentire BorderLayoutPanel.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverStyle</b> and <b>rolloverClass</b></td>
            <td class="confluenceTd"> A style used for the entire <b><cite>BorderLayoutPanel</cite></b> in the rollover
                state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>contentStyle</b> and <b>contentClass</b></td>
            <td class="confluenceTd"> A style used for a content area – an area not occupied by the <cite>SidePanel</cite>s.</td>
        </tr>
        </tbody>
    </table>
</div>


<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"><b><cite>SidePanel</cite></b> Attributes</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>style</b> and <b>styleClass</b></td>
            <td class="confluenceTd"> A style used for the <b><cite>SidePanel</cite></b>.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverStyle</b> and <b>rolloverClass</b></td>
            <td class="confluenceTd"> A style used for a <b><cite>SidePanel</cite></b> in a rollover state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>splitterStyle</b> and <b>splitterClass</b></td>
            <td class="confluenceTd"> A style used for a <b><cite>SidePanel</cite></b>'s splitter.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>splitterRolloverStyle</b> and <b>splitterRolloverClass</b></td>
            <td class="confluenceTd"> A style used for a splitter in a rollover state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>captionStyle</b> and <b>captionClass</b></td>
            <td class="confluenceTd"> A style used for the <b><cite>SidePanel</cite></b>'s caption area.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>contentStyle</b> and <b>contentClass</b></td>
            <td class="confluenceTd"> A style used for the <b><cite>SidePanel</cite></b>'s content area.</td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="BorderLayoutPanel2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The both of <b><cite>SidePanel</cite></b> and <b><cite>BorderLayoutPanel</cite></b> components support the following
    standard client-side events: <b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>,
    <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>, <b>onkeydown</b>, <b>onkeyup</b>, <b>onkeypress</b>. In
    additional it provides follow component-specific events:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"><b><cite>BorderLayoutPanel</cite></b> Event</th>
            <th class="confluenceTh"> Discription</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>oncontentresize</b></td>
            <td class="confluenceTd"> Occurs when the <b><cite>BorderLayoutPanel</cite></b>'s content size is changed,
                i.e. when entire <b><cite>BorderLayoutPanel</cite></b> or one of its <b><cite>SidePanels</cite></b> is
                resized.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"><b><cite>SidePanel</cite></b> Event</th>
            <th class="confluenceTh"> Discription</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onresize</b></td>
            <td class="confluenceTd"> Occurs when the <b><cite>SidePanel</cite></b>'s splitter is dragging by user.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>oncollapse</b></td>
            <td class="confluenceTd"> Occurs when the <b><cite>SidePanel</cite></b> is collapsed.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onrestore</b></td>
            <td class="confluenceTd"> Occurs when the <b><cite>SidePanel</cite></b> is restored from a collapsed state.
            </td>
        </tr>
        </tbody>
    </table>
</div>