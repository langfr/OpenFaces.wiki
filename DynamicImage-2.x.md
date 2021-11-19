<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#DynamicImage2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#DynamicImage2.x-SpecifyingtheImage">Specifying the Image</a></li>
        <li><a href="#DynamicImage2.x-CustomizingtheAppearance">Customizing the Appearance</a></li>
        <li><a href="#DynamicImage2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#DynamicImage2.x-KnownIssues">Known Issues</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <b><cite>DynamicImage</cite></b> component provides the ability to display an image which is
    dynamically generated at run time, or which is not available as an application file but, for example, is
    retrieved from a database. There are two ways to specify the data model: specifying an image as a byte
    array or specifying it as an implementation of the <tt>java.awt.image.RenderedImage</tt> interface.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/dynamicImage.jpg"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/dynamicimage/" class="external-link" rel="nofollow">Online
        Demo</a></p>


<h4><a name="DynamicImage2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#DynamicImage2.x-SpecifyingtheImage">Various ways to specify image data</a></li>
    <li><a href="#DynamicImage2.x-CustomizingtheAppearance">Appearance and style customization</a></li>
</ul>


<h4><a name="DynamicImage2.x-SpecifyingtheImage"></a>Specifying the Image</h4>

<p>To add the <b><cite>DynamicImage</cite></b> component to a page, use the <u>&lt;o:dynamicImage&gt;</u> tag. The data
    of the image to be generated dynamically is defined by the model assigned through the <b>data</b> attribute of the
    <u>&lt;o:dynamicImage&gt;</u> tag. There are two ways to specify the data model:</p>
<ul>
    <li>Specify the image as a byte array. This way should be used if the image data encoded in one of the image file
        formats is already available. For example, this can be useful for displaying image files stored in the database.
        In this case, the <b>data</b> attribute should be set as a value-binding expression that references the byte
        array representing the image file.
    </li>
</ul>


<p>In the following example, the data model is defined as a byte array:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dynamicImage data=<span class="code-quote">"#{DynamicImageData.testImageData}"</span>/&gt;
</pre>
    </div>
</div>
<p>Note that the <b><cite>DynamicImage</cite></b> component does not specifically process the image data. It serves this
    data to the client's browser with the appropriate content type, so the the only restriction on the file type is that
    it should be supported by the client's browser.</p>
<ul>
    <li>Specify the data model as an implementation of the <tt>java.awt.image.RenderedImage</tt> interface. This way is
        most suitable for the cases where the image should be programmatically generated on the server side. Usually,
        you will need to use the <tt>java.awt.image.BufferedImage</tt> class as an implementation of the <tt>RenderedImage</tt>
        interface. The <b>data</b> attribute should be specified as a value-binding expression that references the value
        of the <tt>java.awt.image.RenderedImage</tt> type as shown in the example below.<br>
        Note that images specified this way are served encoded in PNG format.
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dynamicImage data=<span class="code-quote">"#{DynamicImageData.testImage}"</span>/&gt;
</pre>
            </div>
        </div>
        <p>Here is an example of how the <b>testImage</b> property of the <b><cite>DynamicImageData</cite></b> backing
            bean can be implemented:</p>

        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> RenderedImage getTestImage() {
    BufferedImage image = <span class="code-keyword">new</span> BufferedImage(50, 50, BufferedImage.TYPE_INT_RGB);
    image.getGraphics().drawLine(20, 20, 30, 30);
    image.getGraphics().drawLine(30, 20, 20, 30);
    <span class="code-keyword">return</span> image;
  }
</pre>
            </div>
        </div>
    </li>
</ul>


<h4><a name="DynamicImage2.x-CustomizingtheAppearance"></a>Customizing the Appearance</h4>

<p>You can specify the width and height of the <b><cite>DynamicImage</cite></b> component in pixels using the
    <b>width</b> and <b>height</b> integer attributes. The "alt" text that is shown if images are not loaded by the
    browser can be specified by the <b>alt</b> attribute.</p>

<p>The example below shows the use of the appearance-related attributes:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dynamicImage data=<span class="code-quote">"#{DynamicImageData.testData}"</span>
                width=<span class="code-quote">"100"</span>
                height=<span class="code-quote">"200"</span>
                alt=<span class="code-quote">"Test DynamicImage"</span>/&gt;
</pre>
    </div>
</div>
<p>You can also specify a style for the <b><cite>DynamicImage</cite></b> component by using the <b>style</b> and <b>styleClass</b>
    attributes.</p>

<h4><a name="DynamicImage2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <b><cite>DynamicImage</cite></b> component supports a set of standard client-side events such as <b>onclick</b>,
    <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>,
    <b>onkeydown</b>, <b>onkeyup</b>, <b>onkeypress</b>.</p>

<h4><a name="DynamicImage2.x-KnownIssues"></a>Known Issues</h4>

<ul class="alternate" type="square">
    <li>The <b><cite>DynamicImage</cite></b> component do not work on Jetspeed-2 Enterprise Portal server.</li>
</ul>