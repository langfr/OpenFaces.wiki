<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#CommandLink2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#CommandLink2.x-GeneralInformation">General Information</a></li>
        <li><a href="#CommandLink2.x-KnownIssues">Known Issues</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p><br>This is an analog of the standard <u>&lt;h:commandLink&gt;</u> component extended with Ajax features making
    it possible to use Ajax request instead of form submission to execute an action and/or reload components.
</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/commandlink.png"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/commandlink/" class="external-link" rel="nofollow">Online
        Demo</a></p>

<h4><a name="CommandLink2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li>All features of the standard CommandLink component</li>
    <li>Support for Ajax action execution</li>
    <li>Support for Ajax component submission/reloading</li>
</ul>


<h4><a name="CommandLink2.x-GeneralInformation"></a>General Information</h4>

<p>The <u>&lt;o:commandLink&gt;</u> component is API-compatible with the standard <u>&lt;h:commandLink&gt;</u> component
    and if no extended options are specified it behaves in the same way as its standard analog.</p>

<p>You can turn on the Ajax mode and configure the link to reload the specified set of components instead of reloading
    the whole page by specifying its <b>render</b> attribute. This attribute is specified as a space-separated list of
    component Ids in the same way as the <b>render</b> attribute of the <b><cite><a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax-2.x">Ajax</a></cite></b>
    component. Specifying this attribute will also make <b>action</b> and/or <b>actionListener</b> specified for the
    link to be executed during the Ajax request as well. If the Ajax mode is turned on for the link it doesn't submit
    data for form's components for processing on the server by default, so if you'd like to include some particular
    components into the Ajax request, for their data to be available during action execution or be saved through
    bindings, you can specify the <b>execute</b> attribute. Like the <b>render</b> attribute, this attribute is
    specified as a space-delimited list of component Ids in the same way as for the <b><cite><a
            href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax-2.x">Ajax</a></cite></b> component. Here's a simple example:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"firstName"</span> value=<span class="code-quote">"#{MyBean.firstName}"</span>/&gt;
&lt;h:inputText id=<span class="code-quote">"lastName"</span> value=<span class="code-quote">"#{MyBean.lastName}"</span>/&gt;
&lt;o:commandLink value=<span class="code-quote">"Execute"</span>
        execute=<span class="code-quote">"firstName lastName"</span>
        action=<span class="code-quote">"#{MyBean.processName}"</span>
        render=<span class="code-quote">"fullName"</span>/&gt;
&lt;h:outputText id=<span class="code-quote">"fullName"</span> value=<span
            class="code-quote">"#{MyBean.fullName}"</span>/&gt;
</pre>
    </div>
</div>
<p>When in the Ajax mode, <b><cite>CommandLink</cite></b> provides the Ajax request lifecycle notifications through its
    <b>onajaxstart</b>, <b>onajaxend</b>, and <b>onerror</b> events.</p>

<h4><a name="CommandLink2.x-KnownIssues"></a>Known Issues</h4>

<ul class="alternate" type="square">
    <li>The <u>&lt;f:param&gt;</u> tags placed into the <u>&lt;o:commandLink&gt;</u> tag are ignored currently.</li>
</ul>
