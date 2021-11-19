<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#HintLabel2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#HintLabel2.x-BasicConfiguration">Basic Configuration</a></li>
        <li><a href="#HintLabel2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#HintLabel2.x-ClientSideEvents">Client-Side Events</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <cite>HintLabel</cite> component is used to display a single-line text that may not fit in the
    allotted space, but when the user places mouse pointer over the truncated text, the full text is
    displayed in a tool-tip.</p>
<p>

    <br/>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/hintLabel.png"/>
    <br>
    <a href="http://www.openfaces.org/demo/hintlabel/" class="external-link" rel="nofollow">Online Demo</a>


<h4><a name="HintLabel2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#HintLabel2.x-timeout">Configurable display timeout</a></li>
    <li><a href="#HintLabel2.x-CustomizingStyles">Flexible style customization</a></li>
    <li><a href="#HintLabel2.x-ClientSideEvents">Standard client-side events</a></li>
</ul>


<h4><a name="HintLabel2.x-BasicConfiguration"></a>Basic Configuration</h4>

<p>To add the <cite>HintLabel</cite> component to a page, use the <u>&lt;o:hintLabel&gt;</u> tag.
    The <b>value</b> attribute of the <u>&lt;o:hintLabel&gt;</u> tag lets
    you specify the text for the component. By using the style-related attributes, you can set the width of the
    <cite>HintLabel</cite> component.</p>

<p>In the following example, only the text that fits in 100 pixels is displayed. If the user moves the mouse pointer
    over the <cite>HintLabel</cite> component, the full text will appear in the tooltip.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:hintLabel style=<span class="code-quote">"width: 100px"</span>
             value=<span class="code-quote">"#{ForumMessages.topic}"</span>/&gt;
</pre>
    </div>
</div>
<div class="panelMacro">
    <blockquote>
        <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif"/>
        The <cite>HintLabel</cite> text is rendered using a block HTML element and occupies 100% width by
        default. So in most cases you may omit explicit width specification, for example when inserting
        <cite>HintLabel</cite> inside of <cite>DataTable</cite>, and it will use the entire available width.
    </blockquote>
</div>
<p>By default, the tooltip shows the same text as set in the <b>value</b> attribute and
    displayed in the label. You can specify a different text for the tooltip by using the <b>hint</b> attribute. Note
    that if the <b>hint</b> attribute is
    specified, the tooltip is displayed when the mouse pointer is placed over the label, whether the text is as long
    as the label itself or not.</p>

<p>As seen from the following example, two different texts will be displayed when the <cite>HintLabel</cite>
    component is hovered by the mouse pointer and not.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:hintLabel style=<span class="code-quote">"width: 300px"</span>
             value="Jupiter is the fifth planet from
                    the Sun and by far the largest"
             hint="Jupiter is more than twice as massive
                    as all the other planets combined
                    (the mass of Jupiter is 318 times that of Earth)"/&gt;
</pre>
    </div>
</div>
<p><a name="HintLabel2.x-timeout"></a><br>
    By default, the tooltip appears after the mouse pointer hovers over the <cite>HintLabel</cite> component for 0.1
    second. To modify this time, set the <b>hintTimeout</b> attribute (in milliseconds) to a
    desired value. Please not that the <b>hintTimeout</b> attribute specifies the amount of
    time between when the mouse pointer is placed over the component and when the <cite>HintLabel</cite> component
    is actually displayed. The tooltip is displayed as long as the mouse pointer remains within the bounds of the
    <cite>HintLabel</cite> component.</p>

<p>In the following example, a <cite>HintLabel</cite> appears in 1 second after being pointed by the mouse pointer.
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:hintLabel style=<span class="code-quote">"width: 300px"</span>
             value="Jupiter is the fifth planet
                    from the Sun and by far the largest"
             hintTimeout = <span class="code-quote">"1000"</span> /&gt;
</pre>
    </div>
</div>

<h4><a name="HintLabel2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>You can define a style for the <cite>HintLabel</cite> component by using the <b>style</b>
    and <b>styleClass</b> attributes. By default, the tooltip inherits style properties defined
    for the <cite>HintLabel</cite> component and also adds the border and background. You can create a custom style
    for the tooltip by using the <b>hintStyle</b> and <b>hintClass</b>
    attributes.</p>

<h4><a name="HintLabel2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>HintLabel</cite> component supports a set of standard client-side events such as <b>onclick</b>,
    <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>,
    <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>.</p>
