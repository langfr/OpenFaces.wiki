<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#Focus2.x-SpecifyingFocusComponent">Specifying Focus Component</a></li>
        <li><a href="#Focus2.x-SpecifyingFocusedComponentonPageLoad">Specifying Focused Component on Page Load</a></li>
        <li><a href="#Focus2.x-TrackingFocusFortheEntireApplication">Tracking Focus For the Entire Application</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <b><cite>Focus</cite></b> component is a non-visual component that controls focus on the page. By
    using it, you can specify what component should be focused on page load and also save focus between page
    submissions. Note that there can be only one <b><cite>Focus</cite></b> component on the page.</p>
        

<h4><a name="Focus2.x-SpecifyingFocusComponent"></a>Specifying Focus Component</h4>

<p>To add the <b><cite>Focus</cite></b> component to the page, use the <u>&lt;o:focus&gt;</u> tag. When this component
    is added, focus is saved automatically. It is important that all HTML and JSF tags have their ids specified to store
    focus between submissions by using the <b><cite>Focus</cite></b> component.</p>

<p>The <b><cite>Focus</cite></b> component has a boolean <b>autoSaveFocus</b> attribute. By default, it is set to <i>"true"</i>,
    which means that focus is saved between page submissions.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:form&gt;
  &lt;o:focus autoSaveFocus=<span class="code-quote">"<span class="code-keyword">true</span>"</span>/&gt;
&lt;/h:form&gt;
</pre>
    </div>
</div>

<h4><a name="Focus2.x-SpecifyingFocusedComponentonPageLoad"></a>Specifying Focused Component on Page Load</h4>

<p>You can specify what component should be focused when the page is loaded using the <b>focusedComponentId</b>
    attribute. In this attribute, you should specify the id of the component to be focused. Note that the
    <b><cite>Focus</cite></b> component tracks input focus not just for JSF components but for any HTML input elements
    as well, so as an alternative you can specify id of an HTML element in the <b>focusedComponentId</b> attribute. It
    is possible to declare the <b>focusedComponentId</b> attribute as a value expression for loading/saving the focused
    component through a backing bean.</p>

<p>The <b>focusedComponentId</b> attribute should be defined in the same way as the <b>for</b> property of the standard
    <b><cite>HTMLOutputLabel</cite></b> component, and as an addition allows referring HTML elements:</p>
<ul>
    <li>The first way of specifying this attribute is for referencing JSF components and it is similar to the way of
        specifying the <b>for</b> attribute of the standard <u>&lt;h:outputLabel&gt;</u> and <u>&lt;h:message&gt;</u>
        tags. It can either be an "absolute" identifier that begins with a colon and includes ids of all naming
        container parents, such as <i>":form:button1"</i>, or it can be a relative identifier that refers to another
        child in the same naming container, for example <i>"button2"</i>. The formal rules of finding the component by
        identifier are described in API reference for the <a
                href="http://java.sun.com/javaee/5/docs/api/javax/faces/component/UIComponent.html#findComponent(java.lang.String)"
                class="external-link" rel="nofollow">UIComponent.findComponent()</a> method. Here's an example:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;h:form id=<span class="code-quote">"form1"</span>&gt;
  &lt;o:focus focusedComponentId=<span class="code-quote">"input1"</span>/&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"input1"</span>/&gt;
&lt;/h:form&gt;
</pre>
            </div>
        </div>
    </li>
</ul>


<ul>
    <li>The second way of specifying this attribute is for referring HTML elements rather than JSF components. Referring
        to HTML elements is similar to referring JSF components with an absolute identifier – you just need to prepend
        actual element id with a colon symbol. For example in order to refer a an HTML button tag declared as <tt>&lt;input
            id="myHtmlButton" type="button" value="Test"/&gt;</tt> you should use the <i>":myHtmlButton"</i> value of
        the <b>for</b> attribute. Here's an example:
    </li>
</ul>


<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:form id=<span class="code-quote">"form1"</span>&gt;
  &lt;o:focus focusedComponentId=<span class="code-quote">":input"</span>/&gt;
  ...
  &lt;input id=<span class="code-quote">"input"</span> type=<span class="code-quote">"text"</span>/&gt;
&lt;/h:form&gt;
</pre>
    </div>
</div>
<p>If the <b>autoSaveFocus</b> attribute is set to <i>"true"</i>, the id of the focused component is saved into the <b>focusedComponentId</b>
    attribute between page submissions.</p>

<h4><a name="Focus2.x-TrackingFocusFortheEntireApplication"></a>Tracking Focus For the Entire Application</h4>

<p>You can also specify the <tt>org.openfaces.autoSaveFocus</tt> context attribute in web.xml to <i>"true"</i> (the
    default is <i>"false"</i>). This attribute causes focus to be saved between form submissions for all application
    pages.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;context-param&gt;
  &lt;param-name&gt;org.openfaces.autoSaveFocus&lt;/param-name&gt;
  &lt;param-value&gt;<span class="code-keyword">true</span>&lt;/param-value&gt;
&lt;/context-param&gt;
</pre>
    </div>
</div>
