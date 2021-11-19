<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#Confirmation2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#Confirmation2.x-InvokingtheConfirmation">Invoking the Confirmation</a></li>
        <li><a href="#Confirmation2.x-CustomizingCaptionButtons">Customizing Caption Buttons</a></li>
        <li><a href="#Confirmation2.x-CustomizingtheContentArea">Customizing the Content Area</a></li>
        <ul>
            <li><a href="#Confirmation2.x-CustomizingtheContentwithAttributes">Customizing the Content with
                Attributes</a></li>
            <li><a href="#Confirmation2.x-CustomizingtheContentwithArbitraryComponents">Customizing the Content with
                Arbitrary Components</a></li>
            <li><a href="#Confirmation2.x-CustomizingtheContentwithaJavaScriptFunction">Customizing the Content with a
                JavaScript Function</a></li>
        </ul>
        <li><a href="#Confirmation2.x-ConfiguringthePresentation">Configuring the Presentation</a></li>
        <li><a href="#Confirmation2.x-SettingtheDisplayBehavior">Setting the Display Behavior</a></li>
        <li><a href="#Confirmation2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#Confirmation2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#Confirmation2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <b><cite>Confirmation</cite></b> component allows users to confirm or reject critical actions before
    their execution. It is displayed over other page elements like a modal dialog and can be attached to a
    client-side event of any component or invoked from JavaScript explicitly. The
    <b><cite>Confirmation</cite></b> component has a lot of options to customize its appearance and provides
    a flexible invocation mechanism.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/Confirmation%202.x/confirmation.png"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/confirmation/" class="external-link" rel="nofollow">Online
        Demo</a></p>


<h4><a name="Confirmation2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#Confirmation2.x-InvokingtheConfirmation">Flexible invocation mechanism</a></li>
    <li><a href="#Confirmation2.x-CustomizingtheContentArea">Customizable texts, buttons and icon</a></li>
    <li><a href="#Confirmation2.x-ConfiguringthePresentation">Flexible position customization</a></li>
    <li><a href="#Confirmation2.x-Draggable">Draggable</a></li>
    <li><a href="#Confirmation2.x-CustomizingStyles">Flexible style customization</a></li>
    <li><a href="#Confirmation2.x-ClientSideEvents">Standard client-side events</a></li>
</ul>


<h4><a name="Confirmation2.x-InvokingtheConfirmation"></a>Invoking the Confirmation</h4>

<p>To add the <b><cite>Confirmation</cite></b> component to the page, use the <u>&lt;o:confirmation&gt;</u> tag. The
    most common way of using the <b><cite>Confirmation</cite></b> component is attaching it to some event of some
    particular component, which will result a confirmation to be shown prior to executing a handler for the specified
    event. For example you can attach the <b><cite>Confirmation</cite></b> component to the <i>"click"</i> event of a
    <u>&lt;h:commandButton&gt;</u> component to show a confirmation before performing that button's action. Note that
    the event string should be without the <tt>"on"</tt> prefix, for example <i>"click"</i> instead of <i>"onclick"</i>.
</p>

<p>You can attach the <b><cite>Confirmation</cite></b> component to another component in two ways. The first way is to
    place the <u>&lt;o:confirmation&gt;</u> tag right into a component whose action should be confirmed. The event whose
    execution should be confirmed can be customized using the <b>event</b> attribute. The default value for this
    attribute is <i>"onclick"</i>.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:commandButton value=<span class="code-quote">"Delete"</span> onclick=<span
        class="code-quote">"deleteSelectedItems()"</span>&gt;
  &lt;o:confirmation event=<span class="code-quote">"click"</span>/&gt;
&lt;/h:commandButton&gt;
</pre>
    </div>
</div>
<p>Note that the <b>event</b> attribute in this example is declared for demonstration purposes only, and since "onclick"
    is the default value for this attribute, its declaration can simply be omitted.</p>

<p>The second way of attaching the <b><cite>Confirmation</cite></b> component is placing the <u>
    &lt;o:confirmation&gt;</u> tag besides the component (or tag) whose action should be confirmed, and binding the
    <b><cite>Confirmation</cite></b> to that component explicitly using the <b>for</b> attribute of the <u>&lt;o:confirmation&gt;</u>
    tag. This way can be used for attaching to JSF components as in the first approach, though this way also allows
    binding to events of arbitrary HTML elements.</p>

<p>The <b>for</b> attribute should be assigned with the <b>id</b> of a JSF component or <b>id</b> of any HTML element,
    whose event should be listened to:</p>
<ul>
    <li>The first way of specifying this attribute is for referencing JSF components and it is similar to the way of
        specifying the <b>for</b> attribute of the standard <u>&lt;h:outputLabel&gt;</u> and <u>&lt;h:message&gt;</u>
        tags. It can either be an "absolute" identifier that begins with a colon and includes ids of all naming
        container parents, such as <i>":form:button1"</i>, or it can be a relative identifier that refers to another
        child in the same naming container, for example <i>"button2"</i>. The formal rules of finding the component by
        identifier are described in API reference for the <a
                href="http://java.sun.com/javaee/5/docs/api/javax/faces/component/UIComponent.html#findComponent(java.lang.String)"
                class="external-link" rel="nofollow">UIComponent.findComponent()</a> method.
    </li>
    <li>The second way of specifying this attribute is for referring HTML elements rather than JSF components. Referring
        to HTML elements is similar to referring JSF components with an absolute identifier – you just need to prepend
        actual element id with a colon symbol. For example in order to refer a an HTML button tag declared as <tt>&lt;input
            id="myHtmlButton" type="button" value="Test"/&gt;</tt> you should use the <i>":myHtmlButton"</i> value of
        the <b>for</b> attribute.
    </li>
</ul>


<p>As for the case with inserting <u>&lt;o:confirmation&gt;</u> into the associated component, the <b>event</b>
    attribute specifies the event whose execution should be confirmed. Here's an example of attaching to a HTML "span"
    tag.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;span id=<span class="code-quote">"editData"</span> ondblclick=<span class="code-quote">"editData()"</span>&gt;...&lt;/span&gt;
&lt;o:confirmation <span class="code-keyword">for</span>=<span class="code-quote">":editData"</span>
                event=<span class="code-quote">"dblclick"</span>/&gt;
</pre>
    </div>
</div>
<p>In addition to the automatic attaching of the <b><cite>Confirmation</cite></b> component to another component, it is
    also possible to invoke <b><cite>Confirmation</cite></b> programmatically using the client-side API, which allows
    making a flexible logic for showing confirmation dialogs. When using the <b><cite>Confirmation</cite></b>
    component's client-side API you would usually need to turn off automatic attachment mechanism to fully control the
    behavior with explicit JavaScript invocations. To do this you should declare the <b>standalone</b> attribute and
    assign it the <i>true</i> value. When you need to call the <b><cite>Confirmation</cite></b> component from
    JavaScript code, you can use the <tt>runConfirmedFunction(func)</tt> function. The the <b>func</b> is a parameter
    that specifies a function that should be executed.</p>

<p>In the following example, when the <b>onclick</b> event occurs, the <b><cite>Confirmation</cite></b> component with
    <i>"form1:confirmaion"</i> client-side id is called. When the user clicks <u><i>OK</i></u>, the <i>deleteSelectedItems()</i>
    function is executed.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:form id=<span class="code-quote">"form1"</span>&gt;
  &lt;o:confirmation id=<span class="code-quote">"confirmation"</span> standalone=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span>/&gt;
  &lt;input id=<span class="code-quote">"button1"</span>
         type=<span class="code-quote">"button"</span>
         value=<span class="code-quote">"Delete"</span>
         onclick=<span class="code-quote">"O$('form1:confirmation').runConfirmedFunction(function() {deleteSelectedItems();})"</span>/&gt;
&lt;/h:form&gt;
</pre>
    </div>
</div>

<h4><a name="Confirmation2.x-CustomizingCaptionButtons"></a>Customizing Caption Buttons</h4>

<p>By default <tt>Confirmation</tt> component displays the close button on the right side of its caption, though a
    flexible way of customizing caption buttons is provided. Here are some of the scenarios that can be addressed:</p>
<ul class="alternate" type="square">
    <li>changing the appearance of the close button;</li>
    <li>specifying custom caption buttons near the close button;</li>
    <li>moving the caption button(s) to the left side of a caption.</li>
</ul>


<p>The basis for these customizations is the <u>&lt;o:captionArea&gt;</u> tag, which can be placed into the <u>&lt;o:confirmation&gt;</u>
    tag to customize the set of buttons displayed in the caption. This tag has an <b>alignment</b> attribute, which
    defines the caption side where the area should be placed. It can take two values: <i>"right"</i> (the default
    value), and <i>"left"</i>.</p>

<p>Adding the <u>&lt;o:captionArea&gt;</u> tag removes the default close button and allows you to customize the set of
    buttons by placing components inside of this tag. It is possible to place the following components into caption area
    tags:</p>
<ul class="alternate" type="square">
    <li><u>&lt;o:closeWindowButton&gt;</u> tag – displays the close button and allows customizing its appearance.</li>
    <li><u>&lt;o:maximizeWindowButton&gt;</u> tag – displays the window maximizing button and allows customizing its
        appearance.
    </li>
    <li><u>&lt;o:minimizeWindowButton&gt;</u> tag – displays the window minimizing button and allows customizing its
        appearance.
    </li>
    <li><u>&lt;o:captionButton&gt;</u> tag – displays a custom caption button that can be configured according to user's
        needs.
    </li>
    <li>Any JSF component tags can also be placed into <u>&lt;o:captionArea&gt;</u>, which adds the flexibility of
        specifying virtually any controls in caption areas.
    </li>
</ul>


<p>All of the button tags listed above have the following common attributes:</p>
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
            <td class="confluenceTd"> Define the style that is applied to the button when mouse cursor moves over it.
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

<p>In addition they have the following attributes of their own. </p>

<p>For <u>&lt;o:maximizeWindowButton&gt;</u>:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute(s)</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>maximizeImageUrl</b>, <b>maximizeRolloverImageUrl</b>, <b>maximizePressedUrl</b>
            </td>
            <td class="confluenceTd"> Specify URLs for button's image when a confirmation window is in normal state: the
                general image, image that is shown when mouse hovers over the button, and image that is shown when mouse
                is pressed over the button but not released yet.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>restoreImageUrl</b>, <b>restoreRolloverImageUrl</b>, <b>restorePressedUrl</b>
            </td>
            <td class="confluenceTd"> Specify URLs for button's image when a confirmation window is in maximized state:
                the general image, image that is shown when mouse hovers over the button, and image that is shown when
                mouse is pressed over the button but not released yet.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>For <u>&lt;o:minimizeWindowButton&gt;</u>:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute(s)</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>minimizeImageUrl</b>, <b>minimizeRolloverImageUrl</b>, <b>minimizePressedUrl</b>
            </td>
            <td class="confluenceTd"> Specify URLs for button's image when a confirmation window is in normal state: the
                general image, image that is shown when mouse hovers over the button, and image that is shown when mouse
                is pressed over the button but not released yet.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>restoreImageUrl</b>, <b>restoreRolloverImageUrl</b>, <b>restorePressedUrl</b>
            </td>
            <td class="confluenceTd"> Specify URLs for button's image when a confirmation window is in minimized state:
                the general image, image that is shown when mouse hovers over the button, and image that is shown when
                mouse is pressed over the button but not released yet.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>For <u>&lt;o:closeWindowButton&gt;</u> and <u>&lt;o:captionButton&gt;</u> tags:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute(s)</th>
            <th class="confluenceTh"> Description</th>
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

<p>In addition to these attributes, the <u>&lt;o:captionButton&gt;</u> tag has the <b>action</b> attribute that
    specifies a server action that should be executed when the button is pressed, similar to the <b>action</b> attribute
    of the standard <u>&lt;h:commandButton&gt;</u> tag or the <u>&lt;o:commandButton&gt;</u> tag. In addition, like in
    the <u>&lt;o:commandButton&gt;</u> tag, it is possible to use built-in Ajax capabilities in the <u>&lt;o:captionButton&gt;</u>
    tag with the <b>render</b> and <b>execute</b> attributes (see the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/CommandButton-2.x">CommandButton</a>
    documentation for details on using these attributes.</p>

<p>Here's an example of specifying a window closing button with a custom image and a hint:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:commandButton value=<span class="code-quote">"Delete"</span> onclick=<span
        class="code-quote">"deleteSelectedItems()"</span>&gt;
  &lt;o:confirmation event=<span class="code-quote">"click"</span>&gt;
    &lt;o:captionArea&gt;
      &lt;o:closeWindowButton imageUrl=<span class="code-quote">"close.gif"</span> hint=<span
            class="code-quote">"Close"</span>/&gt;
    &lt;o:captionArea&gt;
  &lt;/o:confirmation&gt;
&lt;/h:commandButton&gt;
</pre>
    </div>
</div>
<p>You can also place more than one <u>&lt;o:captionArea&gt;</u> tags, which allows specifying custom areas on both
    caption sides.</p>

<h4><a name="Confirmation2.x-CustomizingtheContentArea"></a>Customizing the Content Area</h4>


<h5><a name="Confirmation2.x-CustomizingtheContentwithAttributes"></a>Customizing the Content with Attributes</h5>

<p>By default, the <b><cite>Confirmation</cite></b> component shows a main instruction, supplementary text below, and an
    icon with an exclamation mark on the left. The default instruction text is <i>"Confirm your action"</i>. To change
    it, use the <b>message</b> attribute. If you don't want to show any instruction, set an empty string for this
    attribute. The text specified in the <b>message</b> attribute is bold by default. You can customize a style for the
    main instruction in the normal and rollover states using the <b>messageStyle</b>, <b>messageClass</b>, <b>rolloverMessageStyle</b>,
    and <b>rolloverMessageClass</b> attributes.</p>

<p>The default supplementary text is <i>"Press OK to perform the action"</i>. To change it, use the <b>details</b>
    attribute. If you want no supplementary text to be displayed, set an empty string for this attribute. You can
    specify a style for the supplementary text in the normal and rollover states with the <b>detailsStyle</b>, <b>detailsClass</b>,
    <b>rolloverDetailsStyle</b>, and <b>rolloverDetailsClass</b> attributes.</p>


<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    The text set by the <b>message</b> and <b>details</b> attributes is not escaped and can contain HTML
    tags. Any user-entered text should be escaped prior to being used in these attributes.
</blockquote>


<p>To set a different graphic for the icon to the left of the main instuction, use the <b>messageIconUrl</b> attribute.
    You can specify whether the icon is to be displayed using the <b>showMessageIcon</b> attribute. By default, this
    attribute is set to <i>"true"</i>.</p>

<p>The <b><cite>Confirmation</cite></b> component has two buttons labeled <i>"OK"</i> and <i>"Cancel"</i> by default.
    You can specify the button texts by using the <b>okButtonText</b> and <b>cancelButtonText</b> attributes. When the
    <b><cite>Confirmation</cite></b> component opens, one of the buttons is always focused. By default, it is the OK
    button. You can change this setting by using the <b>defaultButton</b> attribute. Note that this attribute is an
    enumeration, where the valid values are <i>"ok"</i> for the OK button and <i>"cancel"</i> for the Cancel button. You
    can customize styles for the OK and Cancel buttons in the normal and rollover states using the following attributes:
</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Button</th>
            <th class="confluenceTh"> Attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> OK</td>
            <td class="confluenceTd"><b>okButtonStyle</b>, <b>rolloverOkButtonStyle</b>, <b>okButtonClass</b>, <b>rolloverOkButtonClass</b>
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"> Cancel</td>
            <td class="confluenceTd"><b>cancelButtonStyle</b>, <b>rolloverCancelButtonStyle</b>,
                <b>cancelButtonClass</b>, <b>rolloverCancelButtonClass</b></td>
        </tr>
        </tbody>
    </table>
</div>

<p>By default, the <b><cite>Confirmation</cite></b> component has no title bar. To add it, use the <b>caption</b>
    attribute. You can customize a style for the title with the <b>captionStyle</b> and <b>captionClass</b> attributes.
    If you want to have a Close button on the title bar, set the <b>showCloseWindowButton</b> attribute to <i>"true"</i>
    (by default, it is <i>"false"</i>). To change the default icon of the Close button, use the
    <b>closeButtonImageUrl</b> attribute.</p>

<p>The following example shows some of the attributes defining the content of the <b><cite>Confirmation</cite></b>
    component:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:confirmation id=<span class="code-quote">"conf"</span>
                <span class="code-keyword">for</span>=<span class="code-quote">"button1"</span>
                event=<span class="code-quote">"click"</span>
                caption=<span class="code-quote">"Confirm"</span>
                message=<span class="code-quote">"Delete selected items?"</span>
                details=<span class="code-quote">"Click Yes to delete selected items"</span>
                showMessageIcon=<span class="code-quote">"<span class="code-keyword">false</span>"</span>
                okButtonText=<span class="code-quote">"Yes"</span>
                cancelButtonText=<span class="code-quote">"No"</span>/&gt;
&lt;input id=<span class="code-quote">"button1"</span>
       type=<span class="code-quote">"button"</span>
       value=<span class="code-quote">"Delete"</span>
       onclick=<span class="code-quote">"deleteSelectedItems()"</span>/&gt;
</pre>
    </div>
</div>

<h5><a name="Confirmation2.x-CustomizingtheContentwithArbitraryComponents"></a>Customizing the Content with Arbitrary
    Components</h5>

<p>Another way to customize the content areas of the <b><cite>Confirmation</cite></b> component is by using facets.
    There are four facets to configure four <b><cite>Confirmation</cite></b> areas: <b>"message"</b>, <b>"details"</b>,
    <b>"icon"</b>, <b>"caption"</b>. Here is an example of using all of these facets:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:confirmation id=<span class="code-quote">"conf"</span>
                okButtonText=<span class="code-quote">"Yes"</span>
                cancelButtonText=<span class="code-quote">"No"</span>&gt;
  &lt;f:facet name=<span class="code-quote">"message"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"Delete selected items?"</span>/&gt;
  &lt;/f:facet&gt;
  &lt;f:facet name=<span class="code-quote">"details"</span>&gt;
    &lt;h:panelGroup&gt;
      &lt;h:outputText value=<span class="code-quote">"Click Yes to delete selected items."</span>/&gt;
      &lt;f:verbatim&gt;&lt;br/&gt;&lt;/f:verbatim&gt;
      &lt;h:outputText value=<span class="code-quote">"Click No to cancel the action."</span>/&gt;
    &lt;/h:panelGroup&gt;
  &lt;/f:facet&gt;
  &lt;f:facet name=<span class="code-quote">"caption"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"Confirm"</span>/&gt;
  &lt;/f:facet&gt;
  &lt;f:facet name=<span class="code-quote">"icon"</span>&gt;
    &lt;h:graphicImage url=<span class="code-quote">"warningIcon.gif"</span>/&gt;
  &lt;/f:facet&gt;
&lt;/o:confirmation&gt;
</pre>
    </div>
</div>
<p>Note that customizing the Confirmation using facets has a priority over attributes.</p>

<h5><a name="Confirmation2.x-CustomizingtheContentwithaJavaScriptFunction"></a>Customizing the Content with a JavaScript
    Function</h5>

<p>There is an ability to set text for the main instruction, supplementary details and buttons by using a JavaScript
    function <tt>setTexts(messageText, detailsText,okButtonText, cancelButtonText)</tt>.</p>

<p>In the example below, the <b><cite>Confirmation</cite></b> component with the <b>id</b> <i>"conf"</i> uses the
    default values of the main instruction and buttons. However, when the user clicks the <u><i>Delete</i></u> button,
    the main instruction text and button labels are changed to the values specified in the JavaScript function before
    the <b><cite>Confirmation</cite></b> is displayed.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:confirmation id=<span class="code-quote">"conf"</span> standalone=<span class="code-quote">"<span
        class="code-keyword">true</span>"</span>/&gt;
&lt;h:outputLink id=<span class="code-quote">"linkInvoker"</span> value=""
              onclick="O$('form1:conf').setConfirmationTexts('Delete selected items?',

                                       'Click Yes to delete selected items',
                                       'Yes', 'No');
                O$('form1:conf').runConfirmedFunction(function(){deleteSelectedItems();});
                <span class="code-keyword">return</span> <span class="code-keyword">false</span>;"&gt;
  &lt;h:outputText value=<span class="code-quote">"Remove"</span>/&gt;
&lt;/h:outputLink&gt;
</pre>
    </div>
</div>

<h4><a name="Confirmation2.x-ConfiguringthePresentation"></a>Configuring the Presentation</h4>

<p>To set the size for the <b><cite>Confirmation</cite></b> component, use the <b>width</b> and <b>height</b>
    attributes, which you can set in pixels, centimeters, etc. By default, the <b><cite>Confirmation</cite></b>
    component has the width of 275 px and its height is defined by the content.</p>

<p>By default, the <b><cite>Confirmation</cite></b> component is displayed as a modal window in the center of the
    visible area of the page. There are a number of ways to specify the location of a <b><cite>Confirmation</cite></b>
    component:</p>
<ul>
    <li>Use the <b>left</b> and <b>top</b> attributes to locate the <b><cite>Confirmation</cite></b> component relative
        to the upper-left corner of the document or an absolutely positioned immediate container. You should indicate
        the number of pixels for both attributes without writing <i>"px"</i> or similar units. Note that the <b><cite>Confirmation</cite></b>
        component has absolute position and its left and top CSS style properties have the same effect as for any HTML
        element with absolute position.
    </li>
    <li>Use the <b>alignToInvoker</b> boolean attribute to align the <b><cite>Confirmation</cite></b> component with the
        component calling it. If the <b><cite>Confirmation</cite></b> is aligned with the component it was called from
        (invoker), it is displayed right under this component. Note that if you use the <b>alignToInvoker</b> attribute,
        the <b>for</b> and <b>event</b> attributes should be specified too. It is important that the invoker and the <b><cite>Confirmation</cite></b>
        component should not be placed in different containers with absolute positions.
    </li>
</ul>


<h4><a name="Confirmation2.x-SettingtheDisplayBehavior"></a>Setting the Display Behavior</h4>

<p>There are two ways to close the confirmation dialog besides choosing between one of the OK/Cancel buttons or pressing
    the "close" caption button:</p>
<ul class="alternate" type="square">
    <li>The user can press the Esc button to close the dialog, which is identical to choosing the "Cancel" option. This
        behavior can be turned off by setting the <b>hideOnEsc</b> attribute to <i>false</i>.
    </li>
    <li>It is possible to let the user close the dialog (and thus implicitly chosing the "Cancel" option) by clicking
        outside of the dialog. This behavior is turned off by default, and can be turned on by setting the <b>hideOnOuterClick</b>
        attribute to <i>"true"</i>.
    </li>
</ul>


<p><a name="Confirmation2.x-Draggable"></a><br>
    The <b><cite>Confirmation</cite></b> component can be dragged around the page. By default, the dragging feature is
    turned off. You can enable it with the <b>draggable</b> attribute. </p>

<p>It is possible to restrict the area where the draggable confirmation window can be moved using the <b>containment</b>
    attribute. This attribute can take the following values:</p>
<ul class="alternate" type="square">
    <li><i>"document"</i> – doesn't allow to move the window across document's boundaries;</li>
    <li><i>"viewport"</i> – doesn't allow to move the window out of the current viewport (the currently visible portion
        of the document);
    </li>
    <li><i>"containingBlock"</i> – doesn't allow to move the window out of its containing block (the nearest parent node
        which has its <tt>position</tt> CSS property equal to <tt>"absolute"</tt> or <tt>"relative"</tt>;
    </li>
    <li><i>"#clientSideId"</i>, where the clientSideId part is an arbitrary client-side element id – doesn't allow to
        move the window out of the element with the specified id.
    </li>
</ul>


<p>In the example below, the <b><cite>Confirmation</cite></b> component is aligned with the <u><i>Delete</i></u> button
    and has the width of 250 px. It can be dragged by the mouse. If the user clicks outside of the
    <b><cite>Confirmation</cite></b> component, it is closed with no action executed.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:confirmation id=<span class="code-quote">"conf"</span>
                <span class="code-keyword">for</span>=<span class="code-quote">"button1"</span>
                width=<span class="code-quote">"250px"</span>
                alignToInvoker=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                draggable=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                hideOnOuterClick=<span class="code-quote">"<span class="code-keyword">true</span>"</span>/&gt;
&lt;input id=<span class="code-quote">"button1"</span>
       type=<span class="code-quote">"button"</span>
       value=<span class="code-quote">"Delete"</span>
       onclick=<span class="code-quote">"deleteSelectedItems()"</span>/&gt;
</pre>
    </div>
</div>

<h4><a name="Confirmation2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>You can define a style for the <b><cite>Confirmation</cite></b> component when it is in the normal and rollover
    states with the <b>style</b>, <b>styleClass</b>, <b>rolloverStyle</b>, and <b>rolloverStyleClass</b> attributes. If
    you want to apply styles for a specific of the <b><cite>Confirmation</cite></b> component, use the following
    attributes:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Part of Confirmation</th>
            <th class="confluenceTh"> Attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Title bar</td>
            <td class="confluenceTd"><b>captionStyle</b>, <b>captionClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Area where instructions are located</td>
            <td class="confluenceTd"><b>contentStyle</b>, <b>rolloverContentStyle</b>, <b>contentClass</b>, <b>rolloverContentClass</b>
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"> Area where the icon is located</td>
            <td class="confluenceTd"><b>iconAreaStyle</b>, <b>rolloverIconAreaStyle</b>, <b>iconAreaClass</b>, <b>rolloverIconAreaClass</b>
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"> Area where the buttons are located</td>
            <td class="confluenceTd"><b>buttonAreaStyle</b>, <b>rolloverButtonAreaStyle</b>, <b>buttonAreaClass</b>, <b>rolloverButtonAreaClass</b>
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p>The following example shows the styles defined for all the parts of the <b><cite>Confirmation</cite></b> component:
</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">captionStyle=<span class="code-quote">"border:2px solid red;"</span>
contentStyle=<span class="code-quote">"border:2px solid blue;"</span>
iconAreaStyle=<span class="code-quote">"border:2px solid orange;"</span>
buttonAreaStyle=<span class="code-quote">"border:2px solid green;"</span>
</pre>
    </div>
</div>
<p>And here is the result:</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/Confirmation%202.x/Confirmation_areas.gif"
        style="border: 0px solid black"></span></p>

<p>By using the <b>modalLayerStyle</b> and <b>modalLayerClass</b> attributes, you can also apply a style to the visible
    part of the page which is not covered by the <b><cite>Confirmation</cite></b> component.</p>

<h4><a name="Confirmation2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <b><cite>Confirmation</cite></b> component supports a set of standard client-side events that can be customized
    to alter the component's behavior. These are <b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>,
    <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>, <b>onkeydown</b>, <b>onkeypress</b>,
    <b>onkeyup</b>.</p>

<h4><a name="Confirmation2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>The <b><cite>Confirmation</cite></b> component supports the following client-side API. All of them are described in
    the sections <a href="#Confirmation2.x-InvokingtheConfirmation">Invoking the Confirmation</a> and <a
            href="#Confirmation2.x-CustomizingtheContentArea">Customizing the Content Area</a>:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>runConfirmedFunction(func)</tt></td>
            <td class="confluenceTd"> Runs the function that is specified in the <b>func</b> parameter.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setTexts(headerText, detailsText, yesButtonText, noButtonText)</tt></td>
            <td class="confluenceTd"> Sets the main instruction, supplementary text, buttons text for the <b><cite>Confirmation</cite></b>
                component.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p>In addition to these functions, the <b><cite>Confirmation</cite></b> component supports all the functions of the
    <b><cite>PopupLayer</cite></b> component.</p>