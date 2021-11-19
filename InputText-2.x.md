<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#InputText2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#InputText2.x-BasicConfiguration">Basic Configuration</a></li>
        <li><a href="#InputText2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#InputText2.x-ServerSideEventListeners">Server-Side Event Listeners</a></li>
        <li><a href="#InputText2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#InputText2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <cite>InputText</cite> component supports all of the features of the standard JSF InputText
    component and extends it with some additional features like rollover and focused styles and
    prompt
    text (is displayed when component's value is empty).</p>
<p>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/input%20text/inputtext-main.png">
    <br>
    <a href="http://www.openfaces.org/demo/inputtext/" class="external-link" rel="nofollow">Online Demo</a></p>

<h4><a name="InputText2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#InputText2.x-BasicConfiguration">All features of the standard InputText component</a></li>
    <li><a href="#InputText2.x-prompttext">Displaying prompt text</a></li>
    <li><a href="#InputText2.x-CustomizingStyles">Extended styling</a></li>
</ul>


<h4><a name="InputText2.x-BasicConfiguration"></a>Basic Configuration</h4>

<p>The <cite>InputText</cite> component can be added to a page using the <u>&lt;o:inputText&gt;</u> tag. This
    tag is
    just an extended version of the standard <font color="gray">&lt;h:inputText&gt;</font> tag. Therefore, you
    can
    safely replace the standard InputText components with OpenFaces InputText components which gives you an
    additional functionality. Just like in the standard <font color="gray">&lt;h:inputText&gt;</font> the
    <b>value</b> attribute lets you specify the current value of the component.</p>

<p>The following example shows a definition of the <cite>InputText</cite> with the <b>value</b> attribute.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:inputText value=<span class="code-quote">"#{InputTextBean.email}"</span> /&gt;
</pre>
    </div>
</div>
<p><a name="InputText2.x-prompttext"></a><br>
    You can declare the <b>promptText</b> attribute if you'd like to display an auxiliary text when text field's
    value is empty. Here is an example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:inputText value=<span class="code-quote">"#{InputTextBean.email}"</span> promptText=<span
        class="code-quote">"E-mail address"</span>/&gt;
</pre>
    </div>
</div>

<p>And here is the result:<br>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/input%20text/1-promptText.gif"><br
            class="atl-forced-newline">
    Once you focus this component, the prompt text disappears for you to enter the text. If you leave the text
    field
    without entering the text, the prompt will be displayed again.</p>

<p>You can also specify a custom style for the prompt text as described below.</p>

<h4><a name="InputText2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>You can apply styles for the <cite>InputText</cite> component when it's in a normal, focused or rollover
    state.
</p>

<p>The table below lists all style attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>style</b> and <b>styleClass</b></td>
            <td class="confluenceTd"> A style applied to the entire <cite>InputText</cite> component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverStyle</b> and <b>rolloverClass</b></td>
            <td class="confluenceTd"> A style applied to the <cite>InputText</cite> component in the rollover
                state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusedStyle</b> and <b>focusedClass</b></td>
            <td class="confluenceTd"> A style applied to the <cite>InputText</cite> component when it is
                focused.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>promptTextStyle</b> and <b>promptTextClass</b></td>
            <td class="confluenceTd"> A style applied to the prompt text.</td>
        </tr>
        </tbody>
    </table>
</div>

<p>The following example demonstrates the usage of style-related attributes of the <cite>InputText</cite>
    component:
    <br class="atl-forced-newline"></p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:inputText id=<span class="code-quote">"styledInputText"</span>
             style=<span class="code-quote">"background: beige; border: 2px solid brown; color: brown; font-weight: bold;"</span>
             promptText=<span class="code-quote">"E-mail address"</span>
             promptTextStyle=<span class="code-quote">"font-style: italic; color: #7e7e7e;"</span>
             focusedStyle=<span class="code-quote">"border: 2px solid orange;"</span>/&gt;
</pre>
    </div>
</div>

<p>And here is the result:<br>
        <span class="image-wrap" style=""><img
                src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/input%20text/2-promptTextStyle.gif"
                style="border: 0px solid black"></span><br>
    When the user is typing the value, this style is changed to the following:<br>
        <span class="image-wrap" style=""><img
                src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/input%20text/3-inputTextStyle.gif"
                style="border: 0px solid black"></span><br class="atl-forced-newline">
    <br class="atl-forced-newline"></p>

<h4><a name="InputText2.x-ServerSideEventListeners"></a>Server-Side Event Listeners</h4>

<p>Given that the <cite>InputText</cite> component is a <cite>UIInput</cite> component, it can fire <tt>javax.faces.event.ValueChangeEvent</tt>
    just like any other <cite>UIInput</cite> component does. To handle a value change event on the server side,
    the
    <b>valueChangeListener</b> attribute should be used in the same way as for the <cite>HTMLInputText</cite>
    component. You can also add a value change listener to the component by using the <font color="gray">&lt;f:valueChangeListener&gt;</font>
    tag.</p>

<h4><a name="InputText2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>InputText</cite> component supports a set of standard client-side events such as <b>onclick,
    ondblclick, onmousedown, onmouseover, onmouseup, onmouseout, onmousemove, onselect, onchange, onfocus,
    onblur,
    onkeyup, onkeydown, onkeypress. </b></p>

<h4><a name="InputText2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <cite>InputText</cite> component are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd">
                <pre>getValue()</pre>
            </td>
            <td class="confluenceTd"> Returns a text currently entered in the <cite>InputText</cite> component
                on
                which this function is invoked. This function should be used instead of the usual <tt>value</tt>
                field to get a correct result in case when prompt text is used.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd">
                <pre>setValue(text)</pre>
            </td>
            <td class="confluenceTd"> Sets a text for the <cite>InputText</cite> component. This function should
                be
                used instead of the usual <tt>value</tt> field assignment to get correct results in case when
                prompt
                text is used.
            </td>
        </tr>
        </tbody>
    </table>
</div>

