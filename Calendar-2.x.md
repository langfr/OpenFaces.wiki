<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#Calendar2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#Calendar2.x-CreatingtheCalendar">Creating the Calendar</a></li>
        <li><a href="#Calendar2.x-CustomizingtheAppearance">Customizing the Appearance</a></li>
        <li><a href="#Calendar2.x-Implementingi18nSupport">Implementing i18n Support</a></li>
        <li><a href="#Calendar2.x-SpecifyingStyles">Specifying Styles</a></li>
        <li><a href="#Calendar2.x-KeyboardSupport">Keyboard Support</a></li>
        <li><a href="#Calendar2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#Calendar2.x-ServerSideEventListeners">Server-Side Event Listeners</a></li>
        <li><a href="#Calendar2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <b><cite>Calendar</cite></b> component enables the user to select a date from a one-month calendar
                and navigate between months and years. The <b><cite>Calendar</cite></b> component consists of three
                sections: header, body, and footer. The body displays the days of the month in a table. Each column has
                a title displaying a weekday name. Each row represents one week.</p>

<p>The current month and year are displayed in the header. The user can navigate between previous and next
                months or years using <u><i>&lt;&lt;</i></u> and <u><i>&gt;&gt;</i></u> navigation links located in the
                header. It is also possible to select a needed month or year from a drop-down list that appears when the
                user clicks on the text displaying the current month or year.</p>

<p>The <b><cite>Calendar</cite></b>'s footer contains two buttons: <u><i>Today</i></u> and
                <u><i>None</i></u>. Clicking <u><i>Today</i></u> selects the current day and clicking <u><i>None</i></u>
                clears any current date selection.</p>

            <p><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/calendar.gif"
                    style="border: 0px solid black"></span><br>
                <br>
                <a href="http://www.openfaces.org/demo/calendar/" class="external-link" rel="nofollow">Online Demo</a>
            </p>

<h4><a name="Calendar2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#Calendar2.x-DateRanges">Multiple date ranges</a></li>
    <li><a href="#Calendar2.x-Implementingi18nSupport">Built-in i18n support</a></li>
    <li><a href="#Calendar2.x-SpecifyingStyles">Flexible style customization</a></li>
    <li><a href="#Calendar2.x-KeyboardSupport">Keyboard support</a></li>
</ul>


<h4><a name="Calendar2.x-CreatingtheCalendar"></a>Creating the Calendar</h4>

<p>To add the <b><cite>Calendar</cite></b> component to the page, use the <u>&lt;o:calendar&gt;</u> tag. This tag has
    the <b>value</b> attribute that controls a currently selected date. The attribute must be specified as a
    value-binding expression that references a <tt>java.util.Date</tt> instance.</p>

<p>The following example shows a definition of the <b><cite>Calendar</cite></b> with the <b>value</b> attribute.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:calendar value=<span class="code-quote">"#{CalendarBean.selectedDate}"</span> /&gt;
</pre>
    </div>
</div>
<p>Like the JSF <b><cite>UIInput</cite></b> component, the <b><cite>Calendar</cite></b> supports the <b>validator</b>,
    <b>required</b>, <b>immediate</b> and <b>disabled</b> attributes. For more details about these attributes, see
    JavaServer Faces specification (section "EditableValueHolder").</p>

<p><b><cite>Calendar</cite></b> component supports the <b>timeZone</b> attribute that can be used to specify the time
    zone in which to interpret the time information in the date.<br>
    The <b>timeZone</b> attribute can be specified as value binding:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:calendar value=<span
        class="code-quote">"#{CalendarBean.selectedDate}"</span>  timeZone=<span class="code-quote">"#{CalendarBean.timeZone}"</span>/&gt;
</pre>
    </div>
</div>
<p>You can also specify the <b>timeZone</b> attribute as a String that is a timezone ID as described in the javadocs for
    <tt>java.util.TimeZone.getTimeZone()</tt>.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:calendar value=<span
        class="code-quote">"#{CalendarBean.selectedDate}"</span> timeZone=<span class="code-quote">"GMT"</span>/&gt;
</pre>
    </div>
</div>
<p>Please note that when the <b><cite>Calendar</cite></b>'s value is saved on the server, the selected date is used and
    time is set to 00:00:00 in the time zone specified with the <b>timeZone</b> attribute(the server time zone is used
    by default).</p>

<h4><a name="Calendar2.x-CustomizingtheAppearance"></a>Customizing the Appearance</h4>

<p>The first day of the week, which is used by the <b><cite>Calendar</cite></b> component to arrange days by weeks, is
    specified by the <b>firstDayOfWeek</b> attribute. It can take the values from <i>"1"</i> (Sunday) to <i>"7"</i>
    (Saturday). By default, the first day of the week is Sunday.</p>

<p>The labels for the <u><i>Today</i></u> and <u><i>None</i></u> buttons can be customized with the <b>todayText</b> and
    <b>noneText</b> string attributes. In addition, you can specify whether to show the <b><cite>Calendar's</cite></b>
    footer by using a boolean <b>showFooter</b> attribute. By default, it is set to <i>"true"</i>.</p>

<p>The following example shows the use of the above attributes:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:calendar locale=<span class="code-quote">"#{CalendarBean.selectedLocale}"</span>
            todayText=<span class="code-quote">"#{CalendarBean.currentTodayText}"</span>
            noneText=<span class="code-quote">"#{CalendarBean.currentNoneText}"</span>
            /&gt;
</pre>
    </div>
</div>
<p><a name="Calendar2.x-DateRanges"></a><br>
    To mark out a specific group of dates, you can include them into a date range. Dates within such ranges can be
    specifically styled. There can be multiple date ranges within the <b><cite>Calendar</cite></b> component.</p>

<p>The date ranges are defined within the <u>&lt;o:dateRanges&gt;</u> tag. You can specify the actual ranges using:</p>
<ul>
    <li>The <b>value</b> attribute of the <u>&lt;o:dateRanges&gt;</u> tag. For example, when it is unknown or
        database-dependent what date ranges will be created.
    </li>
</ul>


<p>In this case, you must specify the <b>value</b> attribute as a value-binding expression that references a collection
    of <tt>org.openfaces.component.calendar.SimpleDateRange</tt> instances. Using the properties of this class (see the
    table below), you can set the start and end dates of the range and define the look of date ranges in the normal and
    rollover states.</p>
<ul>
    <li>A set of nested <u>&lt;o:simpleDateRange&gt;</u> tags within the <u>&lt;o:dateRanges&gt;</u> tag. For example,
        when you already know what date ranges will be used.
    </li>
</ul>


<p>In this case, to delimit date ranges and specify their styles, use the attributes of the <u>
    &lt;o:simpleDateRange&gt;</u> tag, which correspond exactly to the properties of the <tt>SimpleDateRange</tt> class:
</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Properties</th>
            <th class="confluenceTh"> Type</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>fromDate</b></td>
            <td class="confluenceTd"> Date</td>
            <td class="confluenceTd"> Required. The start date of the range.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>toDate</b></td>
            <td class="confluenceTd"> Date</td>
            <td class="confluenceTd"> Required. The end date of the range.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dayStyle</b></td>
            <td class="confluenceTd">&nbsp;</td>
            <td class="confluenceTd"> A style used for each date cell in the range.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverDayStyle</b></td>
            <td class="confluenceTd">&nbsp;</td>
            <td class="confluenceTd"> A style used for each date cell in the range when the mouse is over this cell.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p>Note that you can combine the <b>value</b> attribute and <u>&lt;o:simpleDateRange&gt;</u> tag(s) of the <u>&lt;o:dateRanges&gt;</u>
    tag to create date ranges.</p>

<p>If you want to apply one and the same style to all the date ranges (in the normal and rollover states) in the
    <b><cite>Calendar</cite></b> component, use the <b>dayStyle</b> and <b>rolloverDayStyle</b> attributes of the <u>
        &lt;o:dateRanges&gt;</u> tag.</p>

<p>You can customize a style for a selected date, both in the normal and rollover states, using the following attributes
    of the <u>&lt;o:dateRanges&gt;</u> and <u>&lt;o:simpleDateRange&gt;</u> tags:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attributes</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>selectedDayStyle</b> and <b>selectedDayClass</b></td>
            <td class="confluenceTd"> A style used for a selected date.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverSelectedDayStyle</b> and <b>rolloverSelectedDayClass</b></td>
            <td class="confluenceTd"> A style used for a selected date in the rollover state.</td>
        </tr>
        </tbody>
    </table>
</div>

<p>Additionally, the <u>&lt;o:dateRanges&gt;</u> tag provides attributes to define disabled days within and outside date
    ranges. Disabled dates cannot be selected by the user.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Type</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>disableIncludes</b></td>
            <td class="confluenceTd"> boolean</td>
            <td class="confluenceTd"> Determines whether dates in the ranges are disabled or not. By default, it is <i>"false"</i>.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>disableExcludes</b></td>
            <td class="confluenceTd"> boolean</td>
            <td class="confluenceTd"> Determines whether dates outside the ranges are disabled or not. By default, it is
                <i>"true"</i>.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p>In the example below, date ranges are defined by the <b>value</b> attribute. The ranges are styled and days outside
    them are enabled:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:calendar&gt;
  &lt;o:dateRanges value=<span class="code-quote">"#{DateManager.myRanges}"</span>
                dayStyle=<span class="code-quote">"background: green; color: yellow;"</span>
                rolloverDayStyle=<span class="code-quote">"background: yellow; color: green;"</span>
                disableExcludes=<span class="code-quote">"<span class="code-keyword">false</span>"</span>/&gt;
&lt;/o:calendar&gt;
</pre>
    </div>
</div>
<p>The following example shows date ranges defined by the <u>&lt;o:simpleDateRange&gt;</u> tag. The ranges have
    different styles applied.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:calendar value=<span class="code-quote">"#{DateManager.introductionFromDate}"</span>
            selectedDayStyle=<span class="code-quote">"color: #0033CC; background: #00CCFF;"</span>&gt;
  &lt;o:dateRanges&gt;
    &lt;o:simpleDateRange fromDate=<span class="code-quote">"#{CalendarBean.introductionFromDate}"</span>

                       toDate=<span class="code-quote">"#{CalendarBean.introductionToDate}"</span>
                       dayStyle=<span class="code-quote">"color: #0033CC; background: #00CCFF;"</span>/&gt;
    &lt;o:simpleDateRange fromDate=<span class="code-quote">"#{CalendarBean.lecturesFromDate}"</span>
                       toDate=<span class="code-quote">"#{CalendarBean.lecturesToDate}"</span>
                       dayStyle=<span class="code-quote">"color: #006600; background: #ADE9CB;"</span>/&gt;
    &lt;o:simpleDateRange fromDate=<span class="code-quote">"#{CalendarBean.practiceFromDate}"</span>
                       toDate=<span class="code-quote">"#{CalendarBean.practiceToDate}"</span>
                       dayStyle=<span class="code-quote">"color: #FF9900; background: #FFFFCC;"</span>/&gt;
    &lt;o:simpleDateRange fromDate=<span class="code-quote">"#{CalendarBean.examinationFromDate}"</span>
                       toDate=<span class="code-quote">"#{CalendarBean.examinationToDate}"</span>
                       dayStyle=<span class="code-quote">"color: #CC0000; background: #FFB9B9;"</span>/&gt;
  &lt;/o:dateRanges&gt;
&lt;/o:calendar&gt;
</pre>
    </div>
</div>

<h4><a name="Calendar2.x-Implementingi18nSupport"></a>Implementing i18n Support</h4>

<p>The <b><cite>Calendar</cite></b> component uses the weekday and month names obtained from the
    <tt>java.util.Locale</tt> specified by its <b>locale</b> attribute. By default, the client's locale is used, so the
    names of the month and weekdays are displayed in the language specified as a local language on the client.</p>

<p>You can specify the <b>locale</b> attribute as a value-binding expression that references a <tt>java.util.Locale</tt>
    instance or as a String in "ll_CC_vv" format, where:</p>
<ul>
    <li>ll specify the language - lowercase two-letter ISO-639 code.</li>
    <li>CC specify the country - uppercase two-letter ISO-3166 code (optional).</li>
    <li>vv specify the variant - vendor and browser specific code (optional).</li>
</ul>


<p>In the following example, French is used as a local language and France is used as a local country.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:calendar value=<span class="code-quote">"#{DateManager.selectedDate}"</span>
    firstDayOfWeek=<span class="code-quote">"1"</span>
    locale=<span class="code-quote">"fr_FR"</span>/&gt;
</pre>
    </div>
</div>

<h4><a name="Calendar2.x-SpecifyingStyles"></a>Specifying Styles</h4>

<p>Different parts of the <b><cite>Calendar</cite></b> component as well as individual date cells can be styled. Use the
    following style attributes to define how a particular part of the <b><cite>Calendar</cite></b> component will look
    in the normal and rollover states.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Part of component</th>
            <th class="confluenceTh"> Style attributes</th>
            <th class="confluenceTh"> Rollover style attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire component</td>
            <td class="confluenceTd"><b>style</b> and <b>styleClass</b></td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Calendar header (with the drop-down list)</td>
            <td class="confluenceTd"><b>headerStyle</b> and <b>headerClass</b></td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Calendar body</td>
            <td class="confluenceTd"><b>bodyStyle</b> and bodyClass</td>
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
            <td class="confluenceTd"> Current (today) date</td>
            <td class="confluenceTd"><b>todayStyle</b> and <b>todayClass</b></td>
            <td class="confluenceTd"><b>rolloverTodayStyle</b> and <b>rolloverTodayClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Disabled dates</td>
            <td class="confluenceTd"><b>disabledDayStyle</b> and <b>disabledDayClass</b></td>
            <td class="confluenceTd"><b>rolloverDisabledDayStyle</b> and <b>rolloverDisabledDayClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Weekend dates</td>
            <td class="confluenceTd"><b>weekendDayStyle</b> and <b>weekendDayClass</b></td>
            <td class="confluenceTd"><b>rolloverWeekendDayStyle</b> and <b>rolloverWeekendDayClass</b></td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="Calendar2.x-KeyboardSupport"></a>Keyboard Support</h4>

<p>The selected date in the <b><cite>Calendar</cite></b> component can be controlled with keyboard when it has a
    keyboard focus with the Left/Right/Up/Down keys to move the selection within a month and PgUp/PgDown keys to move
    the selection between months. The <b><cite>Calendar</cite></b> can be made non-focusable and thus not having
    keyboard control by assigning <i>false</i> to its <b>focusable</b> attribute. The look of
    <b><cite>Calendar</cite></b> in the focused state can be customized with the <b>focusedStyle</b>/<b>focusedClass</b>
    attributes.</p>

<h4><a name="Calendar2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <b><cite>Calendar</cite></b> component supports following client-side events:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Event name</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onchange</b></td>
            <td class="confluenceTd"> Occurs when the user changes a selected date.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onperiodchange</b></td>
            <td class="confluenceTd"> Component-specific event that occurs on first load of the <b><cite>Calendar</cite></b>
                component and then when the user changes months or years.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="Calendar2.x-ServerSideEventListeners"></a>Server-Side Event Listeners</h4>

<p>The <b><cite>Calendar</cite></b> component has the <b>valueChangeListener</b> attribute. This attribute is a method
    binding expression that must reference a method that accepts a <tt>javax.faces.event.ValueChangeEvent</tt>. <tt>ValueChangeListener</tt>
    for the <b><cite>Calendar</cite></b> component works the same way as for standard UIInput components. You can also
    add a value change listener to the component by using the <u>&lt;f:valueChangeLisneter&gt;</u> tag.</p>

<h4><a name="Calendar2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <b><cite>Calendar</cite></b> component are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getSelectedDate()</tt></td>
            <td class="confluenceTd"> Gets a selected date from the <b><cite>Calendar</cite></b> component on which this
                function is invoked. This function returns a JavaScript object of <tt>Date</tt> type.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setSelectedDate(date)</tt></td>
            <td class="confluenceTd"> Sets a date for the <b><cite>Calendar</cite></b> component. The <b>date</b>
                parameter is a JavaScript object of <tt>Date</tt> type.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>focus()</tt></td>
            <td class="confluenceTd"> Gives the keyboard focus to the component on which this method is invoked.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>blur()</tt></td>
            <td class="confluenceTd"> Removes the keyboard focus from the component on which this method is invoked.
            </td>
        </tr>
        </tbody>
    </table>
</div>