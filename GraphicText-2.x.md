<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#GraphicText2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#GraphicText2.x-BasicConfiguration">Basic Configuration</a></li>
        <li><a href="#GraphicText2.x-TextRotation">Text Rotation</a></li>
        <li><a href="#GraphicText2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#GraphicText2.x-ClientSideEvents">Client-Side Events</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p><cite>GraphicText</cite></b> is a component that displays styled rotated text. It has API similar to the
    standard <u>&lt;h:outputText&gt;</u> component, though unlike the <u>&lt;h:outputText&gt;</u> component,
    the <cite>GraphicText</cite></b> component displays a text with an image generated on the server. This
    component can be useful for displaying vertical headers in a table having a lot of thin columns,
    vertical <tt>TabSet</tt> components, etc.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/GraphicText%202.x/graphicText.png"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/graphictext/" class="external-link" rel="nofollow">Online
        Demo</a></p>


<h4><a name="GraphicText2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#GraphicText2.x-TextRotation">Custom angle text rotation</a></li>
    <li><a href="#GraphicText2.x-CustomizingStyles">CSS-like font style definition</a></li>
</ul>


<h4><a name="GraphicText2.x-BasicConfiguration"></a>Basic Configuration</h4>

<p>To add the <cite>GraphicText</cite></b> component to the page, use the <u>&lt;o:graphicText&gt;</u> tag. The
    <b>value</b> attribute of the <u>&lt;o:graphicText&gt;</u> tag lets you specify the text for the component.</p>

<p>In the following example the <cite>GraphicText</cite></b> component with a <i>"GraphicText"</i> text is displayed.
</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:graphicText value=<span class="code-quote">"GraphicText"</span> /&gt;
</pre>
    </div>
</div>
<p>Like the <cite>UIOutputText</cite></b> component the <cite>GraphicText</cite></b> component supports the following
    attributes: <b>id</b>, <b>converter</b>, <b>rendered</b>, <b>value</b>, <b>lang</b>, <b>style</b>, <b>styleClass</b>,
    <b>title</b>, <b>binding</b>. In addition, there's a <b>textStlyle</b> attribute that specifies text-related style
    attributes those are used when generating an image. See the <a href="#GraphicText2.x-CustomizingStyles">Customizing
        Styles</a> section for details.</p>

<h4><a name="GraphicText2.x-TextRotation"></a>Text Rotation</h4>

<p>The user can rotate the text with the <cite>GraphicText</cite></b> to any angle. To use this feature, you should set
    the <b>direction</b> attribute. This attribute specifies rotation angle in degrees. The following example
    demonstrates the <i>"Example text"</i> text with an angle of 315 degrees.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:graphicText value=<span class="code-quote">"Example text"</span> direction=<span
        class="code-quote">"315"</span>/&gt;
</pre>
    </div>
</div>
<p>In addition, the <b>direction</b> attribute can get one of the following values:</p>
<ul>
    <li><i>leftToRight</i> (default)- equivalent to 0.</li>
    <li><i>rightToLeft</i> - equivalent to 180.</li>
    <li><i>topToBottom</i> - equivalent to 270.</li>
    <li><i>bottomToTop</i> - equivalent to 90.</li>
</ul>


<p>Here are the examples of the <cite>GraphicText</cite></b> rotation angles:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"><b>direction</b> attribute value</th>
            <th class="confluenceTh"> Result</th>
        </tr>
        <tr>
            <td class="confluenceTd"> leftToRight</td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/GraphicText%202.x/text0.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> rightToLeft</td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/GraphicText%202.x/text180.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> topToBottom</td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/GraphicText%202.x/text270.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> bottomToTop</td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/GraphicText%202.x/text90.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> 145 degrees</td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/GraphicText%202.x/text145.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> 225 degrees</td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/GraphicText%202.x/text225.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> 315 degrees</td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/GraphicText%202.x/text315.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="GraphicText2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>Like in any other component, you can define a style for the <cite>GraphicText</cite></b> component using the
    <b>style</b> attribute and <b>styleClass</b> attributes. Though it is important to note that there is some specifics
    related to the fact that <b><cite>GraphicText</cite></b> component actually displays text as an image. The
    <b>style</b> attribute and <b>styleClass</b> attributes do not affect the way how the image is generated and are
    applied to the image itself instead. In addition, there's a <b>textStyle</b> attribute that in turn specifies the
    way that an image is generated. So the <b>style</b> attribute and <b>styleClass</b> attributes can be used for
    specifying the general component styling parameters such as border, layout, etc. And the <b>textStyle</b> attribute
    can be used to change the way that the text itself should be styled, e.g. font and color attributes.</p>

<p>Below is a list of CSS properties can be specified in the <b>textStyle</b> property:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Name</th>
            <th class="confluenceTh"> Example</th>
            <th class="confluenceTh"> Default</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>font-family</b></td>
            <td class="confluenceTd"> Tahoma</td>
            <td class="confluenceTd"> Verdana</td>
            <td class="confluenceTd"> Font name.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>font-size</b></td>
            <td class="confluenceTd"> 15pt</td>
            <td class="confluenceTd"> 12px</td>
            <td class="confluenceTd"> Font size. Can be defined with <i>px</i> or <i>pt</i> units.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>color</b></td>
            <td class="confluenceTd"> #CC6600</td>
            <td class="confluenceTd"> black</td>
            <td class="confluenceTd"> The color used for the text.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>font-style</b></td>
            <td class="confluenceTd"> italic</td>
            <td class="confluenceTd"> normal</td>
            <td class="confluenceTd"> Font style. Can be set only to <i>normal</i> or <i>italic</i>.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>font-weight</b></td>
            <td class="confluenceTd"> bold</td>
            <td class="confluenceTd"> normal</td>
            <td class="confluenceTd"> Font weight. Can be set to <i>normal</i> or <i>bold</i>.</td>
        </tr>
        </tbody>
    </table>
</div>

<p>The <b><cite>GraphicText</cite></b>'s background is always transparent.</p>

<h4><a name="GraphicText2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <b><cite>GraphicText</cite></b> component supports a set of standard client-side events such as <b>onclick</b>,
    <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmousemove</b>, <b>onmouseout</b>, <b>onmouseup</b>.
</p>