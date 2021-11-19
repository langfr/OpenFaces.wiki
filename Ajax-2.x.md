<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#Ajax2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#Ajax2.x-AttachingtoaComponent">Attaching to a Component</a></li>
        <li><a href="#Ajax2.x-InvokingServerActionDuringanAjaxRequest">Invoking Server Action During an Ajax Request</a>
        </li>
        <li><a href="#Ajax2.x-ControllingPhaseofActionExecution">Controlling Phase of Action Execution</a></li>
        <li><a href="#Ajax2.x-SubmittingComponentsData">Submitting Components Data</a></li>
        <li><a href="#Ajax2.x-AvoidingFrequentRequests">Avoiding Frequent Requests</a></li>
        <li><a href="#Ajax2.x-AttachingtoAnyComponentSpecificEvents">Attaching to Any Component-Specific Events</a></li>
        <li><a href="#Ajax2.x-AjaxStateEvents">Ajax State Events</a></li>
        <li><a href="#Ajax2.x-LoadingDatawithAjax">Loading Data with Ajax</a></li>
        <li><a href="#Ajax2.x-StandaloneMode">Standalone Mode</a></li>
        <li><a href="#Ajax2.x-PureJavaScriptAPI">Pure JavaScript API</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p><b><cite>Ajax</cite></b> component is a non-visual component that makes it possible to submit and reload any JSF components
    with Ajax and perform server actions without reloading the whole page.</p>


<h4><a name="Ajax2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#Ajax2.x-AttachingtoaComponent">Reloading components with Ajax</a></li>
    <li><a href="#Ajax2.x-InvokingServerActionDuringanAjaxRequest">Invoking server action during an Ajax request</a>
    </li>
    <li><a href="#Ajax2.x-LoadingDatawithAjax">Loading data from the server during an Ajax request</a></li>
    <li><a href="#Ajax2.x-SubmittingComponentsData">Controlling submitted data</a></li>
    <li><a href="#Ajax2.x-AvoidingFrequentRequests">Avoiding frequent requests</a></li>
    <li><a href="#Ajax2.x-AjaxStateEvents">Ajax state events</a></li>
    <li><a href="#Ajax2.x-StandaloneMode">Standalone mode</a></li>
    <li><a href="#Ajax2.x-PureJavaScriptAPI">Pure JavaScript API</a></li>
</ul>


<h4><a name="Ajax2.x-AttachingtoaComponent"></a>Attaching to a Component</h4>

<p>The common use-case for implementing interactive Ajax features is when there's a component on a page that triggers
    some action that requires an Ajax call to the server. For this purpose, the <b><cite>Ajax</cite></b> component has a
    feature of attaching it to the "invoker" component, or a component that initiates the Ajax action. For example it is
    possible to attach the <b><cite>Ajax</cite></b> component to a button component, and even more, it is possible to attach to
    arbitrary HTML tags that are not JSF components.</p>

<p>There are two ways of attaching to a component:</p>
<ul class="alternate" type="square">
    <li>It can be placed right into the invoker component's tag. This way is simpler for most cases when you need to
        attach to a JSF component. Here's an example:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText&gt;
  &lt;o:ajax event=<span class="code-quote">"keypress"</span> render=<span class="code-quote">"ajaxOutput"</span>/&gt;
&lt;/h:inputText&gt;
</pre>
            </div>
        </div>
    </li>
    <li>You can place a component anywhere and specify its <b>for</b> attribute that refers to a
        component that <b><cite>Ajax</cite></b> component should be attached to. This way can be used to attach not just to a
        JSF component as in the previous point, but to an arbitrary HTML element by its client identifier, see below.
        Here's an example of attaching to a <i>"click"</i> event of the HTML <u>&lt;button&gt;</u>
        tag:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;button id=<span class="code-quote">"editData"</span>&gt;Test&lt;/button&gt;
&lt;o:ajax <span class="code-keyword">for</span>=<span class="code-quote">":editData"</span> render=<span
            class="code-quote">"ajaxOutput"</span>/&gt;
</pre>
            </div>
        </div>
    </li>
</ul>


<p>In both cases you can use the <b>event</b> attribute to specify the attached component's event
    that will determine when <b><cite>Ajax</cite></b> request should be executed. The default value for this attribute is <i>"click"</i>,
    which means that <b><cite>Ajax</cite></b> request will be initiated when a user
    clicks on the attached component. Note that the event string should be without the <tt>"on"</tt> prefix, for example
    you should use <i>"dblclick"</i> instead of <i>"ondblclick"</i>.</p>

<p>The <b>render</b> attribute should specify ids for all components that should be reloaded during
    the Ajax request. A value expression should evaluate to a <tt>Iterable</tt> of <tt>String</tt>, if a literal is
    specified the identifiers must be space delimited.</p>

<p>The <b>for</b> attribute mentioned in the second point should be assigned with the <b>id</b> of a JSF component or
    <b>id</b> of any HTML element, whose event
    should be listened to:</p>
<ul>
    <li>The first way of specifying this attribute is for referencing JSF components and it is similar to the way of
        specifying the <b>for</b> attribute of the standard <u>&lt;h:outputLabel&gt;</u>
        and <u>&lt;h:message&gt;</u> tags. It can either be an "absolute" identifier that begins with
        a colon and includes ids of all naming container parents, such as <i>":form:button1"</i>, or
        it can be a relative identifier that refers to another child in the same naming container, for example <i>"button2"</i>.
        The formal rules of finding the component by identifier are described in
        API reference for the <a
                href="http://java.sun.com/javaee/5/docs/api/javax/faces/component/UIComponent.html#findComponent(java.lang.String)"
                class="external-link" rel="nofollow">UIComponent.findComponent()</a> method.
    </li>
    <li>The second way of specifying this attribute is for referring HTML elements rather than JSF components. Referring
        to HTML elements is similar to referring JSF components with an absolute identifier – you just need to prepend
        actual element id with a colon symbol. For example in order to refer a an HTML button tag declared as <tt>&lt;input
            id="myHtmlButton" type="button" value="Test"/&gt;</tt> you should use the <i>":myHtmlButton"</i>
        value of the <b>for</b> attribute.
    </li>
</ul>


<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    Note that it is not possible to change the <b>rendered</b> attribute of the
    reloaded component(s) since that change cannot not be applied during the Ajax request. This limitation
    is applicable only to the components specified for reloading directly and not to their child components.
    So this issue can be solved by wrapping the component whose <b>rendered</b>
    attribute is being changed into any container (for example the <u>
    &lt;h:panelGroup&gt;</u> component) and reloading that container instead.
</blockquote>


<h4><a name="Ajax2.x-InvokingServerActionDuringanAjaxRequest"></a>Invoking Server Action During an Ajax Request</h4>

<p>There is a possibility of invoking a server action during an Ajax request. This can be made using the <b>listener</b>
    attribute. This attribute should be specified as a method binding expression
    pointing at an action listener to be invoked. The phase when the action is invoked depends on the value of the <b>immediate</b>
    attribute (see the <a href="#Ajax2.x-ControllingPhaseofActionExecution">Controlling
        Phase of Action Execution</a> section below). The referred method should receive one parameter of type <tt>javax.faces.event.AjaxBehaviorEvent</tt>
    (or <tt>javax.faces.event.ActionEvent</tt> if you're using OpenFaces 2.x).</p>

<h4><a name="Ajax2.x-ControllingPhaseofActionExecution"></a>Controlling Phase of Action Execution</h4>

<p>Phase of action listener notification is controlling by the <b>immediate</b> attribute. If
    attribute is equal to <i>true</i>, then action will be invoke during Apply Request Values phase.
    If attribute equals <i>false</i> (the default value), then action will be invoked in Invoke
    Application phase.</p>

<h4><a name="Ajax2.x-SubmittingComponentsData"></a>Submitting Components Data</h4>

<p>Any Ajax action performed using the <b><cite>Ajax</cite></b> component will usually need some data entered on the page to be
    submitted to the server for processing.</p>

<p>Here are the rules that are used to determine the components whose data should be submitted and processed on the
    server:</p>
<ul class="alternate" type="square">
    <li>All reloaded components specified in the <b>render</b> attribute are submitted to the
        server (unless the <b>executeRenderedComponents</b> attribute is set to <i>false</i> as described below).
    </li>
    <li>If <b><cite>Ajax</cite></b> component is attached to some component (i.e. not configured as using a stand-alone mode,
        see below), then the attached component is submitted in addition to all other submitted components, though this
        component won't be reloaded unless it is included into the <b>render</b> attribute
        explicitly.
    </li>
    <li>It is possible to specify the list of components that should be submitted in addition to the ones mentioned
        above by explicitly specifying their ids in the <b>execute</b> attribute. These components
        will be submitted to the server for processing their data, but they won't be reloaded as a result of Ajax
        request. This feature is useful for a quite common case when the reloaded components and/or the executed action
        depends on the data entered elsewhere on the page.
    </li>
</ul>


<p>Here is an example where a button reloads an <u>&lt;h:outputText&gt;</u> component with the text
    entered in an <u>&lt;h:inputText&gt;</u> component without reloading the input component.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"input1"</span> value=<span class="code-quote">"#{requestScope['text1']}"</span>&gt;
  &lt;o:ajax event=<span class="code-quote">"keypress"</span> render=<span class="code-quote">"ot1"</span> execute=<span
            class="code-quote">"it1"</span>/&gt;
&lt;/h:inputText&gt;
&lt;h:commandButton value=<span class="code-quote">"Test"</span>&gt;
  &lt;o:ajax render=<span class="code-quote">"input1"</span> execute=<span class="code-quote">"output1"</span>/&gt;
&lt;/h:commandButton&gt;
&lt;h:outputText id=<span class="code-quote">"output1"</span> value=<span
            class="code-quote">"#{requestScope['text1']}"</span>/&gt;
</pre>
    </div>
</div>

<p>Note that by default all components specified in the <b>render</b> attribute undergo the
    "execute" lifecycle as well, just as if they are implicitly included into the <b>execute</b>
    attribute. This means that their Restore View, Apply Request Values, Process Validations and Update Model Values
    phases are being executed. You can prevent this behavior <b>executeRenderedComponents</b>
    attribute to <b>false</b>, so these components will just be re-rendered without validation and
    saving their data to backing bean.</p>

<h4><a name="Ajax2.x-AvoidingFrequentRequests"></a>Avoiding Frequent Requests</h4>

<p>In some cases the Ajax component event can be attached to an event that might occur quite frequently, and it becomes
    reasonable to make fewer requests in such cases. For example consider an input field that triggers Ajax reload when
    the user types a key. It is possible to configure the <tt>Ajax</tt> component to send a request once the user stops
    typing in a text field for a while. The <b>delay</b> attribute specifies a delay in
    milliseconds that should elapse after an event before starting an actual request. Subsequent request during this
    delay will make the request to be postponed until the specified delay elapses after the last such event.</p>

<p>Below is an example of using the <b>delay</b> attribute to send a request every time the user
    stops typing in a text field for one second.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText&gt;
  &lt;o:ajax event=<span class="code-quote">"keypress"</span> render=<span class="code-quote">"reloadedComponent"</span> delay=<span
            class="code-quote">"1000"</span>/&gt;
&lt;/h:inputText&gt;
</pre>
    </div>
</div>

<h4><a name="Ajax2.x-AttachingtoAnyComponentSpecificEvents"></a>Attaching to Any Component-Specific Events</h4>

<p>Tag supports all events of components – the standard ones, such as <i>onclick</i>, <i>onmouseup</i> etc., and
    component-specific, such as <i>onadd</i> for <b><cite>TwoListSelection</cite></b>
    or <i>onchange</i> for <b><cite>DataTable</cite></b>'s selection. The usage is the same in both cases,
    though please note that attaching to custom component events are not supported when <b><cite>Ajax</cite></b> component is
    attached to the "invoker" component with the <b>for</b> attribute. Therefore you should either
    attach a component by embedding it into the appropriate tag, or use client-side API (see below) if you need to use
    <b><cite>Ajax</cite></b> reloading for component-specific events. Here's an example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:twoListSelection&gt;
  &lt;f:selectItems value=<span class="code-quote">"#{SomeExampleBean.items}"</span>/&gt;
  &lt;o:ajax event=<span class="code-quote">"add"</span> render=<span class="code-quote">"selectedOutput"</span>/&gt;
&lt;/o:twoListSelection&gt;
</pre>
    </div>
</div>

<h4><a name="Ajax2.x-AjaxStateEvents"></a>Ajax State Events</h4>

<p>There is a possibility to receive notifications of various conditions of the Ajax request using the following event
    attributes of the <u>&lt;o:ajax&gt;</u> tag:</p>
<ul class="alternate" type="square">
    <li><b>onevent</b> – specifies a JavaScript code that should be executed when event specified
        in the <b>event</b> attribute occurred.
    </li>
    <li><b>onajaxstart</b> – specifies a JavaScript code that should be executed before Ajax
        request is sent.
    </li>
    <li><b>onajaxend</b> – specifies a JavaScript code that should be executed after receiving of
        Ajax response. The <tt>event</tt> parameter for this event has an additional&nbsp;validationError&nbsp;boolean
        flag and&nbsp;<tt>ajaxResult</tt> property, which is described in the <a href="#Ajax2.x-LoadingDatawithAjax">LoadingData
            with Ajax</a> section below.
    </li>
    <li><b>onerror</b> – specifies a JavaScript code that should be executed when any error has
        occurred during execution of Ajax request.
    </li>
    <li><b>onsuccess</b>&nbsp;(<em>currently available only for 3.x version</em>) --&nbsp;specifies
        a JavaScript code that should be executed execution of Ajax request was successful and no exceptions occurred.
        Please note that even if JSF data validation failed but there were no other errors Ajax request would be
        considered successful. The&nbsp;<tt>event</tt>&nbsp;parameter for this event has an additional&nbsp;<tt>validationError</tt>&nbsp;boolean
        property to determine if there were validation errors.&nbsp;</li>
</ul>


<h4><a name="Ajax2.x-LoadingDatawithAjax"></a>Loading Data with Ajax</h4>

<p>Besides executing a server action and reloading components during the Ajax request, it is also possible to send data
    from the server as part of the Ajax request. The data that should be sent to the client can be specified by the Ajax
    event listener in two ways:</p>
<ul class="alternate" type="square">
    <li>You can to declare the <b><cite>Ajax</cite></b> action listener method with the <tt>AjaxActionEvent</tt> parameter (instead of the usual <tt>AjaxBehaviorEvent</tt> type
        which is also allowed when declaring Ajax action listener method), and specify the required value by invoking
        its <tt>setAjaxResult</tt> method.
    </li>
    <li>You can specify the desired value in the <tt>ajaxResult</tt> property of the <tt>AjaxRequest</tt> class.
    </li>
</ul>


<p>The value specified using these methods, or the "ajaxResult" value, can be of one of the following types:</p>
<ul class="alternate" type="square">
    <li>any primitive type wrapper (<tt>java.lang.Integer</tt>, <tt>java.lang.Boolean</tt>, etc...);</li>
    <li><tt>java.lang.String</tt>;</li>
    <li>a collection or an array of any of the types listed here;</li>
    <li>a map with string keys and values of any of the types listed here.</li>
</ul>


<p>The "ajaxResult" value will be available in the <tt>ajaxResult</tt> property of the <tt>onajaxend</tt> event of the
    corresponding Ajax request. The primitive and string types will be represented with their JavaScript analogs,
    collections and arrays will be represented as JavaScript arrays, and maps will be represented with JavaScript
    objects, where each key/value pair will be represented with an appropriate object's field.</p>

<h4><a name="Ajax2.x-StandaloneMode"></a>Standalone Mode</h4>

<p>There are use cases when <b><cite>Ajax</cite></b> component shouldn't be bound to a component explicitly, but should be
    available for explicit invocation from a JavaScript code. This can for example be needed when the same Ajax request
    should be executed when receiving events from several components on a page, or when it should be executed upon a
    specific condition that can only be detected with JavaScript.</p>

<p>Such use cases can be addressed by adding the <b>standalone</b> attribute with a value of <i>true</i> to the <u>&lt;o:ajax&gt;</u>
    tag, and specifying its <b>id</b> attribute to be able to refer this component from a JavaScript code. The <u>&lt;o:ajax&gt;</u>
    tag itself in this case can reside in any part of the page like any other JSF
    component, though as a non-visual component it won't affect page rendering and will just be available through the
    JavaScript code. The functionality of the <b><cite>Ajax</cite></b> component in this case can be activated by invoking the
    <tt>run()</tt> JavaScript function on the <b><cite>Ajax</cite></b> component instance.</p>

<p>Here's an example that invokes the same <b><cite>Ajax</cite></b> component upon different events of several components:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:form id=<span class="code-quote">"form"</span>&gt;
  &lt;h:inputText id=<span class="code-quote">"textField"</span> onkeypress=<span class="code-quote">"O$('form:updateImage').run()"</span> .../&gt;
  &lt;h:selectOneMenu id=<span class="code-quote">"colorField"</span> onchange=<span class="code-quote">"O$('form:updateImage').run()"</span> ...&gt; ... &lt;/h:selectOneMenu&gt;
  &lt;o:dropDownField id=<span class="code-quote">"fontSizeField"</span> onchange=<span class="code-quote">"O$('form:updateImage').run()"</span> ...&gt; ... &lt;/o:dropDownField&gt;

  &lt;o:ajax id=<span class="code-quote">"updateImage"</span>
          standalone=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
          render=<span class="code-quote">"dynamicImage"</span>
          execute=<span class="code-quote">"textField colorField fontSizeField"</span>
          requestDelay=<span class="code-quote">"500"</span>/&gt;

  &lt;o:dynamicImage id=<span class="code-quote">"dynamicImage"</span> .../&gt;
&lt;/h:form&gt;
</pre>
    </div>
</div>

<h4><a name="Ajax2.x-PureJavaScriptAPI"></a>Pure JavaScript API</h4>

<p>The standalone mode described in the previous section allows invoking <b><cite>Ajax</cite></b> component functionality
    explicitly from the JavaScript, though it requires the <b><cite>Ajax</cite></b> component to be present and configured on
    the page. In addition to this facility, it is possible to invoke the functionality of the <b><cite>Ajax</cite></b>
    component purely with JavaScript code, without declaring the component on a page. This can be achieved using the
    <tt>O$.ajax.request(source, event, options)</tt> JavaScript function, which provides a functionality identical to
    the <u>&lt;o:ajax&gt;</u> tag right from JavaScript.</p>

<p>The function receives the following arguments:</p>
<ul>
    <li>source – a string identifier or a reference to the element that invokes this request.</li>
    <li>event (optional) – an event object that triggered this request.</li>
    <li>options – (optional) an object, which consist of:
        <ul>
            <li>render – (required) a space separated list of component client id(s) that should be reloaded.</li>
            <li>execute – (optional) a space separated list of component client id(s) for components whose
                processDecodes -&gt;...-&gt; processUpdates phases should be executed in addition to the component being
                reloaded.
            </li>
            <li>executeRenderedComponents – (optional) a boolean parameter with a default value of <i>true</i>
                specifying whether the "execute" portion of lifecycle should be executed for the reloaded component(s).
            </li>
            <li>listener – (optional) server action listener in the form of EL, which should be executed during this
                Ajax request. It is written in a convention <tt>BeanName.functionName</tt>, similar to the
                <b>listener</b> attribute of <u>&lt;o:ajax&gt;</u> tag, though
                without the <tt>#{</tt> and <tt>}</tt> parts.
            </li>
            <li>immediate – (optional) true means that the serverAction should be executed during Apply Request Values
                phase, rather than waiting until the Invoke Application phase.
            </li>
            <li>delay – (optional) an analog of the <b>delay</b> attribute of <u>&lt;o:ajax&gt;</u> tag. Specifies a delay in milliseconds that allows minimizing sending frequent Ajax requests as described in the <a href="#Ajax2.x-AvoidingFrequentRequests">Avoiding Frequent Requests</a> section.
            </li>
            <li>onajaxstart – (optional) the function that should be invoked before Ajax request is started.</li>
            <li>onajaxend – (optional) the function that should be invoked when Ajax request is fully processed.</li>
            <li>onerror – (optional) the function that should be invoked when Ajax request fails to complete
                successfully for some reason.
            </li>
            <li>onsuccess – (optional) the function that should be invoked before Ajax request is completed successfully
                (<em>available in 3.x only</em>).
            </li>
            <li>params – (optional) an object containing the additional request parameters</li>
        </ul>
    </li>
</ul>


<p>Here's an example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:outputText id=<span class="code-quote">"ajaxOutput1"</span>  value=<span
        class="code-quote">"#{SomeBean.outputText1}"</span>/&gt;
&lt;h:outputText id=<span class="code-quote">"ajaxOutput2"</span> value=<span class="code-quote">"#{SomeBean.outputText2}"</span>/&gt;
&lt;h:inputText  id=<span class="code-quote">"ajaxInput"</span> onkeypress="O$.ajax.request(<span class="code-keyword">this</span>, event, {
                                             render: 'form1:ajaxOutput1 form1:ajaxOutput2',
                                             execute: 'form1:ajaxInput',
                                             listener: 'SomeBean.someAction',
                                             onajaxend: function() {alert('Success!')}
                                             })"/&gt;
</pre>
    </div>
</div>
<p>Note that all components should be located in the same form.</p>

<p>If you're using the <tt>O$.ajax.request</tt> function and there are no other Ajax-capable OpenFaces components on the
    page, you'll need to place the <u>&lt;o:ajaxSettings/&gt;</u> component on the page for
    JavaScript library where the <tt>O$.ajax.request</tt> function is defined to be available on the page.</p>