<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#Spinner2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#Spinner2.x-BasicConfiguration">Basic Configuration</a></li>
        <li><a href="#Spinner2.x-SpecifyingtheNumberFormat">Specifying the Number Format</a></li>
        <li><a href="#Spinner2.x-CustomizingAppearance">Customizing Appearance</a></li>
        <li><a href="#Spinner2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#Spinner2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <cite>Spinner</cite> component is an input field for entering numbers, which consists of a text
    field and the attached increase/decrease buttons.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/spinner/1-main.png"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/spinner/" class="external-link" rel="nofollow">Online
        Demo</a></p>

<h4><a name="Spinner2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#Spinner2.x-BasicConfiguration">Integer and floating point numbers support</a></li>
    <li><a href="#Spinner2.x-SpecifyingtheNumberFormat">Customizing number formatting options</a></li>
    <li><a href="#Spinner2.x-BasicConfiguration">Specifing allowed range and step</a></li>
    <li><a href="#Spinner2.x-BasicConfiguration">Displaying prompt text</a></li>
    <li><a href="#Spinner2.x-CustomizingAppearance">Flexible style and appearance customization</a></li>
    <li><a href="#Spinner2.x-BasicConfiguration">Keyboard support</a></li>
</ul>


<h4><a name="Spinner2.x-BasicConfiguration"></a>Basic Configuration</h4>

<p>To add the Spinner component to the page, use the <u>&lt;o:spinner&gt;</u> tag. The API for this tag is very
    similar to that of the standard <u>&lt;h:inputText&gt;</u> component. The edited value can be specified using
    the <b>value</b> attribute that corresponds to selected number, which can either be specified as a literal
    number value, or be as a value binding expression that references a <tt>java.lang.Number</tt> type value or one
    any of its subtypes, as well as the primitive number types (<tt>int</tt>, <tt>float</tt>, <tt>double</tt>, etc.)
    Here's a simple example of defining the spinner component:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:spinner value=<span class="code-quote">"#{SpinnerBean.quantity}"</span> /&gt;
</pre>
    </div>
</div>

<p>This displays a <tt>Spinner</tt> component where the user can enter a number manually, and use the
    increase/decrease buttons on the field's right or press Up/Down keys to increase or decrease the currently
    entered value. By default, the step by which the value is increased and decreased is <i>1</i> though it can be
    changed using the <b>step</b> attribute. By default, the field doesn't restrict the range of numbers that can be
    specified in the <cite>Spinner</cite> component. Though you can specify minimum and/or maximum values using the
    <b>minValue</b> and <b>maxValue</b> attributes respectively.</p>

<p>Here's an example of declaring a <cite>Spinner</cite> field that allows specifying a floating point number in
    range 0..1 with a step of 0.1:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:spinner value=<span class="code-quote">"#{AjaxSettings.transparency}"</span> minValue=<span
        class="code-quote">"0"</span> maxValue=<span class="code-quote">"1"</span> step=<span
        class="code-quote">"0.1"</span>/&gt;
</pre>
    </div>
</div>

<p>If minimum/maximum values are specified, it's possible to turn on the "cycled" mode for the <cite>Spinner</cite>
    by assigning <i>true</i> to the <b>cycled</b> attribute, which means that if the value reaches the specified
    minimum/maximum and an attempt to decrease/increase the value is made, the value "flips" to the other end of the
    range, e.g. maximum value is selected when decreasing a minimal value.</p>

<p>It's possible to allow the user change <cite>Spinner</cite> field's value only by using the increase/decrease
    buttons (or Up/Down keys) and prohibit the expclicit value typing by assigning <i>false</i> to the
    <b>typingAllowed</b>
    attribute.</p>

<p>You can specify the prompt text for the <cite>Spinner</cite> component using the <b>promptText</b> attribute.<br>
    The prompt text is a label or short instruction displayed inside the <cite>Spinner</cite> component. The
    specified text will be shown to the user while the value of the <cite>Spinner</cite> component is empty and
    disappear once user types something into the <cite>SuggestionField</cite> or it gets input focus. You can
    customize the styles of the prompt text by using the <b>promptTextStyle</b> and <b>promptTextClass</b>
    attributes.</p>

<p>Like any JSF <cite>UIInput</cite> component, the <cite>Spinner</cite> component supports the standard
    <b>validator</b>,
    <b>required</b>, <b>immediate</b> and <b>disabled</b> attributes. For more information about them, see
    JavaServer Faces specification (section "EditableValueHolder").</p>

<h4><a name="Spinner2.x-SpecifyingtheNumberFormat"></a>Specifying the Number Format</h4>

<p>The <cite>Spinner</cite> component supports configuring number format to display a number. It is also assumed
    that the same number format is used by the user when typing a number.<br>
    To specify the number format for the <cite>Spinner</cite> component the stardard JSF <u>
        &lt;f:convertNumber&gt;</u> tag can be used (please refer to the <a
            href="http://java.sun.com/javaee/javaserverfaces/1.2/docs/api/javax/faces/convert/NumberConverter.html"
            class="external-link" rel="nofollow"><tt>NumberConverter</tt></a> class documentation for more
    information).</p>

<p>The <u>&lt;f:convertNumber&gt;</u> tag provides a range of options for customizing the appearance of numeric
    data, for instance it allows to specify number pattern using the syntax rules specified by <tt>java.text.DecimalFormat</tt>.<br>
    The following examples demonstrate formating number using the <b>pattern</b> and <b>type</b> attribues:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:spinner value=<span class="code-quote">"#{SpinnerBean.discount}"</span> step=<span
        class="code-quote">"0.5"</span> maxValue=<span class="code-quote">"500"</span>
    minValue=<span class="code-quote">"0"</span> style=<span class="code-quote">"width: 80px;"</span>&gt;
   &lt;f:convertNumber pattern=<span class="code-quote">"€ 00.000"</span> locale=<span class="code-quote">"de"</span>/&gt;
&lt;/o:spinner&gt;
</pre>
    </div>
</div>
<p>The result spinner will look as follows: <span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/spinner/2-currencyPattern.gif"
        style="border: 0px solid black"></span></p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:spinner value=<span class="code-quote">"#{SpinnerBean.rate}"</span> step=<span
        class="code-quote">"0.01"</span>
    maxValue=<span class="code-quote">"1"</span> minValue=<span class="code-quote">"0"</span> style=<span
            class="code-quote">"width: 60px;"</span>&gt;
    &lt;f:convertNumber locale=<span class="code-quote">"en"</span> type=<span class="code-quote">"percent"</span>/&gt;
&lt;/o:spinner&gt;
</pre>
    </div>
</div>
<p>The browser will display it as follows: <span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/spinner/3-percentType.gif"
        style="border: 0px solid black"></span></p>

<p>Please note that <b>maxFractionDigits</b>, <b>maxIntegerDigits</b>, <b>minFractionDigits</b>,
    <b>minIntegerDigits</b> attributes are not supported currently. Only an instance of <tt>NumberFormat</tt> can be
    specified as a converter for the spinner.</p>

<h4><a name="Spinner2.x-CustomizingAppearance"></a>Customizing Appearance</h4>

<p>The <b>buttonAlignment</b> attribute lets you specify whether the increase/decrease buttons are positioned to the
    right or to the left of the component. This attribute can take the <i>"right"</i> or <i>"left"</i> values only.
    The default location of the button is to the right of the input field.</p>

<p>You can apply styles for any part of the <cite>Spinner</cite> component, both when it's in the normal and
    rollover states. The table below lists all of the styling attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Part of component</th>
            <th class="confluenceTh"> Style/class attributes</th>
            <th class="confluenceTh"> Rollover style/class attributes</th>
            <th class="confluenceTh"> Focused style/class attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> The entire <cite>Spinner</cite> component</td>
            <td class="confluenceTd"><b>style</b>/<b>styleClass</b></td>
            <td class="confluenceTd"><b>rolloverStyle</b>/<b>rolloverClass</b></td>
            <td class="confluenceTd"><b>focusedStyle</b>/<b>focusedClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Input field</td>
            <td class="confluenceTd"><b>fieldStyle</b>/<b>fieldClass</b></td>
            <td class="confluenceTd"><b>rolloverFieldStyle</b>/<b>rolloverFieldClass</b></td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Increase/decrease buttons</td>
            <td class="confluenceTd"><b>buttonStyle</b>/<b>buttonClass</b></td>
            <td class="confluenceTd"><b>rolloverButtonStyle</b>/<b>rolloverButtonClass</b></td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Pressed increase/decrease button</td>
            <td class="confluenceTd"><b>pressedButtonStyle</b>/<b>pressedButtonClass</b></td>
            <td class="confluenceTd"> N/A</td>
            <td class="confluenceTd"> N/A</td>
        </tr>
        <tr>
            <td class="confluenceTd"><cite>Spinner</cite> in disabled state</td>
            <td class="confluenceTd"><b>disabledStyle</b>/<b>disabledClass</b></td>
            <td class="confluenceTd"> N/A</td>
            <td class="confluenceTd"> N/A</td>
        </tr>
        </tbody>
    </table>
</div>


<p>The following attributes allow customizing the button images:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>increaseButtonImageUrl</b> , <b>decreaseButtonImageUrl</b></td>
            <td class="confluenceTd"> Images for increase/decrease buttons.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>disabledIncreaseButtonImageUrl</b>, <b>disabledDecreaseButtonImageUrl</b>
            </td>
            <td class="confluenceTd"> Buttons for increase/decrease buttons in case of disabled <cite>Spinner</cite>.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>Like the HTML &lt;input&gt; tag, <u>&lt;o:spinner&gt;</u> supports the <b>title</b>, <b>tabindex</b>, and <b>accesskey</b>
    attributes. These attributes are rendered for a nested input field of the <cite>DropDownField</cite> component.
</p>

<h4><a name="Spinner2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>Spinner</cite> component supports all of the usual client-side event attributes applicable for all
    field components like the standard <u>&lt;h:inputText/&gt;</u>, such as <b>onclick</b>, <b>ondblclick</b>, <b>onkeypress</b>,
    <b>onfocus</b>, etc. Note that besides the standard functionality of the <b>onchange</b> attribute of being
    fired when the changed field loses focus, the <b>onchange</b> attribute is also fired when the value is
    incremented/decremented with <cite>Spinner</cite>'s buttons or keyboard Up/Down keys.</p>

<h4><a name="Spinner2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <cite>Spinner</cite> component are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getValue()</tt></td>
            <td class="confluenceTd"> Returns the currently edited value or <i>null</i> if no number is currently
                entered.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setValue(value)</tt></td>
            <td class="confluenceTd"> Sets the current value for the Spinner component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>increaseValue()</tt></td>
            <td class="confluenceTd"> Increases the current <cite>Spinner</cite>'s value by the current <b>step</b>
                value, which is identical to pressing the increase button.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>decreaseValue()</tt></td>
            <td class="confluenceTd"> Increases the current <cite>Spinner</cite>'s value by the current <b>step</b>
                value, which is identical to pressing the decrease button.
            </td>
        </tr>
        </tbody>
    </table>
</div>
</div>