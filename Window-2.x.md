<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#Window2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#Window2.x-GeneralConfiguration">General Configuration</a></li>
        <li><a href="#Window2.x-ShowingaModalWindow">Showing a Modal Window</a></li>
        <li><a href="#Window2.x-CustomizingCaptionButtons">Customizing Caption Buttons</a></li>
        <li><a href="#Window2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <cite>Window</cite> component is a window-styled container for other JSF components that is displayed
    over the page content. The <cite>Window</cite> component has a caption and a content area, it can be
    dragged around on the page, and resized. Besides, it has the usual maximize/restore, minimize and close
    buttons in the caption.</p>

<p><span class="image-wrap" style="">
    <img
            src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/window.png"
            style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/window/" class="external-link" rel="nofollow">Online Demo</a></p>

<h4><a name="Window2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#Window2.x-GeneralConfiguration">Draggable</a></li>
    <li><a href="#Window2.x-GeneralConfiguration">Resizeable</a></li>
    <li><a href="#Window2.x-ShowingaModalWindow">Can be made modal</a></li>
    <li><a href="#Window2.x-CustomizingCaptionButtons">Built-in minimize, maximize, close functions</a></li>
    <li><a href="#Window2.x-CustomizingCaptionButtons">Support for custom caption buttons</a></li>
    <li><a href="#Window2.x-ClientSideAPI">Client-side API</a></li>
</ul>


<h4><a name="Window2.x-GeneralConfiguration"></a>General Configuration</h4>

<p>The <cite>Window</cite> component can be added by placing the <u>&lt;o:window&gt;</u> tag onto the page and placing
    the window content components inside of that tag. The window's caption can be specified using the <b>caption</b>
    attribute for text captions or the <b>"caption"</b> facet for more complex caption content. Window visibility can be
    configured in two ways:</p>
<ul class="alternate" type="square">
    <li>On the client-side, you can use <tt>show()</tt>/<tt>hide()</tt> and other functions (see the <a
            href="#Window2.x-ClientSideAPI">Client-Side API</a> section) to change window's visibility.
    </li>
    <li>On the server side you can use the <b>visible</b> boolean attribute that defines whether the window is visible
        when the page is laoded.
    </li>
</ul>


<p>In the following example clicking a button shows a simple window using the <tt>show()</tt> client-side function.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:form id=<span class="code-quote">"form"</span>&gt;
  &lt;input type=<span class="code-quote">"button"</span> value=<span class="code-quote">"Show Window"</span>
         onclick=<span class="code-quote">"O$('form:window').show();"</span>/&gt;
  &lt;o:window id=<span class="code-quote">"window"</span>&gt;
    &lt;f:facet name=<span class="code-quote">"caption"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Window Caption"</span>/&gt;
    &lt;/f:facet&gt;
  
    &lt;h:outputText value=<span class="code-quote">"Window Content"</span>/&gt;
  &lt;o:window&gt;
&lt;/h:form&gt;
</pre>
    </div>
</div>

<p>The window that is shown in this example displays a caption with the caption buttons on the right that allow
    minimizing, maximizing and closing the window. The look and set of buttons can be customized as can be seen in the
    <a href="#Window2.x-CustomizingCaptionButtons">Customizing Caption Buttons</a> section below.</p>

<p>The window's size and position can be customized with the <b>width</b>/<b>height</b> and <b>top</b>/<b>left</b>
    attributes respectively. By default, the window is displayed with a resizing capability, which means that the user
    can change window's size by dragging its edges and corners. The window can be made non-resizable by assigning <i>false</i>
    to its <b>resizable</b> attribute. The minimum window size during resizing is defined by the <b>minWidth</b> and <b>minHeight</b>
    attributes.</p>

<p>Analogously, there's the <b>draggable</b> attribute that can be used to make it impossible for the user to move the
    window. Note also that one more attribute is also applicable for draggable windows: specifying <i>true</i> in the
    <b>draggableByContent</b> attribute allows the window to be dragged not just by its caption but by the content area
    as well. It is possible to restrict the area where the window can be moved using the <b>containment</b> attribute.
</p>

<p>This attribute can take the following values:</p>
<ul class="alternate" type="square">
    <li><i>"document"</i> – doesn't allow to move the window across document's boundaries;</li>
    <li><i>"viewport"</i> – doesn't allow to move the window out of the current viewport (the currently visible portion
        of the document);
    </li>
    <li><i>"containingBlock"</i> – doesn't allow to move the window out of its containing block (the nearest parent node
        which has its <tt>position</tt> CSS property equal to <tt>"absolute"</tt>, <tt>"relative"</tt> or
        <tt>"fixed"</tt>;
    </li>
    <li><i>"#clientSideId"</i>, where the clientSideId part is an arbitrary client-side element id – doesn't allow to
        move the window out of the element with the specified id.
    </li>
</ul>


<p>The <b>containment</b> attribute can also be used to avoid displaying the window larger than the available space.
    This can be achieved using the <b>containmentRole</b> attribute, which can additionally be specified to define how
    the containment area defined by the <b>containment</b> attribute should be treated:</p>
<ul class="alternate" type="square">
    <li><i>"restrictMovement"</i> – this is the default value, which as described above just makes it impossible for the
        user to move the window out of the containment area;
    </li>
    <li><i>"restrictSize"</i> – contrary to the previous <i>"restrictMovement"</i> value, when this value is specified,
        the user will still be able to move the window out of the containment area, but, instead of this, when the
        window is shown, its size is checked, and if it is greater than the containment area then the window's size is
        reduced to be not larger than the containment area. Note that this attribute still does not affect the window's
        position, so if you require this functionality, it's useful to use the <tt>showCentered()</tt> client-side
        function which will ensure that the window will be shown inside of the containment area;<br>
        <i>"restrictMovementAndSize"</i> – combines the functionality of the two previous values, which means that the
        window is shown not bigger than the containment area, and the user is not allowed to move the window out of the
        containment area.
    </li>
</ul>


<h6><a name="Window2.x-Autosizing">Autosizing</a></h6><p>By default the size of the window does not depend on the content displayed therein. In particular, if the size of the
    content exceeds the size of the window then the window displays the scroll-bars to be able to scroll through the
    entire content. It is possible, however, to make the window adjust its size to the size of its content automatically
    by setting its <b>autosizing</b> attribute to the value of <i>"on"</i>. Note that if the window's dragging
    containment is specified using the <b>containment</b> attribute, then the automatically detected size is ensured not
    to exceed the size of the containment area. In some cases, such as when displaying long text paragraphs inside of a
    window, the content might not have its natural width (due to the fact that text can be wrapped at any point). In
    such cases, the window's width is detected as the width of its container – dragging containment, if specified, or a
    document. If the automatically-detected width is not acceptable, or if you'd like to avoid calculating width
    automatically, then you can specify the <b>width</b> attribute of <u>&lt;o:window&gt;</u> tag, which will "freeze"
    window's width, and only window's height will be detected automatically.</p>

<p>Note that when the autosizing feature is turned on, the window cannot be resized manually by the user, and the value
    of the <b>resizable</b> attribute is ignored.</p>

<p>The visible window can be automatically dismissed when the user clicks outside of the component. This behavior is
    turned off by default and you can enable it by setting the <b>hideOnOuterClick</b> attribute to <i>"true"</i>.</p>

<h4><a name="Window2.x-ShowingaModalWindow"></a>Showing a Modal Window</h4>

<p>You can specify the <cite>Window</cite> component to be shown in a modal state by setting its <b>modal</b> attribute
    to <i>"true"</i>. When this attribute is set this way and a window is shown (either using the client-side or
    server-side API) it is shown in the modal state, which means that all other components on the page are inaccessible
    until the window is closed. This behavior is often required for displaying modal dialogs in the application.</p>

<p>You can apply a style to the visible part of the page which is not covered by a modal window using the <b>modalLayerStyle</b>
    and <b>modalLayerClass</b> attributes. Note that this style is applied <em>only</em> if the <b>modal</b> attribute
    is set to <i>"true"</i>. The following example defines a modal window with its modal layer filled with gray color:
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:window modal=<span class="code-quote">"<span class="code-keyword">true</span>"</span> modalLayerStyle=<span
        class="code-quote">"background-color: silver;"</span> ...&gt;
  ...
&lt;/o:window&gt;
</pre>
    </div>
</div>

<p>By default, the modal <cite>Window</cite> can can be closed by pressing the Esc key. This behavior can be turned off
    by setting the <b>hideOnEsc</b> attribute to <i>false</i>.</p>

<h4><a name="Window2.x-CustomizingCaptionButtons"></a>Customizing Caption Buttons</h4>

<p>By default the <tt>Window</tt> component displays the close button on the right side of its caption, along with
    minimize/maximize buttons in case of a resizable window, though a flexible way of customizing caption buttons is
    provided. Here are some of the scenarios that can be addressed:</p>
<ul class="alternate" type="square">
    <li>changing the appearance of the standard minimize/maximize/close buttons;</li>
    <li>changing the order and set of the default caption buttons;</li>
    <li>specifying custom caption buttons near the default buttons;</li>
    <li>moving the caption button(s) to the left side of a caption.</li>
</ul>


<p>The basis for these customizations is the <u>&lt;o:captionArea&gt;</u> tag, which can be placed into the <u>&lt;o:window&gt;</u>
    tag to customize the set of buttons displayed in the caption. This tag has an <b>alignment</b> attribute, which
    defines the caption side where the area should be placed. It can take two values: <i>"right"</i> (the default
    value), and <i>"left"</i>.</p>

<p>Adding the <u>&lt;o:captionArea&gt;</u> tag removes the default minimize/maximize/close buttons and allows you to
    customize the set of buttons by placing components inside of this tag. It is possible to place the following
    components into caption area tags:</p>
<ul class="alternate" type="square">
    <li><u>&lt;o:maximizeWindowButton&gt;</u> tag – displays the window maximizing button and allows customizing its
        appearance.
    </li>
    <li><u>&lt;o:minimizeWindowButton&gt;</u> tag – displays the window minimizing button and allows customizing its
        appearance.
    </li>
    <li><u>&lt;o:closeWindowButton&gt;</u> tag – displays the close button and allows customizing its appearance.</li>
    <li><u>&lt;o:captionButton&gt;</u> tag – displays a custom caption button that can be configured according to user's
        needs.
    </li>
    <li>Any JSF component tags can also be placed into <u>&lt;o:captionArea&gt;</u>, which adds the flexibility of
        specifying virtually any controls in caption areas.
    </li>
</ul>


<p>All of the button tags listed above have the following common attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute(s)</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>style</b>, <b>styleClass</b></td>
            <td class="confluenceTd"> Define the general style applied to the button.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverStyle</b>, <b>rolloverClass</b></td>
            <td class="confluenceTd"> Define the style that is applied to the button when mouse cursor moves over it.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>,
                <b>onmouseout</b>, <b>onmousemove</b></td>
            <td class="confluenceTd"> The standard mouse events.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>hint</b></td>
            <td class="confluenceTd"> Specifies text for the tool tip that appears when mouse hovers over the button
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>In addition they have the following attributes of their own. </p>

<p>For <u>&lt;o:maximizeWindowButton&gt;</u>:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute(s)</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>maximizeImageUrl</b>, <b>maximizeRolloverImageUrl</b>, <b>maximizePressedUrl</b>
            </td>
            <td class="confluenceTd"> Specify URLs for button's image when a window is in normal state: the general
                image, image that is shown when mouse hovers over the button, and image that is shown when mouse is
                pressed over the button but not released yet.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>restoreImageUrl</b>, <b>restoreRolloverImageUrl</b>, <b>restorePressedUrl</b>
            </td>
            <td class="confluenceTd"> Specify URLs for button's image when a window is in maximized state: the general
                image, image that is shown when mouse hovers over the button, and image that is shown when mouse is
                pressed over the button but not released yet.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>For <u>&lt;o:minimizeWindowButton&gt;</u>:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute(s)</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>minimizeImageUrl</b>, <b>minimizeRolloverImageUrl</b>, <b>minimizePressedUrl</b>
            </td>
            <td class="confluenceTd"> Specify URLs for button's image when a window is in normal state: the general
                image, image that is shown when mouse hovers over the button, and image that is shown when mouse is
                pressed over the button but not released yet.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>restoreImageUrl</b>, <b>restoreRolloverImageUrl</b>, <b>restorePressedUrl</b>
            </td>
            <td class="confluenceTd"> Specify URLs for button's image when a window is in minimized state: the general
                image, image that is shown when mouse hovers over the button, and image that is shown when mouse is
                pressed over the button but not released yet.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>For <u>&lt;o:closeWindowButton&gt;</u> and <u>&lt;o:captionButton&gt;</u> tags:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute(s)</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>imageUrl</b>, <b>rolloverImageUrl</b>, <b>pressedUrl</b></td>
            <td class="confluenceTd"> Specify URLs for button's image: the general image, image that is shown when mouse
                hovers over the button, and image that is shown when mouse is pressed over the button but not released
                yet.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p>In addition to these attributes, the <u>&lt;o:captionButton&gt;</u> tag has the <b>action</b> attribute that
    specifies a server action that should be executed when the button is pressed, similar to the <b>action</b> attribute
    of the standard <u>&lt;h:commandButton&gt;</u> tag or the <u>&lt;o:commandButton&gt;</u> tag. In addition, like in
    the <u>&lt;o:commandButton&gt;</u> tag, it is possible to use built-in Ajax capabilities in the <u>&lt;o:captionButton&gt;</u>
    tag with the <b>render</b> and <b>execute</b> attributes (see the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/CommandButton+2.x"
                                                                         title="CommandButton 2.x">CommandButton</a>
    documentation for details on using these attributes.</p>

<p>Here's an example of specifying a window closing button with a custom image and a hint:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">  &lt;o:window ...&gt;
    &lt;o:captionArea&gt;
      &lt;o:minimizeWindowButton imageUrl=<span class="code-quote">"close.gif"</span> hint=<span class="code-quote">"Close"</span>/&gt;
      &lt;o:maximizeWindowButton imageUrl=<span class="code-quote">"close.gif"</span> hint=<span class="code-quote">"Close"</span>/&gt;
      &lt;o:closeWindowButton imageUrl=<span class="code-quote">"close.gif"</span> hint=<span
            class="code-quote">"Close"</span>/&gt;
    &lt;o:captionArea&gt;
    ...
  &lt;/o:window&gt;
</pre>
    </div>
</div>
<p>You can also place more than one <u>&lt;o:captionArea&gt;</u> tags, which allows specifying custom areas on both
    caption sides.</p>

<h4><a name="Window2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>     Method     </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>show()</tt></td>
            <td class="confluenceTd"> Makes the <cite>Window</cite> component visible according to the modality state
                configured by the tag's <b>modal</b> attribute.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>showAtXY(x, y)</tt></td>
            <td class="confluenceTd"> Shows the <cite>Window</cite> component at the specified absolute <b>x</b> and <b>y</b>
                coordinates.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>showCentered()</tt></td>
            <td class="confluenceTd"> Shows the <cite>Window</cite> component in the center of the browser window.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>hide()</tt></td>
            <td class="confluenceTd"> Hides the <cite>Window</cite> component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setLeft(x)</tt></td>
            <td class="confluenceTd"> Sets the <b>x</b> coordinate of the window's top-left corner.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setTop(y)</tt></td>
            <td class="confluenceTd"> Sets the <b>y</b> coordinate of the window's top-left corner.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>minimize()</tt></td>
            <td class="confluenceTd"> Minimizes the window, which means hiding the window content and retains just
                window's caption.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>maximize()</tt></td>
            <td class="confluenceTd"> Maximizes the window, which makes the window occupy the whole browser's window.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>restore()</tt></td>
            <td class="confluenceTd"> Restores original window size if the window is in minimized or maximized state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>isVisible()</tt></td>
            <td class="confluenceTd"> Returns <i>true</i> if the window is visible.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getLeft()</tt></td>
            <td class="confluenceTd"> Returns the <tt>x</tt> coordinate of the top-left corner of the window in pixels.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getTop()</tt></td>
            <td class="confluenceTd"> Returns the <tt>y</tt> coordinate of the top-left corner of the window in pixels.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>isMinimized()</tt></td>
            <td class="confluenceTd"> Returns <i>true</i> if the window is currently in minimized state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>isMaximized()</tt></td>
            <td class="confluenceTd"> Returns <i>true</i> if the window is currently in maximized state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>isNormal()</tt></td>
            <td class="confluenceTd"> Returns <i>true</i> if the window is currently in normal (not minimized or
                maximized) state.
            </td>
        </tr>
        </tbody>
    </table>
</div>
</div>