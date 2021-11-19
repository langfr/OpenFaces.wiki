<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#DateChooser2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#DateChooser2.x-CreatingtheDateChooser">Creating the DateChooser</a></li>
        <li><a href="#DateChooser2.x-SpecifyingtheDateFormat">Specifying the Date Format</a></li>
        <li><a href="#DateChooser2.x-CustomizingtheAppearance">Customizing the Appearance</a></li>
        <li><a href="#DateChooser2.x-UsingStyles">Using Styles</a></li>
        <li><a href="#DateChooser2.x-KeyboardSupport">Keyboard Support</a></li>
        <li><a href="#DateChooser2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#DateChooser2.x-ServerSideEventListeners">Server-Side Event Listeners</a></li>
        <li><a href="#DateChooser2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <b><cite>DateChooser</cite></b> component enables the user to enter a date either by typing it in the
                text field or selecting it from the drop-down calendar. With internationalization support, a selected
                date can be displayed in different date formats and languages. The appearance of virtually every element
                of the <b><cite>DateChooser</cite></b> component can be customized.</p>

<p><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/DateChooser%202.x/dateChooser_closed.gif"
                    style="border: 0px solid black"></span></p>

<p><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/DateChooser%202.x/dateChooser.gif"
                    style="border: 0px solid black"></span><br>
<a href="http://www.openfaces.org/demo/datechooser/" class="external-link" rel="nofollow">Online
                    Demo</a></p>


<h4><a name="DateChooser2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#DateChooser2.x-CustomizingtheAppearance">Built-in <b><cite>Calendar</cite></b></a></li>
    <li><a href="#DateChooser2.x-SpecifyingtheDateFormat">i18n support</a></li>
    <li><a href="#DateChooser2.x-SpecifyingtheDateFormat">Various date formats</a></li>
    <li>Flexible <a href="#DateChooser2.x-UsingStyles">style</a> and <a href="#DateChooser2.x-CustomizingtheAppearance">appearance</a>
        customization
    </li>
    <li><a href="#DateChooser2.x-KeyboardSupport">Keyboard support</a></li>
</ul>


<h4><a name="DateChooser2.x-CreatingtheDateChooser"></a>Creating the DateChooser</h4>

<p>To add the <b><cite>DateChooser</cite></b> component to the page, use the <u>&lt;o:dateChooser&gt;</u> tag. This tag
    has the <b>value</b> attribute that controls a currently selected date. The attribute must be a value-binding
    expression that references a <tt>java.util.Date</tt> instance.</p>

<p>Like the JSF <b><cite>UIInput</cite></b> component, the <b><cite>DateChooser</cite></b> supports the <b>validator</b>,
    <b>required</b>, <b>immediate</b> and <b>disabled</b> attributes. However, it does not support <b>converter</b>
    attribute. For more details about these attributes, see JavaServer Faces specification (section
    "EditableValueHolder").</p>

<p>It's possible to implement a scenario, when a date can be selected only from drop-down calendar using <b>typingAllowed</b>
    attribute. By default it has a value of <i>"true"</i>. To disable the possibility of manual date entering directly
    into <b><cite>DateChooser</cite></b>'s input field just set <b>typingAllowed</b> attribute to <i>"false"</i>.</p>

<p><b><cite>DateChooser</cite></b> component supports the <b>timeZone</b> attribute that can be used to specify the time
    zone in which to interpret the time information in the date.<br>
    The <b>timeZone</b> attribute can be specified as value binding:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dateChooser value=<span class="code-quote">"#{DateManager.toDate}"</span>  timeZone=<span
        class="code-quote">"#{DateManager.timeZone}"</span>/&gt;
</pre>
    </div>
</div>
<p>You can also specify the <b>timeZone</b> attribute as a String that is a timezone ID as described in the javadocs for
    <tt>java.util.TimeZone.getTimeZone()</tt>.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dateChooser value=<span class="code-quote">"#{DateManager.toDate}"</span> timeZone=<span
        class="code-quote">"GMT"</span>/&gt;
</pre>
    </div>
</div>
<p>Please note that when the <b><cite>DateChooser</cite></b>'s value is saved on the server, the selected date is used
    and time is set to 00:00:00 in the time zone specified with the <b>timeZone</b> attribute(the server time zone is
    used by default).</p>

<p>Note that in order to change the width of <b><cite>DateChooser</cite></b>, you can use the ordinary width CSS
    property when customizing its style with the <b>style</b>/<b>styleClass</b> properties, but in order for width to be
    applied properly, the appropriate CSS property declaration should be marked as <tt>!important</tt>, like this:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dateChooser ... style=<span class="code-quote">"width: 100px !important"</span>/&gt;
</pre>
    </div>
</div>

<h4><a name="DateChooser2.x-SpecifyingtheDateFormat"></a>Specifying the Date Format</h4>

<p>The <b><cite>DateChooser</cite></b> component uses a specific date format to display dates. It is also assumed that
    the same date format is used by the user when typing a date. The date format can either be specified by the <b>pattern</b>
    attribute or be derived from the <b>locale</b> and <b>dateFormat</b> attributes.</p>

<p>The <b>pattern</b> string attribute specifies the date format with the pattern similar to that in the <tt>java.text.SimpleDateFormat</tt>
    class. Note that the <b><cite>DateChooser</cite></b> component supports only <i>"d"</i>, <i>"M"</i>, <i>"y"</i> and
    <i>"E"</i> pattern letters, which represent the components of the date. Please also note that in order for the
    <b><cite>DateChooser</cite></b> component to work correctly you should specify day, month and year parameters in the
    <b>pattern</b> attribute.</p>

<p>The following example shows a pattern according to which a date, for example, 11 June 2005 will be formatted to <i>"6/11/05,
    Sat"</i> (if the default locale is U.S.):</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dateChooser value=<span class="code-quote">"#{DateManager.toDate}"</span>
    pattern=<span class="code-quote">"M/d/yy, EEE"</span>/&gt;
</pre>
    </div>
</div>
<p>If no pattern is specified, the date format is derived from the locale used by the <b><cite>DateChooser</cite></b>
    based on the <b>dateFormat</b> attribute. By default, the <b><cite>DateChooser</cite></b> uses the client's locale,
    but it can also be explicitly specified by the <b>locale</b> attribute. You must specify it as a value-binding
    expression that references a <tt>java.util.Locale</tt> instance or as a String in "ll_CC_vv" format, where:</p>
<ul>
    <li>ll specify the language - lowercase two-letter ISO-639 code</li>
    <li>CC specify the country - uppercase two-letter ISO-3166 code (optional)</li>
    <li>vv specify the variant - vendor and browser specific code (optional)</li>
</ul>


<p>The <b>dateFormat</b> attribute defines which of the predefined date formats for a given locale should be used. It
    can take the following values: <i>"short"</i>, <i>"medium"</i>, <i>"long"</i>, <i>"full"</i>. The default value is
    <i>"medium"</i>.</p>

<p>In this example, the date format for the <b><cite>DateChooser</cite></b> is set to <i>"full"</i>, which means that if
    the locale is U.S., the date format is <i>"dddd, MMMM dd, yyyy"</i>.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dateChooser value=<span class="code-quote">"#{DateManager.toDate}"</span>
    dateFormat=<span class="code-quote">"full"</span>/&gt;
</pre>
    </div>
</div>
<p>If the user enters an invalid value, the <b><cite>DateChooser</cite></b> component shows a validation error message.
    Conversion is triggered on the <b>onchange</b> event and failed conversion does not block page submission. The error
    message is shown with the <b><cite>FloatingIconMessage</cite></b> component by default. You can add your own
    component, for example a OpenFaces-supplied <b><cite>Message</cite></b> component. For more information about
    validation messages, see <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Validation-Framework-2.x">Validation
        Framework</a> documentation). At the moment, convertion errors are shown only if the client-side validation is
    turned on.</p>

<p>You can use the <b><cite>javax.faces.convert.DateTimeConverter.CONVERSION</cite></b> property from
    Messages.properties to localize a conversion error message. For more details about message bundles, see <a
            href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Validation-Framework-2.x">Validation Framework</a>
    documentation.</p>

<h4><a name="DateChooser2.x-CustomizingtheAppearance"></a>Customizing the Appearance</h4>

<p>You can customize the appearance of any part of the <b><cite>DateChooser</cite></b> component. For example, to change
    the image of the button that opens the drop-down calendar, use the <b>buttonImageUrl</b> attribute. If you want to
    change the appearance of the calendar, use the attributes that are passed to the inner <b><cite>Calendar</cite></b>
    component. The <b>firstDayOfWeek</b> attribute lets you define the first day of the week within the calendar.</p>

<p>Also, you can change the default <u><i>Today</i></u> and <u><i>None</i></u> labels by using the <b>todayText</b> and
    <u><i>noneText</i></u> attributes. In addition, you can specify whether&nbsp;to show
    the&nbsp;<b><cite>Calendar's</cite></b> footer by using a&nbsp;boolean <b>showFooter</b> attribute. For more details
    about the <b><cite>Calendar</cite></b> component, see <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Calendar-2.x">Calendar
        documentation</a>.</p>

<p>In this example, the first day of the week is Sunday. French is used as a local language and France is used as a
    local country for the calendar.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dateChooser value=<span class="code-quote">"#{DateManager.toDate}"</span>
    buttonImageUrl=<span class="code-quote">"/customButton.gif"</span>
    firstDayOfWeek=<span class="code-quote">"1"</span>
    locale=<span class="code-quote">"fr_FR"</span>
    todayText=<span class="code-quote">"Aujourd'hui"</span>
    noneText=<span class="code-quote">"Aucun"</span>/&gt;
</pre>
    </div>
</div>
<p>Like the HTML &lt;input&gt; tag, <u>&lt;o:dateChooser&gt;</u> supports the <b>title</b>, <b>tabindex</b> and <b>accesskey</b>
    attributes. These attributes are rendered for a nested input field of the <b><cite>DateChooser</cite></b> component.
</p>

<h4><a name="DateChooser2.x-UsingStyles"></a>Using Styles</h4>

<p>You can define styles for the entire <b><cite>DateChooser</cite></b> component and its individual parts. To apply a
    style for the <b><cite>DateChooser</cite></b>, use the <b>style</b>, <b>styleClass</b>, <b>focusedStyle</b>, <b>focusedClass</b>,
    <b>rolloverStyle</b>, and <b>rolloverClass</b> attributes. To customize a style for the drop-down button in the
    normal, rollover, and pressed states, use the <b>buttonStyle</b>, <b>buttonClass</b>, <b>rolloverButtonStyle</b>,
    <b>rolloverButtonClass</b>, <b>pressedButtonStyle</b>, and <b>pressedButtonClass</b> attributes, respectively. To
    customize a style for the text field in the normal and rollover states, use the <b>fieldStyle</b>, <b>fieldClass</b>,
    <b>rolloverFieldStyle</b>, and <b>rolloverFieldClass</b> attributes, respectively. To change the icon of the button,
    use the <b>buttonImageUrl</b> attribute.</p>

<p>Styles for the calendar within the <b><cite>DateChooser</cite></b> component are defined the same way as for the
    <b><cite>Calendar</cite></b> component. The table below lists all the style attributes for customizing the
    appearance of the calendar, selected and current dates, weekends, etc.</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Part of calendar</th>
            <th class="confluenceTh"> Style attributes</th>
            <th class="confluenceTh"> Rollover style attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire calendar</td>
            <td class="confluenceTd"><b>calendarStyle</b> and <b>calendarClass</b></td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Calendar header (and the drop-down list)</td>
            <td class="confluenceTd"><b>headerStyle</b> and <b>headerClass</b></td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Calendar footer</td>
            <td class="confluenceTd"><b>footerStyle</b> and <b>footerClass</b></td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Row with weekday names</td>
            <td class="confluenceTd"><b>daysHeaderStyle</b> and <b>daysHeaderClass</b></td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> All dates</td>
            <td class="confluenceTd"><b>dayStyle</b> and <b>dayClass</b></td>
            <td class="confluenceTd"><b>rolloverDayStyle</b> and <b>rolloverDayClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Dates of the inactive month</td>
            <td class="confluenceTd"><b>inactiveMonthDayStyle</b> and <b>inactiveMonthDayClass</b></td>
            <td class="confluenceTd"><b>rolloverInactiveMonthDayStyle</b> and <b>rolloverInactiveMonthDayClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Selected date</td>
            <td class="confluenceTd"><b>selectedDayStyle</b> and <b>selectedDayClass</b></td>
            <td class="confluenceTd"><b>rolloverSelectedDayStyle</b> and <b>rolloverSelectedDayClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Current date</td>
            <td class="confluenceTd"><b>todayStyle</b> and <b>todayClass</b></td>
            <td class="confluenceTd"><b>rolloverTodayStyle</b> and <b>rolloverTodayClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Weekends</td>
            <td class="confluenceTd"><b>weekendDayStyle</b> and <b>weekendDayClass</b></td>
            <td class="confluenceTd"><b>rolloverWeekendDayStyle</b> and <b>rolloverWeekendDayClass</b></td>
        </tr>
        </tbody>
    </table>
</div>

<p>Because of the variety of styles for calendar of the <b><cite>DateChooser</cite></b> component, some style
    definitions may overlap. To avoid any style conflict, please keep in mind that <b>selectedDayStyle</b> has the
    highest priority, followed by <b>todayStyle</b>, <b>inactiveMonthDayStyle</b>, <b>weekendDayStyle</b>, and <b>dayStyle</b>
    having the lowest priority.</p>

<h4><a name="DateChooser2.x-KeyboardSupport"></a>Keyboard Support</h4>

<p>When using the <b><cite>DateChooser</cite></b> component with keyboard, besides just typing in the desired date, you
    can open the drop-down calendar by pressing the Down key and selecting the date with the Left/Right/Up/Down keys to
    move the selection within a month and PgUp/PgDown keys to move the selection between months. When the selection is
    done, you can press the Enter key to apply the selection into the <b><cite>DateChooser</cite></b>'s field, or the
    Esc key to close the calendar popup without applyng the selected date. The look of <b><cite>DateChooser</cite></b>
    in the focused state can be customized with the <b>focusedStyle</b>/<b>focusedClass</b> attributes.</p>

<h4><a name="DateChooser2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <b><cite>DateChoser</cite></b> component supports the following standard client-side events: <b>onkeypress</b>,
    <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmousemove</b>, <b>onmouseout</b>, <b>onmouseup</b>,
    <b>onfocus</b>, <b>onblur</b>, <b>onkeydown</b>, <b>onkeyup</b> and <b>onchange</b> event which occurs when the user
    changes a date.</p>

<h4><a name="DateChooser2.x-ServerSideEventListeners"></a>Server-Side Event Listeners</h4>

<p>The <b><cite>DateChooser</cite></b> component has the <b>valueChangeListener</b> attribute. This attribute is a
    method-binding expression that must reference a method that accepts the <tt>javax.faces.event.ValueChangeEvent
        parameter</tt>. <tt>ValueChangeListener</tt> for the <b><cite>DateChooser</cite></b> works the same way as for
    the standard <b><cite>UIInput</cite></b> components. You can also add a value change listener to the component by
    using the <u>&lt;f:valueChangeListener&gt;</u> tag.</p>

<h4><a name="DateChooser2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <b><cite>DateChooser</cite></b> component are listed in the following table:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getSelectedDate()</tt></td>
            <td class="confluenceTd"> Gets a selected date from the <b><cite>DateChooser</cite></b> component on which
                this method is invoked. This function returns a JavaScript object of <tt>Date</tt> type.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setSelectedDate(date)</tt></td>
            <td class="confluenceTd"> Sets a date for the <b><cite>DateChooser</cite></b> component on which this method
                is invoked. The <b>date</b> parameter is a JavaScript object of <tt>Date</tt> type.
            </td>
        </tr>
        </tbody>
    </table>
</div>