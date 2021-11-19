<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#FoldingPanel2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#FoldingPanel2.x-DefiningtheContent">Defining the Content</a></li>
        <li><a href="#FoldingPanel2.x-CustomizingCaptionButtons">Customizing Caption Buttons</a></li>
        <li><a href="#FoldingPanel2.x-UsingDynamicLoading">Using Dynamic Loading</a></li>
        <li><a href="#FoldingPanel2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#FoldingPanel2.x-KeyboardSupport">Keyboard Support</a></li>
        <li><a href="#FoldingPanel2.x-SpecifyingUserEvents">Specifying User Events</a></li>
        <li><a href="#FoldingPanel2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <b><cite>FoldingPanel</cite></b> component is a container for other components that can be collapsed
    or expanded by the user. It consists of a bar displaying the caption, an expandable/collapsible
    container, and a toggle button. User is allowed to switch between the states by click on toggle button
    and/or click on caption.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/foldingPanel.png"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/foldingpanel/" class="external-link" rel="nofollow">Online
        Demo</a></p>


<h4><a name="FoldingPanel2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#FoldingPanel2.x-UsingDynamicLoading">Dynamic content loading (using Ajax)</a></li>
    <li><a href="#FoldingPanel2.x-DefiningtheContent">Customizable caption content</a> &amp; <a
            href="#FoldingPanel2.x-CustomizingCaptionButtons">toggle button</a></li>
    <li><a href="#FoldingPanel2.x-DefiningtheContent">Different folding directions</a></li>
    <li><a href="#FoldingPanel2.x-CustomizingStyles">Flexible styles customization</a></li>
    <li><a href="#FoldingPanel2.x-KeyboardSupport">Keyboard support</a></li>
</ul>


<h4><a name="FoldingPanel2.x-DefiningtheContent"></a>Defining the Content</h4>

<p>To add the <b><cite>FoldingPanel</cite></b> component to a page, use the <u>&lt;o:foldingPanel&gt;</u> tag. You can
    add any child components inside the <b><cite>FoldingPanel</cite></b> component to display them in the container. To
    specify the caption for the <b><cite>FoldingPanel</cite></b> component, use either the <b>caption</b> attribute to
    set caption text or the <b>"caption"</b> facet if you'd like to create a more complex caption content specified with
    components.</p>

<p>In the example below, the <b><cite>FoldingPanel</cite></b> component has a caption and the
    <b><cite>DropDownField</cite></b> component as its child component.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:foldingPanel caption=<span class="code-quote">"A panel <span
        class="code-keyword">for</span> color selection"</span>&gt;
  &lt;h:outputText value=<span class="code-quote">"Select color:"</span>/&gt;
  &lt;o:dropDownField&gt;
    &lt;o:dropDownItems value=<span class="code-quote">"#{ColorBean.items}"</span>/&gt;
  &lt;/o:dropDownField&gt;
&lt;/o:foldingPanel&gt;
</pre>
    </div>
</div>
<p>The state of the <b><cite>FoldingPanel</cite></b> component is specified by the boolean <b>expanded</b> attribute. By
    default, its value is set to <i>"true"</i>, which displays the <b><cite>FoldingPanel</cite></b> component in the
    expanded state, where all its child components are visible. In the collapsed state, only the caption of the
    <b><cite>FoldingPanel</cite></b> component is visible.</p>

<p>User can switch between the states of FoldingPanel by toggle button or/and by click on the caption area. By default,
    only toggle button switches FoldingPanel's state. To switch states by clicking on caption you can set <b>toggleOnCaptionClick</b>
    attribute to <i>"true"</i>.</p>

<p>By default, the <b><cite>FoldingPanel</cite></b> component expands downwards. However, you can specify different
    folding directions by using the <b>foldingDirection</b> attribute. It can take one of the following values:
    <i>"up"</i>, <i>"down"</i>, <i>"left"</i> or <i>"right"</i>. Currently, in case of left-hand and right-hand folding
    directions, the component displays only the toggle button to expand the container.</p>

<h4><a name="FoldingPanel2.x-CustomizingCaptionButtons"></a>Customizing Caption Buttons</h4>

<p>By default <tt>FoldingPanel</tt> component displays the toggle button on the right side of its caption, though a
    flexible way of customizing caption buttons is provided. Here are some of the scenarios that can be addressed:</p>
<ul class="alternate" type="square">
    <li>changing the appearance of the toggle button;</li>
    <li>specifying custom caption buttons near the toggle button;</li>
    <li>moving the caption button(s) to the left side of a caption.</li>
</ul>


<p>The basis for these customizations is the <u>&lt;o:captionArea&gt;</u> tag, which can be placed into the <u>&lt;o:foldingPanel&gt;</u>
    tag to customize the set of buttons displayed in the caption. This tag has an <b>alignment</b> attribute, which
    defines the caption side where the area should be placed. It can take two values: <i>"right"</i> (the default
    value), and <i>"left"</i>.</p>

<p>Adding the <u>&lt;o:captionArea&gt;</u> tag removes the default toggle button and allows you to customize the set of
    buttons by placing components inside of this tag. It is possible to place the following components into caption area
    tags:</p>
<ul class="alternate" type="square">
    <li><u>&lt;o:expansionToggleButton/&gt;</u> tag – displays the FoldingPanel's expansion toggle and allows
        customizing its appearance.
    </li>
    <li><u>&lt;o:captionButton/&gt;</u> tag – displays a custom caption button that can be configured according to
        user's needs.
    </li>
    <li>Any JSF component tags can also be placed into <u>&lt;o:captionArea&gt;</u>, which adds the flexibility of
        specifying virtually any controls in caption areas.
    </li>
</ul>


<p>Both <u>&lt;o:expansionToggleButton/&gt;</u> and <u>&lt;o:captionButton/&gt;</u> components support the following
    common attributes:</p>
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
            <td class="confluenceTd"> Define the style that is applied to the button when mouse cursor moves over it. If
                <b>toggleOnCaptionClick</b> is <i>"true" </i>this style is applied to the button when cursor also moves
                over caption area.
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

<p>In addition they have the following attributes of their own. For <u>&lt;o:expansionToggleButton/&gt;</u>:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute(s)</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>expandedImageUrl</b>, <b>expandedRolloverImageUrl</b>, <b>expandedPressedUrl</b>
            </td>
            <td class="confluenceTd"> Specify URLs for button's image when <tt>FoldingPanel</tt> is in expanded state:
                the general image, image that is shown when mouse hovers over the button, and image that is shown when
                mouse is pressed over the button but not released yet.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>collapsedImageUrl</b>, <b>collapsedRolloverImageUrl</b>,
                <b>collapsedPressedUrl</b></td>
            <td class="confluenceTd"> Specify URLs for button's image when <tt>FoldingPanel</tt> is in collapsed state:
                the general image, image that is shown when mouse hovers over the button, and image that is shown when
                mouse is pressed over the button but not released yet.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p>For <u>&lt;o:captionButton/&gt;</u> tag:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute(s)</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>action</b></td>
            <td class="confluenceTd"> Server action that should be executed when the button is pressed. Similar to the
                <b>action</b> attribute of the standard <u>&lt;h:commandButton&gt;</u> component.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>render</b></td>
            <td class="confluenceTd"> Specifies which component(s) should be reloaded with Ajax when the button is
                clicked. If the <b>action</b> attribute is also specified, then the action is also executed in the Ajax
                request instead of form submission. This attribute is similar to the <b>render</b> attribute of the
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>execute</b></td>
            <td class="confluenceTd"> This attribute is effective only when the <b>render</b> attribute is specified.
                The <b>execute</b> attribute allows specifying the set of components whose data should be submitted for
                processing to the server during the Ajax request. This attribute is similar to the <b>render</b>
                attribute of the <u>&lt;o:commandButton&gt;</u> tag (see the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/CommandButton-2.x">CommandButton</a>
                documentation for details).
            </td>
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

<p>Here's an example of moving the customized expansion toggle button to the left caption side and placing an additional
    caption button besides:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:foldingPanel caption=<span class="code-quote">"Caption"</span>&gt;
  &lt;o:captionArea alignment=<span class="code-quote">"left"</span>&gt;
    &lt;o:expansionToggleButton
        collapsedImageUrl=<span class="code-quote">"/custom_collapsed.png"</span>
        collapsedPressedImageUrl=<span class="code-quote">"/custom_collapsed_pressed.png"</span>
        collapsedRolloverImageUrl=<span class="code-quote">"/custom_collapsed_rollover.png"</span>
        expandedImageUrl=<span class="code-quote">"/custom_expanded.png"</span>
        expandedPressedImageUrl=<span class="code-quote">"/custom_expanded_pressed.png"</span>
        expandedRolloverImageUrl=<span class="code-quote">"/custom_expanded_rollover.png"</span>
        hint=<span class="code-quote">"Click here to fold/unfold the panel"</span>&gt;
    /&gt;
    &lt;o:captionButton action=<span class="code-quote">"#{BackingBean.customAction}"</span> imageUrl=<span
            class="code-quote">"customAction.gif"</span>/&gt;
  &lt;/o:captionArea&gt;
  ...
&lt;/o:foldingPanel&gt;
</pre>
    </div>
</div>
<p>You can also place more than one <u>&lt;o:captionArea&gt;</u> tags, which allows specifying custom areas on both
    caption sides.</p>

<h4><a name="FoldingPanel2.x-UsingDynamicLoading"></a>Using Dynamic Loading</h4>

<p>It is possible to control how the <b><cite>FoldingPanel</cite></b> component loads its child components from the
    server when it needs to be expanded. If the <b><cite>FoldingPanel</cite></b> component is loaded in the expanded
    state for the first time, it can be collapsed and expanded again on the client side without making any requests to
    the server. However, if it is initially loaded in the collapsed state, then a request to the server occurs when the
    user expands the <b><cite>FoldingPanel</cite></b> component. The <b>loadingMode</b> attribute specifies the way that
    <b><cite>FoldingPanel</cite></b>'s content is loaded in this case. This attribute can take the following values:</p>
<ul>
    <li><i>"client"</i> - makes <b><cite>FoldingPanel</cite></b>'s content to be preloaded when the page is loaded so
        that expanding the <b><cite>FoldingPanel</cite></b> shows the preloaded content without additional server
        requests.
    </li>
    <li><i>"ajaxLazy"</i> (default) - loads the embedded content from the server with Ajax request. Once loaded, it will
        be cached on the client and shown without additional server requests on further expansions.
    </li>
    <li><i>"ajaxAlways"</i> - loads the embedded content from the server with Ajax request. Unlike the <i>"ajaxLazy"</i>
        mode, this mode doesn't cache the loaded content and reloads the content each time the
        <b><cite>FoldingPanel</cite></b> is expanded.
    </li>
    <li><i>"server"</i> - the FoldingPanel component submits the page to re-render itself in the expanded state.</li>
</ul>


<h4><a name="FoldingPanel2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>You can customize a style for the entire <b><cite>FoldingPanel</cite></b> component, its caption and/or container by
    using the following attributes:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Part of component</th>
            <th class="confluenceTh"> Attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire component</td>
            <td class="confluenceTd"><b>style</b>/<b>styleClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Caption</td>
            <td class="confluenceTd"><b>captionStyle</b>/<b>captionClass</b>, <b>rolloverTogglableCaptionStyle</b>/<b>rolloverTogglableCaptionClass</b>
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"> Container</td>
            <td class="confluenceTd"><b>contentStyle</b>/<b>contentClass</b></td>
        </tr>
        </tbody>
    </table>
</div>

<p>To set an explicit height to the <b><cite>FoldingPanel</cite></b> component, split it into two parts and set the one
    part to the <b>captionStyle</b> attribute and the other to the <b>contentStyle</b> attribute or declare these parts
    in the <b>captionClass</b> and <b>contentClass</b> classes. Setting the height to the
    <b><cite>FoldingPanel</cite></b>'s <b>style</b> or <b>styleClass</b> attributes may have an unpleasant effect. The
    same rule is true for the width when the <b><cite>FoldingPanel</cite></b> component has the <i>"left"</i> or <i>"right"</i>
    folding direction. In this case, set the width only for the <b>contentStyle</b> or <b>contentClass</b> attributes.
</p>

<p>To set the <b>text-align</b> property for the caption of the <b><cite>FoldingPanel</cite></b> component, you should
    specify it in the <b>captionStyle</b> attribute. If you specify it in the <b>style</b> attribute, it will affect
    only the container. But if the container consists of another HTML <b><cite>&lt;table&gt;</cite></b> element, you
    should set text alignment in the <b>contentStyle</b> attribute instead. Text alignment will not work properly if it
    is declared in classes (<b>styleClass</b>, <b>captionClass</b>, <b>contentClass</b>).</p>

<p>If <b>toggleOnCaptionClick</b> attribute is set to <i>"true"</i>, then <b>rolloverTogglableCaptionClass</b> and <b>rolloverTogglableCaptionStyle</b>
    attributes are applied to caption when mouse cursor moves over it.</p>

<h4><a name="FoldingPanel2.x-KeyboardSupport"></a>Keyboard Support</h4>

<p>The expansion state of the <b><cite>FoldingPanel</cite></b> component can be controlled with keyboard when it has a
    keyboard focus with the +/- keys (to expand and collapse the <b><cite>FoldingPanel</cite></b> respectively), and the
    spacebar key (to toggle the expansion state). The <b><cite>FoldingPanel</cite></b> can be made non-focusable and
    thus not having keyboard control by assigning <i>false</i> to its <b>focusable</b> attribute. Note that disabling
    focusability affects only the <b><cite>FoldingPanel</cite></b> itself, but not its children, which retain their
    usual keyboard support in any case.</p>

<p>The <b><cite>FoldingPanel</cite></b> has the following attributes that allow customizing its look in the focused
    state:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusedStyle</b>/<b>focusedClass</b></td>
            <td class="confluenceTd"> A style for the entire <b><cite>FoldingPanel</cite></b> in the focused state.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusedCaptionStyle</b>/<b>focusedCaptionClass</b></td>
            <td class="confluenceTd"> A style for the <b><cite>FoldingPanel</cite></b>'s caption in the focused state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusedContentStyle</b>/<b>focusedContentClass</b></td>
            <td class="confluenceTd"> A style for the <b><cite>FoldingPanel</cite></b>'s content area in the focused
                state.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="FoldingPanel2.x-SpecifyingUserEvents"></a>Specifying User Events</h4>

<p>The <b><cite>FoldingPanel</cite></b> component supports the following standard client-side events: <b>onclick</b>,
    <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>,
    <b>onfocus</b>, <b>onblur</b>, <b>onkeydown</b>, <b>onkeyup</b>, <b>onkeypress</b>. In addition, the <b><cite>FoldingPanel</cite></b>
    provides one component-specific event called <b>onstatechange</b>. This event occurs when the
    <b><cite>FoldingPanel</cite></b>'s state is changed, i.e. when it is collapsed or expanded by the user.</p>

<h4><a name="FoldingPanel2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods are listed in the following table:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>expand()</tt></td>
            <td class="confluenceTd"> Expands the <b><cite>FoldingPanel</cite></b> component on which this method is
                invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>collapse()</tt></td>
            <td class="confluenceTd"> Collapses the <b><cite>FoldingPanel</cite></b> component on which this method is
                invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>isExpanded()</tt></td>
            <td class="confluenceTd"> Returns <i>true</i> if the <tt>FoldingPanel</tt> is expanded.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setExpanded(expanded)</tt></td>
            <td class="confluenceTd"> Sets expansion state of the <b><cite>FoldingPanel</cite></b> according to the
                boolean <tt>expanded</tt> parameter.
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