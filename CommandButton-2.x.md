<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#CommandButton2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#CommandButton2.x-GeneralInformation">General Information</a></li>
        <li><a href="#CommandButton2.x-SpecifyingComplexButtonContent">Specifying Complex Button Content</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p><br>This is an analog of the standard <u>&lt;h:commandButton&gt;</u> component extended with Ajax features
    making it possible to use Ajax request instead of form submission to execute an action and/or reload
    components. </p>
<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/commandbutton.png"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/commandbutton/" class="external-link" rel="nofollow">Online
        Demo</a></p>

<h4><a name="CommandButton2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li>All features of the standard CommandButton component</li>
    <li>Support for Ajax action execution</li>
    <li>Support for Ajax component submission/reloading</li>
    <li>Allows specifying type="button"</li>
    <li>Specifying complex content with child components</li>
</ul>


<h4><a name="CommandButton2.x-GeneralInformation"></a>General Information</h4>

<p>The <u>&lt;o:commandButton&gt;</u> component is API-compatible with the standard <u>&lt;h:commandButton&gt;</u>
    component and if no extended options are specified it behaves in the same way as its standard analog.</p>

<p>You can turn on the Ajax mode and configure the button to reload the specified set of components instead of
    reloading the whole page by specifying its <b>render</b> attribute. This attribute is specified as a
    space-separated list of component Ids in the same way as the <b>render</b> attribute of the <b><cite><a
            href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax-2.x">Ajax</a></cite></b> component. Specifying this attribute
    will also make <b>action</b> and/or <b>actionListener</b> specified for the button to be executed during the
    Ajax request as well. If the Ajax mode is turned on for the button it doesn't submit data for form's components
    for processing on the server by default, so if you'd like to include some particular components into the Ajax
    request, for their data to be available during action execution or be saved through bindings, you can specify
    the <b>execute</b> attribute. Like the <b>render</b> attribute, this attribute is specified as a space-delimited
    list of component Ids in the same way as for the <b><cite><a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax-2.x">Ajax</a></cite></b> component.
    Here's a simple example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"firstName"</span> value=<span class="code-quote">"#{MyBean.firstName}"</span>/&gt;
&lt;h:inputText id=<span class="code-quote">"lastName"</span> value=<span class="code-quote">"#{MyBean.lastName}"</span>/&gt;
&lt;o:commandButton value=<span class="code-quote">"Execute"</span>
        execute=<span class="code-quote">"firstName lastName"</span>
        action=<span class="code-quote">"#{MyBean.processName}"</span>
        render=<span class="code-quote">"fullName"</span>/&gt;
&lt;h:outputText id=<span class="code-quote">"fullName"</span> value=<span
            class="code-quote">"#{MyBean.fullName}"</span>/&gt;
</pre>
    </div>
</div>
<p>When in the Ajax mode, <b><cite>CommandButton</cite></b> provides the Ajax request lifecycle notifications
    through its <b>onajaxstart</b>, <b>onajaxend</b>, <b>onsuccess&nbsp;</b>and <b>onerror</b> events.</p>

<p>As opposed to the standard <u>&lt;h:commandButton&gt;</u> component, which resticts the values of its <b>type</b>
    attribute to <i>"submit"</i> and <i>"reset"</i>, the <u>&lt;o:commandButton&gt;</u> component allows specifying
    an additional <i>"button"</i> value which is one of the standard HTML button types and it allows turning off
    automatic form submission when the button is pressed.</p>

<h4><a name="CommandButton2.x-SpecifyingComplexButtonContent"></a>Specifying Complex Button Content</h4>

<p>You can specify the content displayed in the button in two ways:</p>
<ul class="alternate" type="square">
    <li>Using the <b>value</b> attribute, which displays the specified text value in the button like when using the
        standard <u>&lt;h:commandButton&gt;</u> component.
    </li>
    <li>Placing any components or HTML markup as child tags of the <u>&lt;o:commandButton&gt;</u> tag. Doing so you
        are not limited by the text-only button content provided by the <b>value</b> attribute and can display
        button's content of any complexity as required by application's design.
    </li>
</ul>


<p>When both the <b>value</b> attribute and child components are specified, the content specified with the child
    components is displayed.</p>

<p>Here's a simple example that demonstrates displaying an image besides the text in a button:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:commandButton action=<span class="code-quote">"#{MyBean.search}"</span> ...&gt;
  &lt;h:graphicImage url=<span class="code-quote">"searchIcon.gif"</span>/&gt;
  &lt;h:outputText value=<span class="code-quote">"Search"</span>/&gt;
&lt;/o:commandButton&gt;
</pre>
    </div>
</div>