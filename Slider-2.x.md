<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#Slider2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#Slider2.x-BasicConfiguration">Basic Configuration</a></li>
        <li><a href="#Slider2.x-SpecifyingtheNumberFormat">Specifying the Number Format</a></li>
        <li><a href="#Slider2.x-CustomizingAppearance">Customizing Appearance</a></li>
        <li><a href="#Slider2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#Slider2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <cite>Slider</cite> component is an input component for entering numbers, which consists of drag
    handle, bar, ticks and ticks labels, text field and increase/decrease buttons, which can add-on.</p>

<p><span class="image-wrap" style="">
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/slider/main.png"
     style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/slider/" class="external-link" rel="nofollow">Online Demo</a></p>


<h4><a name="Slider2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#Slider2.x-BasicConfiguration">Integer and floating point numbers support</a></li>
    <li><a href="#Slider2.x-SpecifyingtheNumberFormat">Customizing number formatting options</a></li>
    <li><a href="#Slider2.x-BasicConfiguration">Specifing allowed range and step</a></li>
    <li><a href="#Slider2.x-CustomizingAppearance">Flexible style and appearance customization</a></li>
    <li><a href="#Slider2.x-BasicConfiguration">Keyboard support</a></li>
</ul>


<h4><a name="Slider2.x-BasicConfiguration"></a>Basic Configuration</h4>

<p>To add the Slider component to the page, use the <u>&lt;o:slider&gt;</u> tag. The API for this tag is very similar to
    that of the standard <u>&lt;h:inputText&gt;</u> component. The edited value can be specified using the <b>value</b>
    attribute that corresponds to selected number, which can either be specified as a literal number value, or be as a
    value binding expression that references a <tt>java.lang.Number</tt> type value or one any of its subtypes, as well
    as the primitive number types (<tt>int</tt>, <tt>float</tt>, <tt>double</tt>, etc.). When you set <b>value</b>
    attribute drag handle of slider display this value on the range between minimal and maximal values, which could be
    setted by <b>minValue</b> and <b>maxValue</b> attributes. Here's a simple example of defining the spinner component:
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:slider value=<span class="code-quote">"#{SliderBean.volumeLevel}"</span> /&gt;
</pre>
    </div>
</div>
<p>This displays a <tt>Slider</tt> component with ticks over the slider bar, handle shows value, control buttons and
    text field are not rendered. You can use the keyboard: press Up/Down,&nbsp; Right/Left, "+" / "-" keys to increase
    or decrease the current value, if you press Home/End key current value will be assigned to minimal/maximal value .
    By default, the step by which the value is increased and decreased is <i>5</i> though it can be changed using the
    <b>minorTickSpacing</b> attribute.</p>

<p>Here's an example of declaring a <cite>Slider</cite>&nbsp; that allows specifying a floating point number in range
    0..1 with a step of 0.1:</p>


<pre>
&lt;o:slider value=<span>"#{AjaxSettings.transparency}"</span> minValue=<span>"0"</span>
          maxValue=<span>"1"</span> minorTickSpacing=<span>"0.1"</span>/&gt;
</pre>

<p>A <tt>Slider</tt> component has big and small ticks. Big ticks has labels which has the same type as value of slider.
    You can specify distance between two big ticks by <b>majorTickSpacing</b> attribute, and distance between two small
    ticks by <b>minorTickSpacing</b> attribute.</p>

<p>It's possible to allow the user change <cite>Slider</cite> value by using the increase/decrease buttons (keyboard
    keys). To do it all you need them visible by assigning <i>true</i> to the <b>controlButtonsVisible</b> attribute .
    Also there is opportunity to display <cite>Slider</cite> value by input text field or even change value by typing in
    this field. Text field of&nbsp; <cite>Slider</cite> has three states which are specified by <b>typingAllowed</b>
    attribute. By default <b>typingAllowed</b> attribute is assigned to <i>off</i>. If it's assigned to <i>readOnly</i>
    text field is displayed but user can't input any text to it, if it's assigned to <i>writeEnabled</i> then user car
    type in it.</p>

<p>Here's an example of declaring a <cite>Slider</cite> that allows typing:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:slider textFieldState=<span class="code-quote">"writeEnabled"</span>/&gt;
</pre>
    </div>
</div>

<p><cite>Slider</cite>'s bar can be like a button. This option available if <b>barCanChangeValue</b> is assigned to <i>true</i>.
    When you click on the bar handle move in a one step towards the mouse position.</p>

<p><cite>Slider</cite> could by discrete and continuous. By default it discrete, that's means <cite>Slider</cite> value
    couldn't lie between to small ticks, and continuous means that <cite>Slider</cite> value could be any number limited
    only by the number type between them. This property controlled by <b>snapToTicks</b> attribute, by default is has
    <i>true</i> value.</p>


<p>Like any JSF <cite>UIInput</cite> component, the <cite>Slider</cite> component supports the standard <b>validator</b>,
    <b>required</b>, <b>immediate</b> and <b>disabled</b> attributes. For more information about them, see JavaServer
    Faces specification (section "EditableValueHolder").</p>

<h4><a name="Slider2.x-SpecifyingtheNumberFormat"></a>Specifying the Number Format</h4>

<p>The <cite>Slider</cite> component supports configuring number format to display a number. It is also assumed that the
    same number format is used by the user when typing a number.<br>
    To specify the number format for the <cite>Slider</cite> component the standard JSF <u>&lt;f:convertNumber&gt;</u>
    tag can be used (please refer to the <a
            href="http://java.sun.com/javaee/javaserverfaces/1.2/docs/api/javax/faces/convert/NumberConverter.html"
            class="external-link" rel="nofollow"><tt>NumberConverter</tt></a> class documentation for more information).
</p>

<p>The <u>&lt;f:convertNumber&gt;</u> tag provides a range of options for customizing the appearance of numeric data,
    for instance it allows to specify number pattern using the syntax rules specified by
    <tt>java.text.DecimalFormat</tt>.<br>
    The following examples demonstrate formating number using the <b>pattern</b> and <b>type</b> attribues:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:slider textFieldState=<span class="code-quote">"readOnly"</span>&gt;
      &lt;f:convertNumber pattern=<span class="code-quote">"$ #,##0.0#"</span>/&gt;
&lt;/o:slider&gt;
</pre>
    </div>
</div>

<p>The result slider will look as follows: <span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/slider/2-currencyPattern.gif"
        style="border: 0px solid black"></span></p>

<p>Please note that <b>maxIntegerDigits</b> and <b>minIntegerDigits</b> attributes are not supported currently. Only an
    instance of <tt>NumberFormat</tt> can be specified as a converter for the slider.</p>

<h4><a name="Slider2.x-CustomizingAppearance"></a>Customizing Appearance</h4>

<p>A <tt>Slider</tt> component has two variant of orientation, three types of ticks and ticks labels positioning, two
    direction of increasing the value. To set orientation use <b>orientation</b> attribute and two values:
    <i>horizontal</i> and <i>vertical</i>. By default slider is horizontal oriented. To set type of ticks a ticks labels
    positioning use <b>ticksAlignment</b> attribute and three values: <i>center</i>, <i>leftOrTop</i> and <i>rightOrBottom</i>.
    By default if slider orientation is horizontal ticks will be on the top of slider bar, and <b>ticksAlignment</b>
    attribute has <i>leftOrTop</i> value, if slider has vertical orientation ticks will be on the right side of slider
    bar, and <b>ticksAlignment</b> attribute has <i>rightOrBottom</i> value. If <b>ticksAlignment</b> attribute has <i>center</i>
    value ticks are displayed on both sides of slider bar. Fill direction could be specified by <b>fillDirection</b>
    attribute. If the value of this attribute is <i>fromStart</i> which is default, then when you drag the handle from
    left/bottom to right/top the value increase, if value is <i>fromEnd</i> vice-versa.</p>

<p>Here's an example of declaring a <cite>Slider</cite> which has vertical orientation, center ticks positioning and not
    default fill direction:</p>


<pre>
&lt;o:slider orientation=<span>"vertical"</span> ticksAlignment=<span>"center"</span>
          fillDirection=<span>"fromEnd"</span>/&gt;
</pre>


<p>You can make ticks, ticks labels or bar invisible if assign to <i>true</i> <b>ticksVisible</b>,
    <b>ticksLabelsVisible</b> or <b>barVisible</b> attribute.</p>

<p>A <tt>Slider</tt> component has customized tooltip. By default it's visible, but you can turn it off to assign <i>false</i>
    to <b>tooltipEnabled</b> attribute.</p>

<p>You can apply styles for whole <cite>Slider</cite> component, to the tooltip and to the text field. Also you can
    apply styles for <cite>Slider</cite> when it's in the rollover states. The table below lists all of the styling
    attributes:</p>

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
            <td class="confluenceTd"> The entire <cite>Slider</cite> component</td>
            <td class="confluenceTd"><b>style</b>/<b>styleClass</b></td>
            <td class="confluenceTd"><b>rolloverStyle</b>/<b>rolloverClass</b></td>
            <td class="confluenceTd"><b>focusedStyle</b>/<b>focusedClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Input field</td>
            <td class="confluenceTd"><b>textFieldStyle</b>/<b>textFieldClass</b></td>
            <td class="confluenceTd"> N/A</td>
            <td class="confluenceTd"> N/A</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Tooltip</td>
            <td class="confluenceTd"><b>tooltipStyle</b>/<b>tooltipClass</b></td>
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


<p>The following attributes allow customizing the <cite>Slider</cite> with images:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dragHandleImageUrl</b></td>
            <td class="confluenceTd"> Images for drag handle.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dragHandleDisabledImageUrl</b></td>
            <td class="confluenceTd"> Images for drag handle in case of disabled <cite>Slider</cite>.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dragHandleRolloverImageUrl</b></td>
            <td class="confluenceTd"> Images for drag handle when mouse is over it.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>leftTopButtonImageUrl</b> , <b>rightBottomButtonImageUrl</b></td>
            <td class="confluenceTd"> Images for control buttons.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>leftTopButtonDisabledImageUrl</b>, <b>leftTopButtonDisabledImageUrl</b></td>
            <td class="confluenceTd"> Images for control buttons in case of disabled <cite>Slider</cite>.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>leftTopButtonRolloverImageUrl</b> , <b>rightBottomButtonRolloverImageUrl</b>
            </td>
            <td class="confluenceTd"> Images for control buttons when mouse is over them.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>barImageUrl</b></td>
            <td class="confluenceTd"> Images for bar middle part.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>barDisabledImageUrl</b></td>
            <td class="confluenceTd"> Images for bar middle part in case of disabled <cite>Slider</cite>.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>barStartImageUrl</b></td>
            <td class="confluenceTd"> Images for left/top part of bar.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>barStartDisabledImageUrl</b></td>
            <td class="confluenceTd"> Images for left/top part of bar in case of disabled <cite>Slider</cite>.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>barEndImageUrl</b></td>
            <td class="confluenceTd"> Images for right/bottom part of bar.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>barEndDisabledImageUrl</b></td>
            <td class="confluenceTd"> Images for right/bottom part of bar in case of disabled <cite>Slider</cite>.</td>
        </tr>
        </tbody>
    </table>
</div>


<p>When user change value by not dragging the handle, drag handle move to the new position not at the same time.
    Animation effect is using and <b>transitionPeriod</b> attribute set time of this animation in milliseconds.</p>

<h4><a name="Slider2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>Slider</cite> component supports all of the usual client-side event attributes applicable for all field
    components like the standard <u>&lt;h:inputText/&gt;</u>, such as <b>onclick</b>, <b>ondblclick</b>,
    <b>onkeypress</b>, <b>onfocus</b>, etc. Note that besides the standard functionality of the <b>onchange</b>
    attribute of being fired when dragging of the drag handle is finished, when click on the buttons, on bar, using
    keyboard or enter some char in the text field. Also there are <b>onchanging</b> event and it's fired when the <cite>Slider</cite>'s
    handle is dragging.</p>

<h4><a name="Slider2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <cite>Slider</cite> component are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>    Method    </pre></th>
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
            <td class="confluenceTd"> Sets the current value for the Slider component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>increaseValue()</tt></td>
            <td class="confluenceTd"> Increases the current <cite>Slider</cite>'s value by the current <b>minorTickSpacing</b>
                value, which is identical to pressing the increase button.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>decreaseValue()</tt></td>
            <td class="confluenceTd"> Increases the current <cite>Slider</cite>'s value by the current <b>minorTickSpacing</b>
                value, which is identical to pressing the decrease button.
            </td>
        </tr>
        </tbody>
    </table>
</div>
</div>