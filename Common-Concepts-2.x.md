<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#CommonConcepts2.x-ConfiguringComponents">Configuring Components</a></li>
        <ul>
            <li><a href="#CommonConcepts2.x-KindsofComponents%2CComponentNamesandAPI">Kinds of Components, Component
                Names and API</a></li>
            <li><a href="#CommonConcepts2.x-CustomizationWithAttributesandChildTags">Customization With Attributes and
                Child Tags</a></li>
            <li><a href="#CommonConcepts2.x-CustomizingStyles">Customizing Styles</a></li>
            <li><a href="#CommonConcepts2.x-Gridline%2FSeparatorStyles">Gridline/Separator Styles</a></li>
            <li><a href="#CommonConcepts2.x-OpenFacesandtheFormcomponent">OpenFaces and the Form component</a></li>
            <li><a href="#CommonConcepts2.x-HandlingClientSideEvents">Handling Client-Side Events</a></li>
        </ul>
        <li><a href="#CommonConcepts2.x-ClientSideAPI">Client-Side API</a></li>
        <ul>
            <ul>
                <li><a href="#CommonConcepts2.x-The%7B%7BO%24%28id%29%7D%7DFunction">The <tt>O$(id)</tt> Function</a>
                </li>
            </ul>
        </ul>
        <li><a href="#CommonConcepts2.x-ClientActionComponents">Client Action Components</a></li>
        <li><a href="#CommonConcepts2.x-AjaxSupport">Ajax Support</a></li>
        <li><a href="#CommonConcepts2.x-CreatingComponentsDynamically">Creating Components Dynamically</a></li>
        <li><a href="#CommonConcepts2.x-The%7B%7BFaces%7D%7DUtilityClass">The <tt>Faces</tt> Utility Class</a></li>
        <li><a href="#CommonConcepts2.x-OpenAPI">Open API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<h4><a name="CommonConcepts2.x-ConfiguringComponents"></a>Configuring Components</h4>

<h5><a name="CommonConcepts2.x-KindsofComponents%2CComponentNamesandAPI"></a>Kinds of Components, Component Names and
    API</h5>

<p>There are both OpenFaces components that are the extended versions of the standard JSF components, and components
    which don't have their standard analogs. When creating the extended versions of the standard components we tended to
    minimize the efforts required for transition from the standard components to their OpenFaces analogs. Thus such
    components have the same name as their standard analogs, and the standard API is mostly preserved for them. In most
    cases, all that you're required to do to switch to the extended component, is to change the component's tag prefix.
    For example suppose you have the following declaration:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:commandButton value=<span class="code-quote">"Add"</span> action=<span class="code-quote">"#{MyBean.add}"</span>/&gt;

&lt;h:dataTable value=<span class="code-quote">"#{MyBean.users}"</span> <span class="code-keyword">var</span>=<span
            class="code-quote">"user"</span>...&gt;
  &lt;f:column&gt;
  ...
  &lt;/f:column&gt;
  ...
&lt;/h:dataTable&gt;
</pre>
    </div>
</div>

<p>All that you need to replace the standard components with their OpenFaces analogs is to use the <tt>"o:"</tt> tag
    prefix, without changing any other declarations, like this:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:commandButton value=<span class="code-quote">"Add"</span> action=<span class="code-quote">"#{MyBean.add}"</span>/&gt;

&lt;o:dataTable value=<span class="code-quote">"#{MyBean.users}"</span> <span class="code-keyword">var</span>=<span
            class="code-quote">"user"</span>...&gt;
  &lt;o:column&gt;
  ...
  &lt;/o:column&gt;
  ...
&lt;/o:dataTable&gt;
</pre>
    </div>
</div>

<p>Using OpenFaces analogs won't change the look and behavior of your components, though, once you've switched to using
    the OpenFaces versions of the standard components, you are free to use the vast range of the additional
    functionality. For example despite looking very similar to the standard <b>&lt;h:dataTable&gt;</b> tag and having a
    compatible API, the <b>&lt;o:dataTable&gt;</b> tag (which represents the OpenFaces DataTable component), provides an
    order of magnitute higher level of functionality as opposed to its standard version, with the features like sorting,
    selection, filtering, pagination, conditional styling, handling large data sets and much more.</p>

<p>In addition to the extended components, OpenFaces complements the standard components with a range of other
    components commonly required for web application development, such as containers, windows, calendars, charts, more
    input components, etc. Although not having analogs among the standard JSF components, we strived to make the API of
    all components as uniform as possible, so the approaches and functionality similar across several components usually
    have the similar API as well. As a result, you can learn a small part of the library and be fluent at using any
    other part of it. The sections below describe the concepts and approaches that are common for all OpenFaces
    components.</p>

<h5><a name="CommonConcepts2.x-CustomizationWithAttributesandChildTags"></a>Customization With Attributes and Child Tags
</h5>

<p>As usual, the majority of customizations can be made through the attributes of the component's tag. The OpenFaces
    components have a set of common attributes. Similar to the standard JSF components, all OpenFaces components support
    the <b>id</b>, <b>rendered</b> and <b>binding</b> attributes. Input components support the <b>required</b>, <b>validator</b>
    and <b>converter</b> attributes. Most attributes allow specifying their values using the Expression Language (EL),
    and you can find out whether some particular attribute supports EL but looking up the Tag Reference.</p>

<p>OpenFaces also employs another powerful and flexible way of customization – a child tag based customization. This way
    of customization is usually applicable for complex component's features that cannot be controlled by just one
    attribute. For example you can add the row selection and scrolling capabilities to the <b>&lt;o:dataTable&gt;</b>
    component simply by adding the appropriate tags as follows:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dataTable ...&gt;
  &lt;o:singleRowSelection rowData=<span class="code-quote">"#{MyBean.selectedRow}"</span> style=<span
            class="code-quote">"background: silver"</span>/&gt;
  &lt;o:scrolling horizontal=<span class="code-quote">"<span class="code-keyword">true</span>"</span> position="#{MyBean.tableScrollPos}/&gt;
  ...
&lt;/o:dataTable&gt;
</pre>
    </div>
</div>
<p>This kind of customization usually serves two goals: </p>
<ul class="alternate" type="square">
    <li>adding such tag tells the component that the appropriate functionality should be turned on;</li>
    <li>having the tag allows customizing all of the aspects of the appropriate functionality in one place.</li>
</ul>


<h5><a name="CommonConcepts2.x-CustomizingStyles"></a>Customizing Styles</h5>

<p>All OpenFaces components have a default style and allow flexible style customization through their attributes. These
    attributes usually define the component appearance in terms of Cascading Style Sheets (CSS) with a few exceptions
    mentioned explicitly in the documentation.</p>

<p>Every component has the <b>style</b> and <b>styleClass</b> attributes that control the style characteristics of the
    entire component. The <b>style</b> attribute is used to specify inline CSS declarations, and the <b>styleClass</b>
    attribute is used to reference CSS classes declared elsewhere on the page or attached to the page.</p>

<p>In case of complex components, you can usually customize styles for different parts of a component. The attributes
    that control a particular part of a component are named <b>*Style</b> and <b>*Class</b>, where the asterisk denotes
    the part of a component being customized, for example the <cite>DropDownField</cite> component has the <b>buttonStyle</b>/<b>buttonClass</b>
    attributes for customizing the style for its button. </p>

<p>There are also attributes that specify the style depending on the state of a particular part of the component. For
    example, <b>rollover*Style</b>, <b>rollover*Class</b> or <b>pressed*Style</b>, <b>pressed*Class</b>. </p>

<p>All styles that you specify for OpenFaces components are combined with the default component styles. The
    user-specified styles have a higher priority over the default ones, so if some style definitions overlap, custom
    styles will take the precedence.</p>

<p>When specifying the state-dependent styles, it is possible in certain cases that several styles at the same time can
    be considered applicable to a particular part of component. For example at a moment of pressing a button, the
    button's <em>pressed</em> style, <em>rollover</em> style and regular (no state) style is applicable. In such cases,
    all of the state-dependent styles applicable for the current state are applied and are merged with the usual CSS
    cascading rules according to styles' priorities. Here's how the state-dependent styles are typically separated into
    priorities (items below have a precedence over the items above):</p>
<ul>
    <li>Regular styles (e.g. <b>style</b>/<b>styleClass</b>, <b>buttonStyle</b>/<b>buttonClass</b>, etc.)</li>
    <li>Rollover styles (<b>rollover*Style</b> and <b>rollover*Class</b> attributes).</li>
    <li>Selected and pressed styles depending of the component (<b>selected*Style</b> and <b>selected*Class</b> / <b>pressed*Style</b>
        and <b>pressed*Class</b> attributes).
    </li>
    <li>Disabled styles (<b>disabled*Style</b> and <b>disabled*Class</b> attributes).</li>
</ul>


<p>Let's consider this on a simple example:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:inputText value=<span class="code-quote">"Test"</span>
             style=<span class="code-quote">"font-size: 14pt; background: silver"</span>
             rolloverStyle=<span class="code-quote">"background: yellow"</span>/&gt;
</pre>
    </div>
</div>
<p>This component has a regular style of 14 pt font and a silver background, but when the mouse hovers over it, another
    style specifying the yellow background is added <em>in addition</em> to the regular style. Since both of the styles
    are applied simultaneously and a rollover style has a precedence over the regular style, hovering over the field
    will turn the background into yellow while retaining the font size specified in the regular style. The same is
    applicable for more complex scenarios when more styles can be applied simultaneously.</p>


<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    When creating the design for your application, please avoid relying on the HTML generated by components,
    since these are the internal implementation details, and can change either in response to different
    configuration parameters or different environment, or just as a result of normal process of component's
    evolution.

    <p>Instead, OpenFaces ensures backwards compatibility in how component's appearance can be customized
        through its documented attributes, as described in this section above, so a proper approach to
        styling is to use the explicitly provided component's configuration attributes.</p>
</blockquote>

<h5><a name="CommonConcepts2.x-Gridline%2FSeparatorStyles"></a>Gridline/Separator Styles</h5>

<p>Several components have another kind of style customization attributes. These are the attributes for customizing the
    style of lines that separate different component's parts, outline line styles, etc. For example the <b>horizontalGridLines</b>
    attribute of <u>&lt;o:dataTable&gt;</u> tag, or the <b>frontBorderStyle</b> attribute of the <u>
        &lt;o:tabbedPane&gt;</u> tag. These attributes specify are specified as values for the CSS <tt>border</tt>
    attribute but without the <tt>"border:"</tt> prefix, e.g. <i>"1px solid gray"</i>. Here's an example:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dataTable
    horizontalGridLines=<span class="code-quote">"1px solid #c0c0c0"</span>
    verticalGridLines=<span class="code-quote">"1px solid gray"</span>
    ...
</pre>
    </div>
</div>

<h5><a name="CommonConcepts2.x-OpenFacesandtheFormcomponent"></a>OpenFaces and the Form component</h5>

<p>Please note that in order for OpenFaces components to work properly, they should be placed into the <u>
    &lt;h:form&gt;</u> tag, or another analogous tag which renders the HTML <tt>&lt;form&gt;</tt> tag.</p>

<h5><a name="CommonConcepts2.x-HandlingClientSideEvents"></a>Handling Client-Side Events</h5>

<p>All OpenFaces components have a set of standard client-side events, such as <b>onclick</b>, <b>ondblclick</b>, <b>onfocus</b>.
    In addition, some components provide non-standard client-side events whose functionality depends on a particular
    component.</p>

<h4><a name="CommonConcepts2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>Some OpenFaces components provide client-side methods to control the state or behavior of a component on the client
    side. See the "Client-Side API" section in component documentation pages for a list of client-side functions
    available for the respective components. Each method listed in a "Client-Side API" section is a function that should
    be invoked on a component's instance. Component instance can be retrieved by component's client Id using the
    standard <tt>document.getElementById(id)</tt> functional, or the <tt>O$(id)</tt> function as described below.</p>

<h6><a name="CommonConcepts2.x-The%7B%7BO%24%28id%29%7D%7DFunction"></a>The <tt>O$(id)</tt> Function</h6>

<p>Retrieving HTML elements or JSF components by their client id is a very common scenario in client-side programming,
    which usually involves invoking the <tt>document.getElementById(id)</tt> function. OpenFaces introduces the <tt>O$(id)</tt>
    (capital letter <em>O</em> and a dollar sign) function as a short replacement for the <tt>document.getElementById(id)</tt>
    function. Here is an example of using this function for invoking the client-side <tt>show()</tt> function for a <tt>PopupLayer</tt>
    component:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:form id=<span class="code-quote">"form"</span>&gt;
  &lt;o:popupLayer id=<span class="code-quote">"popupLayer1"</span>&gt;...&lt;/o:popupLayer&gt;
  &lt;h:commandButton value=<span class="code-quote">"Show"</span> onclick=<span class="code-quote">"O$('form:popupLayer1').show(); <span
            class="code-keyword">return</span> <span class="code-keyword">false</span>;"</span>/&gt;
&lt;/h:form&gt;
</pre>
    </div>
</div>

<p>Note that the <tt>O$(id)</tt> function is undefined on pages that don't contain any OpenFaces components. If you'd
    like to have the <tt>O$(id)</tt> function on such pages anyway, you can declare the <tt>org.openfaces.forceIncludingUtilJs</tt>
    context parameter in application's <tt>web.xml</tt> file with a value of <tt>true</tt>:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;context-param&gt;
  &lt;param-name&gt;org.openfaces.forceIncludingUtilJs&lt;/param-name&gt;
  &lt;param-value&gt;<span class="code-keyword">true</span>&lt;/param-value&gt;
&lt;/context-param&gt;
</pre>
    </div>
</div>

<h4><a name="CommonConcepts2.x-ClientActionComponents"></a>Client Action Components</h4>

<p>There's a category of components that declare certain client-side behaviors that can be attached to other components
    or invoked explicitly with the JavaScript code. These are the components such as:</p>
<ul class="alternate" type="square">
    <li><cite>Confirmation</cite> which allows displaying a confirmation dialog prior to executing critical actions,
    </li>
    <li><cite>Ajax</cite> component, which allows adding Ajax interaction such as executing server code and reloading
        components upon the application-specific client-side events,
    </li>
    <li><cite>PopupMenu</cite> component, which can also serve as a client action component because it can be
        automatically attached to another component's "contextmenu" event.
    </li>
</ul>


<p>All of the client action components can be used in the following three scenarios:</p>
<ul class="alternate" type="square">
    <li>It's possible to place such component inside of the other component's tag and the appropriate client action will
        be automatically registered for that component. The parent component can be called an "action invoker component"
        in this case. The action will be invoked when the event specified with the client action's <b>event</b>
        attribute occurs on the invoker component. Omitting the <b>event</b> declaration results in attaching to the
        default event (<i>"click"</i> event for <cite>Confirmation</cite> and <cite>Ajax</cite>, and
        <i>"contextmenu"</i> event for <cite>PopupMenu</cite>). Here's an example:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText value=<span class="code-quote">"#{MyBean.value}"</span>&gt;
  &lt;o:ajax event=<span class="code-quote">"keyup"</span> delay=<span class="code-quote">"500"</span> render=<span
            class="code-quote">":form:taskList :form:doneList :form:doneListCaption"</span>/&gt;
&lt;h:inputText&gt;

&lt;h:commandButton value=<span class="code-quote">"Test"</span> action=<span class="code-quote">"#{MyBean.test}"</span>&gt;
  &lt;o:confirmation/&gt; &lt;!-- the <span class="code-keyword">default</span> <span class="code-quote">"click"</span> event is implicitly used here --&gt;
&lt;/h:commandButton&gt;

&lt;h:panelGrid&gt;
  &lt;o:popupMenu&gt; &lt;!-- the <span class="code-keyword">default</span> <span
            class="code-quote">"contextmenu"</span> event is implicitly used here --&gt;
    ...
  &lt;/o:popupMenu&gt;
  ...
&lt;/h:panelGrid&gt;
</pre>
            </div>
        </div>
        <p>Note that evet names should be without the <tt>"on"</tt> prefix, for example <i>"click"</i> instead of <i>"onclick"</i>.
        </p></li>
</ul>


<ul class="alternate" type="square">
    <li>It's possible to place the client action component anywhere on a page and attach it to the invoker component
        using the client action's <b>for</b> attribute as described below. The syntax for referring the components with
        the <b>for</b> attribute is the same as when using the <b>for</b> attribute of the standard <u>
            &lt;h:message&gt;</u> and <u>&lt;h:outputLabel&gt;</u> tags, and is the same as defined by the <tt><a
                href="http://java.sun.com/javaee/javaserverfaces/1.2/docs/api/javax/faces/component/UIComponent.html#findComponent(java.lang.String)"
                class="external-link" rel="nofollow">UIComponent.findComponent</a></tt> method. In short, you can either
        use the short relative id reference, e.g. <tt>for="myPanel"</tt> where <tt>myPanel</tt> is id of a component
        located in the same naming container as the client action, or you can use the absolute id reference which works
        regardless of where the action is positioned, for example <tt>for=":form:myPanel"</tt>.
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;h:commandButton id=<span class="code-quote">"deleteButton"</span> value=<span
        class="code-quote">"Delete"</span> action=<span class="code-quote">"#{MyBean.delete}"</span>/&gt;
&lt;o:confirmation <span class="code-keyword">for</span>=<span class="code-quote">"deleteButton"</span>/&gt;
</pre>
            </div>
        </div>
    </li>
    <li>It's possible to avoid attaching of the client action to another component for automatic invokation and utilize
        the <em>standalone</em> mode where an action can be invoked at any time explicitly with JavaScript. This can be
        done by specifying the <b>standalone</b> attribute with a value of <i>true</i>. The API of invoking the action
        explicitly depends on the client action component itself – refer to the respective documentation page. Here's an
        example that uses the standalone <cite>Ajax</cite> component:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;o:ajax id=<span class="code-quote">"updateImage"</span>
        standalone=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
        render=<span class="code-quote">"dynamicImage"</span>
        execute=<span class="code-quote">"textField colorField"</span>
        delay=<span class="code-quote">"500"</span>/&gt;

&lt;h:inputText id=<span class="code-quote">"textField"</span> onkeypress=<span class="code-quote">"O$('form:updateImage').run()"</span> ... /&gt;
&lt;h:selectOneMenu id=<span class="code-quote">"colorField"</span> onchange=<span class="code-quote">"O$('form:updateImage').run()"</span> .../&gt;

&lt;o:dynamicImage id=<span class="code-quote">"dynamicImage"</span> .../&gt;
</pre>
            </div>
        </div>
    </li>
</ul>


<p>Please refer to the documentation for the appropriate client action components for the full information on their
    usage.</p>

<h4><a name="CommonConcepts2.x-AjaxSupport"></a>Ajax Support</h4>

<p>Ajax is a technique providing the ability to exchange data with the server without reloading a Web page. As a result,
    Web applications provide smoother user interaction, better responsiveness and take less network traffic. </p>

<p>Please refer to the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax-Framework-2.x">Ajax Framework</a> page to
    learn about the Ajax capabilities provided with the OpenFaces library, and the way of utilizing various Ajax-related
    features such as reloading components, handling session expiration, customizing the Ajax progress message and
    defining Ajax-related events.</p>

<h4><a name="CommonConcepts2.x-CreatingComponentsDynamically"></a>Creating Components Dynamically</h4>

<p>You can create and manipulate OpenFaces components programmatically the same way as standard JSF components. However,
    there is one requirement: You should call the <tt>createSubComponents()</tt> method for some of the OpenFaces
    components after you create a component and configure its properties. This method should be called when dynamically
    creating the components that implement the <tt>org.openfaces.component.CompoundComponent</tt> interface after the
    component's id has been specified. These are components such as: <cite>FoldingPanel</cite>, <cite>TabbedPane</cite>,
    <cite>DropDownField</cite>, <cite>TableColumn</cite>, <cite>TreeColumn</cite>, <cite>ComboBoxFilter</cite>, <cite>DropDownFieldFilter</cite>,
    and <cite>InputTextFilter</cite>. Note that <tt>id</tt> assignment is optional, but the <tt>createSubComponents</tt>
    method should still be invoked along with dynamic component creation and component's id should not be changed after
    this invocation.</p>

<p>Here is an example of creating the <cite>TabbedPane</cite> component:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">FacesContext facesContext = FacesContext.getCurrentInstance();
Application application= facesContext.getApplication();
TabbedPane tabbedPane = (TabbedPane) application.createComponent(TabbedPane.COMPONENT_TYPE);
tabbedPane.setId(<span class="code-quote">"myTabbedPane"</span>);
tabbedPane.setStyleClass(<span class="code-quote">"tabbedPane"</span>);
...
tabbedPane.createSubComponents(facesContext);
</pre>
    </div>
</div>

<h4><a name="CommonConcepts2.x-The%7B%7BFaces%7D%7DUtilityClass"></a>The <tt>Faces</tt> Utility Class</h4>

<p>Take a look at the <tt>org.openfaces.util.Faces</tt> class, which contains some methods that can be useful for your
    JSF application development. You can implement the same operations yourself, but it can be very handy in some cases.
    Here are the most notable methods:</p>
<ul class="alternate" type="square">
    <li><tt>T var(Object varName, Class&lt;T&gt; expectedType)</tt> – returns the current value of the specified EL
        variable and casts it to the specified type. This method can particularly be useful when handling actions of
        components that reside in iterator components (e.g. DataTable, TreeTable, Timetable, etc.), to know the record
        for which the action was invoked. Of course it can be used not only with OpenFaces components, but in any case
        when you need to get some EL variable value from within your backing bean.
    </li>
    <li><tt>T requestParam(String paramName, Class&lt;T&gt; expectedType)</tt> – returns the value of the specified
        request parameter, and converts it from string to the specified type. This method is useful when processing
        parameters passed through link parameters.
    </li>
    <li><tt>T component(String clientId, Class&lt;T&gt; componentClass)</tt> – returns an instance of component with the
        specified client id. You can use it to avoid adding the <tt>binding</tt> attribute with a backing bean property,
        when you need easy access to component's Java API.
    </li>
</ul>


<h4><a name="CommonConcepts2.x-OpenAPI"></a>Open API</h4>

<p>OpenFaces is a constantly evolving project and we strive to create a flexible and convenient API for the components
    and all capabilities provided by the library while not compromising API stability and backwards compatibility. There
    are different kinds of APIs in OpenFaces: tag-based APIs, Java APIs, and JavaScript APIs. </p>

<p>Please note that for Java and JavaScript APIs there are classes, methods and functions that are an internal part of
    OpenFaces and shouldn't be used from application code. Such classes and methods are not considered as a part of an
    <em>"open API"</em>, which means that they can be changed as the project evolves and therefore no application code
    should use them. Though there's a safe criterion for judging whether a particular part of API is open – if a class,
    method or a JavaScript function is mentioned in this Developer's Guide, then it can be considered as an open API.
    Naturally, all component classes, all property accessors for any component's attribute, and all data types for those
    properties are considered an open API.</p>

<p>Please avoid using the JavaScript methods that are not listed in component documentation pages in this Developer's
    Guide.</p>