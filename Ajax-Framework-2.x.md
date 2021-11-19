<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#AjaxFramework2.x-Introduction">Introduction</a></li>
        <li><a href="#AjaxFramework2.x-The%7B%7BAjaxRequest%7D%7DClass">The <tt>AjaxRequest</tt> Class</a></li>
        <ul>
            <li><a href="#AjaxFramework2.x-LoadingDatawithAjax">Loading Data with Ajax</a></li>
            <li><a href="#AjaxFramework2.x-SpecifyingAdditionalComponentsforReloadingDuringAjaxRequest">Specifying
                Additional Components for Reloading During Ajax Request</a></li>
        </ul>
        <li><a href="#AjaxFramework2.x-ApplicationWideConfiguration">Application-Wide Configuration</a></li>
        <ul>
            <li><a href="#AjaxFramework2.x-SessionExpirationSettings">Session Expiration Settings</a></li>
            <li><a href="#AjaxFramework2.x-AjaxProgressMessageSettings">Ajax Progress Message Settings</a></li>
        </ul>
        <li><a href="#AjaxFramework2.x-PageWideConfiguration">Page-Wide Configuration</a></li>
        <ul>
            <li><a href="#AjaxFramework2.x-SessionExpirationSettings">Session Expiration Settings</a></li>
            <li><a href="#AjaxFramework2.x-AjaxProgressMessageSettings">Ajax Progress Message Settings</a></li>
            <li><a href="#AjaxFramework2.x-HandlingAjaxErrors">Handling Ajax Errors</a></li>
            <li><a href="#AjaxFramework2.x-AjaxRequestLifecycleEvents">Ajax Request Lifecycle Events</a></li>
        </ul>
        <li><a href="#AjaxFramework2.x-Limitations">Limitations</a></li>
    </ul>
</div>
<p>TOCEND</p>

<h4><a name="AjaxFramework2.x-Introduction"></a>Introduction</h4>

<p>OpenFaces library has a range of Ajax-powered features built-in into components themselves, and various means for
    introducing generic inter-component Ajax-based interactions. The generic Ajax support is provided by the appropriate
    attributes in the OpenFaces command components, such as <b>&lt;o:commandButton&gt;</b>, <b>&lt;o:commandLink&gt;</b>,
    <b>&lt;o:menuItem&gt;</b>, and <b>&lt;o:captionButton&gt;</b>. In addition to this, there's a generic mechanism
    provided by the <tt>Ajax</tt> component. This is a non-visual component that can be attached to any other JSF
    component to reload other components when some particular event occurs. Actually the <b><cite>Ajax</cite></b>
    component has a wider purpose than just reloading components which makes it possible to perform dynamic page updates
    to meet a wide range of scenarios that require Ajax page updates. Please see the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax-2.x">Ajax
        component</a> documentation page for the detailed information on its capabilities and usage instructions.</p>

<p>The OpenFaces components that have built-in Ajax features are configured to use Ajax by default. This is acceptable
    for the majority of cases, though it is sometimes needed to disable Ajax support for a particular component. This
    can be done on a per-component basis. Please refer to a documentation on respective components for instructions on
    disabling Ajax. When Ajax support is turned off, the page is submitted whenever data update is needed, instead of
    making an Ajax request.</p>

<p>OpenFaces also provides an ability to customize various aspects of Ajax processing such as Ajax progress message, the
    way of handling session expiration during Ajax requests, and receiving notifications of Ajax related events. The way
    of handling session expiration and customizing progress message can be configured for the <a
            href="#AjaxFramework2.x-ApplicationWideConfiguration">whole application</a> by using the application-scope
    parameters in web.xml file or on a page-wide level using the <b><cite><a
            href="#AjaxFramework2.x-PageWideConfiguration">AjaxSettings</a></cite></b> component.</p>
<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
Resources from the <u>&lt;f:loadBundle&gt;</u> tag cannot be used inside Ajax-enabled components. Use <u>&lt;o:loadBundle&gt;</u>
tag instead. See the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/LoadBundle-2.x">LoadBundle</a> documentation.
</blockquote>

<h4><a name="AjaxFramework2.x-The%7B%7BAjaxRequest%7D%7DClass"></a>The <tt>AjaxRequest</tt> Class</h4>

<p>As described in the subsections below, the <tt>AjaxRequest</tt> class gives a programmatic control over some aspects
    of Ajax requests. An instance of the <tt>AjaxRequest</tt> class corresponding to the current Ajax request can be
    received using the static <tt>AjaxRequest.getInstance()</tt> function. This function returns <i>null</i> if the
    current request is not an OpenFaces Ajax request.</p>

<h5><a name="AjaxFramework2.x-LoadingDatawithAjax"></a>Loading Data with Ajax</h5>

<p>Besides executing server actions and reloading components, the OpenFaces Ajax framework allows passing the
    application-specific data along with any Ajax request. The value that is returned to the client side along with the
    Ajax request is called the <tt>ajaxResult</tt> value. The application action handlers can use one of the following
    three approaches for specifying the <tt>ajaxResult</tt> value:</p>
<ul class="alternate" type="square">
    <li>It is possible to specify the <tt>ajaxResult</tt> property of the current <tt>AjaxRequest</tt> instance
        explicitly.
    </li>
    <li>When using the <tt>actionListener</tt> (or <tt>listener</tt>) attribute for declaring action handlers, it is
        possible to declare the <b><cite>Ajax</cite></b> action listener method with the <tt>AjaxActionEvent</tt>
        parameter (instead of the usual <tt><a
                href="http://download.oracle.com/docs/cd/E17802_01/j2ee/javaee/javaserverfaces/2.0/docs/api/index.html?javax/faces/event/ActionEvent.html"
                class="external-link" rel="nofollow">AjaxBehaviorEvent</a></tt> type which is also allowed when
        declaring Ajax action listener method), and specify the required value by invoking its <tt>setAjaxResult</tt>
        method.
    </li>
</ul>


<p>The <tt>ajaxResult</tt> value, can have one of the following types:</p>
<ul class="alternate" type="square">
    <li>any primitive type wrapper (<tt>java.lang.Integer</tt>, <tt>java.lang.Boolean</tt>, etc...);</li>
    <li><tt>java.lang.String</tt>;</li>
    <li>a collection or an array of any of the types listed here;</li>
    <li>a map with string keys and values of any of the types listed here.</li>
</ul>


<p>The <tt>ajaxResult</tt> value will be available in the <tt>ajaxResult</tt> property of the <tt>onajaxend</tt> event
    for the corresponding Ajax request. The primitive and string types will be represented with their JavaScript
    analogs, collections and arrays will be represented as JavaScript arrays, and maps will be represented with
    JavaScript objects, where each key/value pair will be represented with an appropriate object's field.</p>

<h5><a name="AjaxFramework2.x-SpecifyingAdditionalComponentsforReloadingDuringAjaxRequest"></a>Specifying Additional
    Components for Reloading During Ajax Request</h5>

<p>The list of components that should be reloaded during the Ajax request is usually specified with the <tt>render</tt>
    attriute of a component which triggers the Ajax request (e.g. in the <u>&lt;o:ajax&gt;</u>, or <u>&lt;o:commandButton&gt;</u>
    tag). Nevertheless it is also possible to add more reloaded components programmatically during the Ajax request
    itself. To do this, the Ajax event processing code should use one of the <tt>addReloadedComponent</tt> functions of
    the <tt>AjaxRequest</tt> class. This function receives either client Id of the reloaded component or the <tt>UIComponent</tt>
    reference. </p>

<p>This function must be invoked before the "render response" phase, for example on the "invoke application" phase where
    all application events are invoked by default, or earlier.</p>

<h4><a name="AjaxFramework2.x-ApplicationWideConfiguration"></a>Application-Wide Configuration</h4>

<p>You can configure the way of handling session expiration during Ajax request and configure <a
        href="#AjaxFramework2.x-ajaxProgressMessage">Ajax progress message</a> for the whole application by specifying
    the application-scope context parameters in web.xml file. These parameters can be overridden by the <b><cite>AjaxSettings</cite></b>
    component for the separate page.</p>

<h5><a name="AjaxFramework2.x-SessionExpirationSettings"></a>Session Expiration Settings</h5>

<p>To specify the way of how session expiration during Ajax request is handled you should use the <b>org.openfaces.ajax.sessionExpiration</b>
    application-scope context parameter in web.xml file. This property has two possible values:</p>
<ul>
    <li><i>"default"</i> (default). The confirmation that asks the user to reload the page appears when the current
        session is expired.
    </li>
    <li><i>"silent"</i>. The page is reloaded when the current session is expired.</li>
</ul>


<p>In order for the session expiration feature to work properly with MyFaces 1.2, add the following lines to the
    WEB-INF/web.xml file:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;context-param&gt;
    &lt;param-name&gt;org.apache.myfaces.ERROR_HANDLING&lt;/param-name&gt;
    &lt;param-value&gt;<span class="code-keyword">false</span>&lt;/param-value&gt;
&lt;/context-param&gt;
</pre>
    </div>
</div>

<h5><a name="AjaxFramework2.x-AjaxProgressMessageSettings"></a>Ajax Progress Message Settings</h5>

<p><a name="AjaxFramework2.x-ajaxProgressMessage"></a>When any Ajax request is in progress, the "Loading..." message
    appears in the upper-right corner of the screen. This message is displayed by default. You can configure this
    message for the whole application or for the particular page.</p>

<p>You can change the Ajax progress message for the whole application by specifying the
    <b>org.openfaces.ajaxMessageHTML</b> parameter in web.xml. This parameter should be specified as portion of HTML
    that will be shown in the upper-right corner on an Ajax request.</p>

<p>For example you can add the following code to web.xml:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;context-param&gt;
  &lt;param-name&gt;org.openfaces.ajaxMessageHTML&lt;/param-name&gt;
  &lt;param-value&gt;&lt;![CDATA[
    &lt;div style="background: white;
                font: Tahoma 15pt normal;
                border: 1px solid black;"&gt;
      &lt;img src=<span class="code-quote">"/testapp/images/progress.gif"</span>/&gt;
      Ajax request is currently in progress!
    &lt;/div&gt;
  ]]&gt;&lt;/param-value&gt;
&lt;/context-param&gt;
</pre>
    </div>
</div>

<h4><a name="AjaxFramework2.x-PageWideConfiguration"></a>Page-Wide Configuration</h4>

<p><a name="AjaxFramework2.x-ajaxSettingsComponent"></a></p>

<p>Configuration of all Ajax-related settings for the particular page can be done by placing the
    <b><cite>AjaxSettings</cite></b> component on the page. To add the <b><cite>AjaxSettings</cite></b> component to a
    page, use the <u>&lt;o:ajaxSetting&gt;</u> tag. There should be only one <u>&lt;o:ajaxSetting&gt;</u> tag on the
    page.</p>

<p>The <b><cite>AjaxSettings</cite></b> component overrides the <a
        href="#AjaxFramework2.x-ApplicationWideConfiguration">application-scope context parameters</a> for the
    particular page. You can specify two facets for the <u>&lt;o:ajaxSettings&gt;</u> tag:</p>
<ul>
    <li><b>"sessionExpiration"</b> is used for <a href="#AjaxFramework2.x-handlingSessionExpirationPage">handling
        session expiration</a> for the page.
    </li>
    <li><b>"progressMessage"</b> is used for specifying <a href="#AjaxFramework2.x-specifyingAjaxProgressMessagePage">Ajax
        progress message</a>.
    </li>
</ul>


<p>The <u>&lt;o:ajaxSettings&gt;</u> tag also has attributes to configure Ajax-related events. For more information
    please see the <a href="#AjaxFramework2.x-AjaxRequestLifecycleEvents">Ajax Request Lifecycle Events</a> section.</p>

<p><a name="AjaxFramework2.x-handlingSessionExpirationPage"></a></p>

<h5><a name="AjaxFramework2.x-SessionExpirationSettings"></a>Session Expiration Settings</h5>

<p>The way how session expiration during Ajax requests is handled can be configured using the <b>"sessionExpiration"</b>
    facet of the <u>&lt;o:ajaxSetting&gt;</u> tag. You can define use of the following tags in the <b>"sessionExpiration"</b>
    facet:</p>
<ul>
    <li><u>&lt;o:defaultSessionExpiration&gt;</u>. An attempt to perform an Ajax action on an expired session shows the
        confirmation dialog that asks the user either to reload the page with a new session. The confirmation itself can
        be customized by placing the <u>&lt;o:confirmation&gt;</u> tag into the <b>"confirmation"</b> facet of <u>&lt;o:defaultSessionExpiration&gt;</u>
        tag and specifying its appearance attributes appropriately.
    </li>
    <li><u>&lt;o:silentSessionExpiration&gt;</u>. The page is reloaded without a notice when an Ajax request on an
        expired session is made.
    </li>
</ul>


<p>The following example demonstrates the usage of the <b>"sessionExpiration"</b> facet. The page with this <b><cite>AjaxSettings</cite></b>
    tag is reloaded when the session is expired.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:ajaxSettings&gt;
  &lt;f:facet name=<span class="code-quote">"sessionExpiration"</span>&gt;
    &lt;o:silentSessionExpiration/&gt;
  &lt;/f:facet&gt;
&lt;/o:ajaxSettings&gt;
</pre>
    </div>
</div>
<p>You can also specify a JavaScript code that should be executed when the current session is expired. For more details
    please see the <a href="#AjaxFramework2.x-AjaxRequestLifecycleEvents">Ajax Request Lifecycle Events</a> section.</p>

<p>Please note that if the <b>onsessionexpired</b> event is specified together with <b>"sessionExpiration"</b> facet,
    first the JavaScript code specified in the <b>onsessionexpired</b> event is executed and then goes the logic
    specified by the <b>"sessionExpiration"</b> facet. However, if the JavaScript code specified for the <b>onsessionexpired</b>
    event returns <i>false</i>, the logic of <b><cite>DefaultSessionExpiration</cite></b> or <b><cite>SilentSessionExpiration</cite></b>
    components is not executed at all allowing the custom application code to handle session expiration in an
    application-specific way.</p>

<p><a name="AjaxFramework2.x-specifyingAjaxProgressMessagePage"></a></p>

<h5><a name="AjaxFramework2.x-AjaxProgressMessageSettings"></a>Ajax Progress Message Settings</h5>

<p>You can customize the <a href="#AjaxFramework2.x-ajaxProgressMessage">Ajax progress message</a> for a separate page
    by using the <u>&lt;o:defaultProgressMessage&gt;</u> tag. This tag should be declared in the
    <b>"progressMessage"</b> facet of the <u>&lt;o:ajaxSettings&gt;</u> tag.</p>

<p>This tag lets you can customize a text and an image, and a style for the progress message. The text can be customized
    using the <b>text</b> attribute of the <u>&lt;o:defaultProgressMessage&gt;</u> tag. The URL to the image file that
    is displayed besides the text can be specified using the <b>imageUrl</b> attribute. To apply styles for the progress
    message, use the <b>style</b> and <b>styleClass</b> attributes.<br>
    The progress message can be shown as semi-transparent using the <b>transparency</b> attribute that accepts a double
    value between <i>0</i> and <i>1</i>. The default value is <i>0</i>, which corresponds to the fully opaque display.
    It is also possible to make the transparency gradually gain its full strength in a specified number of milliseconds
    using the <b>transparencyTransitionPeriod</b> attribute, which is equal to <i>0</i> by default, which means that a
    message appears instantaneously.</p>

<p>You can customize the position of the Ajax progress message using the <b>horizontalAlignment</b> (accepts
    <i>"left"</i>, <i>"center"</i>, and <i>"right"</i> values), and the <b>verticalAlignment</b> (accepts <i>"top"</i>,
    <i>"center"</i>, and <i>"bottom"</i> values).</p>

<p>It is possible to shade contents of the browser window while Ajax request is in progress to prevent mouse operations
    with the document until the request finishes. This can be done by setting the <b>fillBackground</b> attribute to <i>true</i>.
    Style, transparency level and transparency transition period for the background layer of Ajax progress message can
    be customized with the <b>backgroundStyle</b>/<b>backgroundClass</b>, <b>backgroundTransparency</b>, and <b>backgroundTransparencyTransitionPeriod</b>
    attributes respectively.</p>

<p>Here is an example of using the <b><cite>DefaultProgressMessage</cite></b> component:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:ajaxSettings&gt;
  &lt;f:facet name=<span class="code-quote">"progressMessage"</span>&gt;
    &lt;o:defaultProgressMessage imageUrl=<span class="code-quote">"ajaxImage.png"</span> text=<span class="code-quote">"Custom loading message"</span>
                              style=<span class="code-quote">"color: green; border: 2px solid green;"</span>/&gt;
  &lt;/f:facet&gt;
&lt;/o:ajaxSettings&gt;
</pre>
    </div>
</div>

<h5><a name="AjaxFramework2.x-HandlingAjaxErrors"></a>Handling Ajax Errors</h5>

<p>When any error occurs while Ajax request is performed, a JavaScript alert message with information about the error
    appears by default. You can change this behavior by specifying the <b>onerror</b> attribute of the <b><cite>AjaxSettings</cite></b>
    component. This attribute specifies JavaScript code that should be executed when an error occurs while performing an
    Ajax request. If the JavaScript code specified on the <b>onerror</b> attribute returns <i>false</i>, the default
    error message alert is not displayed.</p>

<h5><a name="AjaxFramework2.x-AjaxRequestLifecycleEvents"></a>Ajax Request Lifecycle Events</h5>

<p>You can specify Ajax-related client-side events using the following attributes of the <u>&lt;o:ajaxSettings&gt;</u>
    tag:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onajaxstart</b></td>
            <td class="confluenceTd"> JavaScript code that should be executed when an Ajax request is started.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onajaxend</b></td>
            <td class="confluenceTd"> JavaScript code that should be executed when an Ajax request is completed.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onerror</b></td>
            <td class="confluenceTd"> JavaScript code that should be executed when an error occurs while performing an
                Ajax request.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onsessionexpired</b></td>
            <td class="confluenceTd"> JavaScript code that should be executed when an Ajax request is being made on an
                expired session.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="AjaxFramework2.x-Limitations"></a>Limitations</h4>

<p>Please be aware of the following limitations when using the Ajax-enabled components:</p>
<ul class="alternate" type="square">
    <li>Dynamic variables (such as xhtml template parameters or iterator/DataTable variable) cannot be used when
        declaring the action attribute, which is invoked with Ajax. You can work around this by using invoking the
        appropriate Ajax request with the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax-2.x#Ajax2.x-PureJavaScriptAPI">JavaScript Ajax
            API</a>, and passing the appropriate parameters using the <tt>params</tt> option like this: <tt>O$.ajax.request(this,
            event, {render: "form:component", listener: "MyBean.actionListener", params: {param1: "#{var1}", param2:
            "#{var2}"} });</tt></li>
    <li>You cannot reload a form with Ajax directly. To address this, just wrap form's content in any container tag,
        e.g. &lt;h:panelGroup&gt;, and reload that container by its id instead.
    </li>
</ul>