<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#DayTable2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#DayTable2.x-BasicConfiguration">Basic Configuration</a></li>
        <ul>
            <li><a href="#DayTable2.x-ConfiguringDisplayedEvents">Configuring Displayed Events</a></li>
            <li><a href="#DayTable2.x-Specifying%22ReservedTime%22Events">Specifying "Reserved Time" Events</a></li>
            <li><a href="#DayTable2.x-AddingDaySwitcher">Adding Day Switcher</a></li>
            <li><a href="#DayTable2.x-AddingEditingCapability">Adding Editing Capability</a></li>
        </ul>
        <li><a href="#DayTable2.x-ChangingEditingOptions">Changing Editing Options</a></li>
        <li><a href="#DayTable2.x-HandlingLargeDatasets">Handling Large Datasets</a></li>
        <li><a href="#DayTable2.x-ShowingaMultiResourceTimetable">Showing a Multi-Resource Timetable</a></li>
        <li><a href="#DayTable2.x-HeaderandFooter">Header and Footer</a></li>
        <li><a href="#DayTable2.x-NavigationBetweenDays">Navigation Between Days</a></li>
        <ul>
            <li><a href="#DayTable2.x-The%7B%7BDaySwitcher%7D%7DComponent">The <tt>DaySwitcher</tt> Component</a></li>
            <ul>
                <li><a href="#DayTable2.x-SpecifyingDateFormatfor%7B%7BDaySwitcher%7D%7D">Specifying Date Format for
                    <tt>DaySwitcher</tt></a></li>
                <li><a href="#DayTable2.x-CustomizingAppearanceof%7B%7BDaySwitcher%7D%7D">Customizing Appearance of <tt>DaySwitcher</tt></a>
                </li>
            </ul>
        </ul>
        <li><a href="#DayTable2.x-Internationalization">Internationalization</a></li>
        <li><a href="#DayTable2.x-AppearanceCustomization">Appearance Customization</a></li>
        <ul>
            <li><a href="#DayTable2.x-CustomizingTimeScale">Customizing Time Scale</a></li>
            <li><a href="#DayTable2.x-TimeColumnCustomization">Time Column Customization</a></li>
            <li><a href="#DayTable2.x-CustomizingEventAppearance">Customizing Event Appearance</a></li>
            <li><a href="#DayTable2.x-%22ReservedTime%22EventsAppearance">"Reserved Time" Events Appearance</a></li>
            <li><a href="#DayTable2.x-CustomizingEventActionBar">Customizing Event Action Bar</a></li>
            <li><a href="#DayTable2.x-CustomizingEventDeletionConfirmation">Customizing Event Deletion Confirmation</a>
            </li>
            <li><a href="#DayTable2.x-AttachingAdditionalEventAreas">Attaching Additional Event Areas</a></li>
            <li><a href="#DayTable2.x-DisplayingEventPreview">Displaying Event Preview</a></li>
            <li><a href="#DayTable2.x-CustomizingEffects">Customizing Effects</a></li>
        </ul>
        <li><a href="#DayTable2.x-CustomizingEventEditor">Customizing Event Editor</a></li>
        <ul>
            <li><a href="#DayTable2.x-EventEditorDialog">Event Editor Dialog</a></li>
            <li><a href="#DayTable2.x-EventEditorPage">Event Editor Page</a></li>
            <li><a href="#DayTable2.x-CustomEventEditor">Custom Event Editor</a></li>
        </ul>
        <li><a href="#DayTable2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p><b><cite>DayTable</cite></b> is a component that allows displaying and editing schedule of events for a
    day. Each event has a start time, end time, event name, description and other fields. Although
    <b><cite>DayTable</cite></b>
    shows events for one day at a time, it is possible to change current day thus making it possible to
    specify a timetable for an arbitrary period of time. There is also the possibility to show timetable for
    multiple resources, for example the schedule of tasks for several people.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/DayTable%202.x/daytable.png"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/daytable/" class="external-link" rel="nofollow">Online Demo</a>
</p>


<h4><a name="DayTable2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li>Editable/read-only mode</li>
    <li>Auto-saving changes with Ajax</li>
    <li>Multi-resource timetables</li>
    <li>Event time and duration editing with drag&amp;drop</li>
    <li>Embedding custom content areas</li>
    <li>Support for custom event actions</li>
    <li>Support for reserved-time events</li>
    <li>Customizable event editors</li>
    <li>Customizable time-scale</li>
    <li>Support for large data sets</li>
    <li>Flexible appearance customization</li>
</ul>


<h4><a name="DayTable2.x-BasicConfiguration"></a>Basic Configuration</h4>


<h5><a name="DayTable2.x-ConfiguringDisplayedEvents"></a>Configuring Displayed Events</h5>

<p>The <b><cite>DayTable</cite></b> component can be added to a page using the <u>&lt;o:dayTable&gt;</u> tag. In order
    to get the simplest <b><cite>DayTable</cite></b> working you just need to specify the <b>events</b> attribute. This
    attribute should be specified as a value binding expression that refers a collection or array of
    <tt>TimetableEvent</tt> instances (or <tt>ReservedTimeEvent</tt> instances as described in the <a
            href="#DayTable2.x-Specifying%22ReservedTime%22Events">Specifying "Reserved Time" Events</a> section below).
    The <tt>TimetableEvent</tt> class specifies the parameters for a single event in a timetable:</p>
<ul>
    <li><tt>id: String</tt>. This should be a unique value that identifies this event in the whole timetable for all
        days.
    </li>
    <li><tt>resourceId: String</tt>. Specifies Id of a resource that this event belongs to if a timetable is set for
        displaying multiple resources. See <a href="#DayTable2.x-ShowingaMultiResourceTimetable">Showing a
            Multi-Resource Timetable</a>.
    </li>
    <li><tt>start: Date</tt>. Event start time. This is a required property.</li>
    <li><tt>end: Date</tt>. Event end time. This is a required property.</li>
    <li><tt>name: String</tt>. Event name. It is displayed in the top row of the appropriate event rectangle in a
        timetable.
    </li>
    <li><tt>description: String</tt>. Event description. It is displayed under event name of the appropriate event
        rectangle.
    </li>
    <li><tt>color: Color</tt>. Events can be displayed in different colors in order to make it possible to highlight
        separation onto different event types, priorities, or other characteristics. This property can be <i>null</i>,
        which will display the event using a default color (see the <a href="#DayTable2.x-CustomizingEventAppearance">Customizing
            Event Appearance</a> section).
    </li>
    <li><tt>customProperties: Map&lt;String, Object&gt;</tt>. Allows adding custom named properties to events for
        client-side access.
    </li>
</ul>


<p>Although <b><cite>DayTable</cite></b> component displays events for one day at a time, it allows changing the current
    day thus making it possible to edit timetable for an arbitrary number of days. For this reason you should just
    provide events for all days through the <b>events</b> attribute, and the component will automatically separate these
    events onto days. It is also possible to avoid loading the whole data in case of dealing with large amounts of data,
    see the <a href="#DayTable2.x-HandlingLargeDatasets">Handling Large Datasets</a> section for details.</p>

<p>Here's the simplest <b><cite>DayTable</cite></b> declaration that displays the specified events:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dayTable events=<span class="code-quote">"#{MyBean.timetableEvents}"</span>/&gt;
</pre>
    </div>
</div>
<p>The backing bean class for <tt>MyBean</tt> should have the following method:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> List getTimetableEvents() {
  List events = retrieveEvents(); <span class="code-comment">// <span class="code-keyword">this</span> should <span
            class="code-keyword">return</span> a list of TimetableEvent instances
</span>  <span class="code-keyword">return</span> events;
}
</pre>
    </div>
</div>
<p>This code displays a read-only timetable. In order to make it editable, you should specify the means by which the
    changes can be saved as described in the <a href="#DayTable2.x-AddingEditingCapability">Adding Editing
        Capability</a> section below.</p>

<h5><a name="DayTable2.x-Specifying%22ReservedTime%22Events"></a>Specifying "Reserved Time" Events</h5>

<p>Besides the usual events that commonly specify various activities, such as meetings, work periods, etc., there's also
    a special type of events called reserved time events that doesn't have <tt>name</tt>, <tt>description</tt> and <tt>color</tt>
    fields and which cannot be edited or removed. These events can be represented with instances of class <tt>ReservedTimetableEvent</tt>
    and they have the following fields: <tt>id</tt>, <tt>resourceId</tt>, <tt>start</tt>, <tt>end</tt>, <tt>customProperties</tt>.
    These events can be included in the displayed event list along with the usual events, and they are meant to be used
    for displaying the time intervals that shouldn't normally be occupied by normal events, e.g. launch breaks, etc.</p>

<h5><a name="DayTable2.x-AddingDaySwitcher"></a>Adding Day Switcher</h5>

<p>You can add the interface that allows the user to view and switch the currently displayed day by placing the <u>&lt;o:daySwitcher&gt;</u>
    component into the <b>"header"</b> facet of <u>&lt;o:dayTable&gt;</u> tag. Here's a simple example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dayTable events=<span class="code-quote">"#{TimeTableBean.events}"</span>&gt;
  &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
    &lt;o:daySwitcher/&gt;
  &lt;/f:facet&gt;
&lt;/o:dayTable&gt;
</pre>
    </div>
</div>

<p>Please see the details in the <a href="#DayTable2.x-HeaderandFooter">Header and Footer</a> and <a
        href="#DayTable2.x-NavigationBetweenDays">Navigation Between Days</a> sections below.</p>

<h5><a name="DayTable2.x-AddingEditingCapability"></a>Adding Editing Capability</h5>

<p>The editing capability can be added by specifying the <b>timetableChangeListener</b> attribute of <u>&lt;o:dayTable&gt;</u>
    tag. This attribute should be declared as a value binding expression that refers to a method with one parameter of
    <tt>TimetableChangeEvent</tt> type. This method will be invoked to save changes made by the user. The <tt>TimetableChangeEvent</tt>
    class has the following methods that can be used to identify the changes that need to be saved:</p>
<ul>
    <li><tt>getAddedEvents()</tt> – returns a non-null array of <tt>TimetableEvent</tt> instances that should be added
        to the database. Note that adding an event to the database will in most cases be accompanied with generating an
        ID for this event. Be sure to assign these new IDs to the appropriate event instances in the passed collection
        to ensure the correct functionality of <b><cite>DayTable</cite></b> component.
    </li>
    <li><tt>getEditedEvents()</tt> – returns a non-null array of <tt>TimetableEvent</tt> instances whose changes should
        be updated in the database.
    </li>
    <li><tt>getRemovedEventIds()</tt> – returns a non-null array of event Ids that should be removed from the database.

        <blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
            Be sure to assign an ID for all events returned by the <tt>getAddedEvents()</tt> method.
        </blockquote>

        <p>Here's an example of declaring an editable <b><cite>DayTable</cite></b> that uses the second approach:</p>

        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dayTable
    events=<span class="code-quote">"#{MyBean.timetableEvents}"</span>
    timetableChangeListener=<span class="code-quote">"#{MyBean.processTimetableChanges}"</span>/&gt;
</pre>
            </div>
        </div>
        <p>And here's how <tt>processTimetableChanges</tt> method is implemented:</p>

        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> void processTimetableChanges(TimetableChangeEvent tce) {
  TimetableEvent[] addedEvents = tce.getAddedEvents();
  <span class="code-keyword">for</span> (TimetableEvent event : addedEvents) {
    <span class="code-object">String</span> eventId = addEvent(event);
    event.setId(eventId);
  }

  TimetableEvent[] editedEvents = tce.getChangedEvents();
  <span class="code-keyword">for</span> (TimetableEvent event : editedEvents) {
    updateEvent(event);
  }

  <span class="code-object">String</span>[] removedEventIds = tce.getRemovedEventIds();
  <span class="code-keyword">for</span> (<span class="code-object">String</span> eventId : removedEventIds) {
    removeEvent(eventId);
  }
}
</pre>
            </div>
        </div>
        <p>The <b><cite>DayTable</cite></b> component also has an <b>editable</b> attribute that specifies whether the
            editing capability is turned on. This attribute is set to <i>true</i> by default.</p></li>
</ul>


<h4><a name="DayTable2.x-ChangingEditingOptions"></a>Changing Editing Options</h4>

<p>It is possible to customize various parameters of event editing behavior by adding a <u>&lt;o:timetableEditingOptions&gt;</u>
    tag inside of the <u>&lt;o:dayTable&gt;</u> tag.</p>

<p>By default the <b><cite>DayTable</cite></b> component automatically saves each change on the fly with Ajax. Though
    this functionality can be changed by specifying the <b>autoSaveChanges</b> attribute to <i>false</i>. Turning auto
    saving changes off will make the <b><cite>DayTable</cite></b> handle changes like any other editable component – the
    changes will be saved along with the nearest form submission. Regardless of whether auto saving functionality is
    used or not, the same mechanism for saving the changes is used as described in the previous section.</p>

<p>The default duration for new events is 30 minutes. This default value can be changed by specifying the <b>defaultEventDuration</b>
    attribute. This attribute specifies the number of minutes as an integer number.</p>

<p>It is possible to disable changing event duration by assigning <i>"false"</i> to the <b>eventDurationEditable</b>
    attribute. In addition, you can disable moving events from one resource to another by assigning <i>"false"</i> to
    the <b>eventResourceEditable</b> attribute.</p>

<p>By default the user can create any configuration of events even if time spans of events overlap. Though it is
    possible to disable an ability to create overlapped events by assigning <i>false</i> to the <b>overlappedEventsAllowed</b>
    attribute. Note that will only prevent creating overlapped events by using the <b><cite>DayTable</cite></b>'s
    editing capabilities, but it won't prevent displaying overlapped events if such events are provided through the
    component's data model.</p>

<h4><a name="DayTable2.x-HandlingLargeDatasets"></a>Handling Large Datasets</h4>

<p>If a component should deal with large sets of data, you can minimize the data loaded by the <b><cite>DayTable</cite></b>
    using the <b>preloadedEvents</b> attribute. It can take on of the two values:</p>
<ul class="alternate" type="square">
    <li><i>"all"</i> (the default value) – specifies that <b><cite>DayTable</cite></b> will preload all of the events
        for all days. Having all events preloaded has a benefit of quick switching between days, since no data should be
        retrieved from the server when selecting another day. Though this can be a problem in case of very large sets of
        data since this would require transferring large amounts of data over the network, which would affect page load
        time.
    </li>
    <li><i>"none"</i> – specifies that only the events that need to be displayed are loaded from the server, which
        minimizes the page load time and makes it independent from the set of data. The data for other days in loaded
        with Ajax automatically when the user switches between days.
    </li>
</ul>


<p>Since the second mode loads data in portions, some additional logic should be implemented in the data retrieval
    method – the method that is bound to the <b>events</b> attribute of <u>&lt;o:dayTable&gt;</u> tag. When a <b><cite>DayTable</cite></b>
    with <b>preloadedEvents</b> of <i>"none"</i> invokes the data retrieval method, it assigns the two request-scope
    variables named <tt>startTime</tt> and <tt>endTime</tt> of type <tt>java.util.Date</tt>, which specify the time
    range for which events should be returned. All events which at least partially intersect the time period specified
    with these variables should be returned.</p>

<p>Here's a simple example of defining the <b><cite>DayTable</cite></b> that loads events on demand as the user switches
    the days:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dayTable
      events=<span class="code-quote">"#{MyBean.timetableEvents}"</span>
      preloadedNodes=<span class="code-quote">"none"</span> /&gt;
...

<span class="code-keyword">public</span> List getTimetableEvents() {
  Date startTime = Faces.<span class="code-keyword">var</span>(<span class="code-quote">"startTime"</span>, Date.class);
  Date endTime = Faces.<span class="code-keyword">var</span>(<span class="code-quote">"endTime"</span>, Date.class);
  List events = retrieveEventsInRange(startTime, endTime);
  <span class="code-keyword">return</span> events;
}
</pre>
    </div>
</div>

<h4><a name="DayTable2.x-ShowingaMultiResourceTimetable"></a>Showing a Multi-Resource Timetable</h4>

<p>It is possible to configure a <b><cite>DayTable</cite></b> component to display a timetable for multiple resources.
    In this case the <b><cite>DayTable</cite></b> is displayed in multiple columns, one column per resource. Each
    resource has an independent schedule, and this mode can be thought of as multiple schedules for the same day
    displayed on the same timetable for convenience. As an added benefit it's possible to move events between the
    resources. The multi-resource mode can be turned on by declaring the <b>resources</b> attribute of the
    <u>dayTable</u> tag. This attribute should be declared as a value binding expression that refers to a collection or
    array of <tt>TimetableResource</tt> instances. The <tt>TimetableResource</tt> class defines parameters for a single
    resource displayed in a timetable:</p>
<ul>
    <li><tt>id: String</tt>. This is a unique Id that identifies the resource.</li>
    <li><tt>name: String</tt>. The resource name displayed in <b><cite>DayTable</cite></b>'s headers and editors.</li>
    <li><tt>object: String</tt>. An optional resource object that can be helpful when configuring custom resource header
        components.
    </li>
</ul>


<p>It is possible to specify the custom resource header components by specifying the <b>"resourceHeader"</b> facet for
    the <u>dayTable</u> tag. The component specified in this facet will be rendered in the resource column header cells.
    The declaration of the "resourceHeader" component can use the "resource" request-scope variable that refers to an
    instance of <tt>TimetableResource</tt> that corresponds to the currently rendered resource header.</p>

<p>Here's an example of defining the multi-resource <b><cite>DayTable</cite></b> with custom resource headers displayed
    with a <b><cite>GraphicText</cite></b> component.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dayTable events=<span class="code-quote">"#{MyBean.timetableEvents}"</span>&gt;
  &lt;f:facet name=<span class="code-quote">"resourceHeader"</span>&gt;
    &lt;o:graphicText direction=<span class="code-quote">"15"</span> value=<span
            class="code-quote">"#{resource.name}"</span> style=<span class="code-quote">"font-family: Arial; font-size: 14pt;"</span>/&gt;
  &lt;/f:facet&gt;
&lt;/o:dayTable/&gt;
</pre>
    </div>
</div>

<h4><a name="DayTable2.x-HeaderandFooter"></a>Header and Footer</h4>

<p>The DayTable component has the header and footer areas that are displayed as the top and the bottom of the day table.
    The content of these areas can be specified with the <b>"header"</b> and <b>"footer"</b> facets of the <u>&lt;o:dayTable&gt;</u>
    tag. The styles for these areas can also be customized using corresponding <b>headerStyle</b>/<b>headerClass</b> and
    <b>footerStyle</b>/<b>footerClass</b> attributes.</p>

<p>As described in the <a href="#DayTable2.x-ShowingaMultiResourceTimetable">Showing a Multi-Resource Timetable</a>
    section, the <b><cite>DayTable</cite></b> can also contain an additional header row that displays resource names.
    The style for this row can be customized with the <b>resourceHeadersRowStyle</b>/<b>resourceHeadersRowClass</b>
    attributes, and the style of the line that separates resource header row from events area can be specified with the
    <b>resourceHeadersRowSeparator</b> attribute, which is specified as the CSS <tt>border</tt> property but without the
    <tt>"border:"</tt> prefix, for example <i>"1px solid gray"</i>.</p>

<h4><a name="DayTable2.x-NavigationBetweenDays"></a>Navigation Between Days</h4>

<p>The DayTable component provides interface for switching the selected day. The navigation can be implemented using the
    exposed client side API that contains functions to swicth DayTable to next/previous day, for today or on any
    particular date (please refer to <a href="#DayTable2.x-ClientSideAPI">Client-Side API</a> section for more
    information). <br>
    Another way to enable navigation in the <b><cite>DayTable</cite></b> is <b><cite>DaySwitcher</cite></b> component.
</p>

<h5><a name="DayTable2.x-The%7B%7BDaySwitcher%7D%7DComponent"></a>The <tt>DaySwitcher</tt> Component</h5>

<p>The <b><cite>DaySwitcher</cite></b> component is denoted by the <u>&lt;o:daySwitcher&gt;</u> tag. It can be placed
    within the <b><cite>DayTable</cite></b> component, inside its <b>"header"</b> and <b>"footer"</b> facets or
    somewhere else on the page.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dayTable id=<span class="code-quote">"conferenceSchedule"</span> events=<span
        class="code-quote">"#{TimeTableBean.events}"</span>&gt;
  &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
    &lt;o:daySwitcher/&gt;
  &lt;/f:facet&gt;
&lt;/o:dayTable&gt;
</pre>
    </div>
</div>
<p>The code above will produce the following output in the browser:<br>
    <span class="image-wrap" style=""><img
            src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/DayTable%202.x/daySwictherDefault.gif"
            style="border: 0px solid black"></span></p>

<p>In case when <u>&lt;o:daySwitcher&gt;</u> specified outside of day table the <b>for</b> attribute should point to id
    of the corresponding <u>&lt;o:dayTable&gt;</u>.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:daySwitcher <span class="code-keyword">for</span>=<span class="code-quote">"conferenceSchedule"</span>/&gt;
</pre>
    </div>
</div>

<h6><a name="DayTable2.x-SpecifyingDateFormatfor%7B%7BDaySwitcher%7D%7D"></a>Specifying Date Format for
    <tt>DaySwitcher</tt></h6>

<p>The <b><cite>DaySwitcher</cite></b> component provides ability to specify date format to display selected date. <br>
    The <b>pattern</b> attribute specifies the date format with the pattern similar to that in the <tt>java.text.SimpleDateFormat</tt>
    class. Note that the <b><cite>DaySwitcher</cite></b> component supports only <i>"d"</i>, <i>"M"</i>, <i>"y"</i> and
    <i>"E"</i> pattern letters, which represent the components of the date. If an empty string is specified as pattern
    the corresponding text won't be displayed.<br>
    If no pattern is specified the <b>dateFormat</b> attribute can be used to set day format. It can take the following
    values: <i>"short"</i>, <i>"medium"</i>, <i>"long"</i>, <i>"full"</i> and defines which of the predefined date
    formats should be used (default value is "long").<br>
    Similar attributes <b>upperPattern</b> and <b>upperDateFormat</b> for upper text format customization.</p>

<p>Here's examples of defining date format for <b><cite>DaySwitcher</cite></b>.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:daySwitcher <span class="code-keyword">for</span>=<span
        class="code-quote">"dayTable"</span> pattern=<span class="code-quote">"MMMM, dd"</span> upperPattern=<span
        class="code-quote">"yyyy"</span>/&gt;
&lt;o:daySwitcher <span class="code-keyword">for</span>=<span class="code-quote">"dayTable"</span> dateFormat=<span
            class="code-quote">"medium"</span> upperPattern=""/&gt;
</pre>
    </div>
</div>

<h6><a name="DayTable2.x-CustomizingAppearanceof%7B%7BDaySwitcher%7D%7D"></a>Customizing Appearance of
    <tt>DaySwitcher</tt></h6>

<p>Besides the standard <b>style</b> and <b>styleClass</b> attributes <b><cite>DaySwitcher</cite></b> provides ability
    to set <b>rolloverStyle</b> and <b>rolloverClass</b> attributes. It is also possible to customize appearance of
    buttons using the following attributes:</p>


    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"><u><i>Next</i></u> button attributes</th>
            <th class="confluenceTh"><u><i>Previous</i></u> button attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>nextButtonStyle</b>/<b>nextButtonClass</b></td>
            <td class="confluenceTd"><b>previousButtonStyle</b>/<b>previousButtonClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>nextButtonRolloverStyle</b>/<b>nextButtonRolloverStyle</b></td>
            <td class="confluenceTd"><b>previousButtonRolloverStyle</b>/<b>previousButtonRolloverClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>nextButtonPressedStyle</b>/<b>nextButtonPressedClass</b></td>
            <td class="confluenceTd"><b>previousButtonPressedStyle</b>/<b>previousButtonPressedClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>nextButtonImageUrl</b></td>
            <td class="confluenceTd"><b>previousButtonImageUrl</b></td>
        </tr>
        </tbody>
    </table>

        <p>and text using next attributes:</p>

<table class="confluenceTable">
    <tbody>
    <tr>
        <th class="confluenceTh">Text attributes</th>
        <th class="confluenceTh">Upper text attributes</th>
    </tr>
    <tr>
        <td class="confluenceTd"><b>textStyle</b>/<b>textClass</b>/<b>textRolloverStyle</b>/<b>textRolloverClass</b>
        </td>
        <td class="confluenceTd"><b>upperTextStyle</b>/<b>upperTextClass</b></td>
    </tr>
    </tbody>
</table>


<h4><a name="DayTable2.x-Internationalization"></a>Internationalization</h4>

<p>The <b><cite>DayTable</cite></b> allows specifying the locale used for displaying time strings using the
    <b>locale</b> attribute of <u>&lt;o:dayTable&gt;</u> tag. If not specified, the application's default locale is
    used, that is the locale returned by <tt>UIViewRoot</tt>'s <tt>getLocale()</tt> method.</p>

<p>All <tt>Date</tt> instances that a <b><cite>DayTable</cite></b> is working on, e.g. event start and end dates are
    interpreted in a time zone specified with the <b>timeZone</b> attribute of <u>&lt;o:dayTable&gt;</u> tag. If not
    specified explicitly, the server's default time zone as defined by the <tt>TimeZone.getDefault()</tt> method is
    used.</p>

<p>It is also possible to customize all of the auxiliary texts and displayed by the component and its parts (day
    switcher, event editor, etc.), and patterns for formatting dates and times displayed in the component. Please refer
    to the <a href="#DayTable2.x-AppearanceCustomization">Appearance Customization</a>, <a
            href="#DayTable2.x-EventEditorDialog">Event Editor Dialog</a>, and <a
            href="#DayTable2.x-The%7B%7BDaySwitcher%7D%7DComponent">The <tt>DaySwitcher</tt> Component</a> sections for
    details.</p>

<h4><a name="DayTable2.x-AppearanceCustomization"></a>Appearance Customization</h4>

<p>Like any other component, the style for the entire <b><cite>DayTable</cite></b> component can be customized with its
    <b>style</b>/<b>styleClass</b> attributes. Note that if the <tt>height</tt> CSS attribute is specified using these
    attributes then the <b><cite>DayTable</cite></b> component's scrollable mode is turned on automatically, which
    allows scrolling through the "invisible" part of the timeline using the vertical scrollbar.</p>

<h5><a name="DayTable2.x-CustomizingTimeScale"></a>Customizing Time Scale</h5>

<p>It is possible to restrict the range of the displayed time range using the <b>startTime</b> and <b>endTime</b>
    attributes of the <u>&lt;o:dayTable&gt;</u> tag. Thes attributes should be specified in the "HH:mm" format, for
    example <i>"16:00"</i>. Each of these attributes is optional, and if both of them are omitted then the whole time
    range from 00:00 to 24:00 is displayed. There's also the <b>scrollTime</b> attribute, works only for the scrollable
    <b><cite>DayTable</cite></b> (when it's height is specified), and it specifies the scroll position as the time in
    format "HH:mm" at the top component's border. For example, if <i>"10:00"</i> is specified, then the <b><cite>DayTable</cite></b>
    will be loaded to visually start from 10:00am though the user will be able to scroll the view to reveal the events
    before that time. The <b>scrollTime</b> attribute supports a two-side binding, which means that you can bind it to
    your backing bean to save the scroll position that might have been changted by the user.</p>

<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    All date/time formats are specified with the standard Java notation as specified by the <tt><a
        href="http://java.sun.com/j2se/1.5.0/docs/api/java/text/SimpleDateFormat.html" class="external-link"
        rel="nofollow">SimpleDateFormat</a></tt> class.
</blockquote>

<p>The time scale represented by the <b><cite>DayTable</cite></b> compnent has a two-fold subdivision: there are major
    time intervals, and each major time interval is separated onto minor time intervals. These time intervals are
    displayed as the table rows on top of which the events are displayed. By default, the major time interval
    corresponds to one hour, and a minor one corresponds to half an hour, which results in two minor intervals per one
    major one by default. The size of these intervals can be customized using the <b>majorTimeInterval</b> and <b>minorTimeInterval</b>
    attributes of the <b>&lt;o:dayTable&gt;</b> tag respectively. These attributes should be specified as an integer
    number specifying the interval's duration in minutes, and the default values are <i>60</i> and <i>30</i>
    respectively. Note that the value of <b>majorTimeInterval</b> should be a multiple of <b>minorTimeInterval</b>
    value.</p>

<p>The separators displayed at major and minor intervals have different styles and they can be customized with the <b>primaryRowSeparator</b>
    and <b>secondaryRowSeparator</b> attributes, whose values are specified as the CSS <tt>border</tt> attribute value,
    but without the <tt>"border:"</tt> prefix, for example, <i>"1px solid gray"</i>.</p>

<p>The height and background CSS attributes of the time slot rows can be customized with the
    <b>rowStyle</b>/<b>rowClass</b> attributes of the <b>&lt;o:dayTable&gt;</b> tag.</p>

<h5><a name="DayTable2.x-TimeColumnCustomization"></a>Time Column Customization</h5>

<p>The style for the time column can be specified using the <b>timeColumnStyle</b>/<b>timeColumnClass</b> attributes.
    The style of the line that separates time column from the events are can be customized using the <b>timeColumnSeparator</b>
    attribute, which is specified in the same format as the <b>primaryRowSeparator</b> and <b>secondaryRowSeparator</b>
    attributes described above (for example <i>"1px solid gray"</i>).</p>

<p>By default, the time strings in the time column are displayed in the <tt>H mm</tt> pattern, with the minute part
    being displayed as a superscript. Technically, the time string consists of two parts, displayed beside each other,
    where each part has its own time pattern and a style, which allows to display the minutes as superscript in the
    default display. The patterns for the first and the second part are specified with the <b>timePattern</b> and <b>timeSuffixPattern</b>
    attributes, which have the default values of <i>"H"</i> and <i>"mm"</i> respectively. The main part of time text,
    specified by the <b>timePattern</b> is displayed with the style inherited from the column class, as defined by the
    <b>columnStyle</b>/<b>columnClass</b> attributes. The style for the "time suffix" part of time string can be
    customized using the <b>timeSuffixStyle</b>/<b>timeSuffixClass</b> attributes.</p>

<p>The horizontal time slot separators within the time column can be customized using the <b>timeColumnPrimaryRowSeparator</b>
    and <b>timeColumnSecondaryRowSeparator</b> attributes, which specify the style of grid lines for the primary time
    intervals and secondary time intervals respectively.</p>

<p>As was mentioned in the <a href="#DayTable2.x-CustomizingTimeScale">Customizing Time Scale</a> seciton, there are
    horizontal and minor time intervals. By default, the time column displays time only for the major intervals. You can
    turn on displaying time for the minor intervals by specifying the <b>showTimeForMinorIntervals</b> attribute with a
    value of <i>true</i>. The styles for major and minor time texts can be customized individually with the <b>majorTimeStyle</b>/<b>majorTimeClass</b>
    and <b>minorTimeStyle</b>/<b>minorTimeClass</b> attributes respectively.</p>

<p>By default, the time text is displayed under the grid-line that marks the appropriate time. It is change the time
    text position so that it be displayed right against the appropriate grid-line. This can be done by specifying the
    <b>timeTextPosition</b> attribute with a value of <i>"againstMark"</i> (the default value is <i>"underMark"</i>.</p>

<h5><a name="DayTable2.x-CustomizingEventAppearance"></a>Customizing Event Appearance</h5>

<p>As it was mentioned in the <a href="#DayTable2.x-ConfiguringDisplayedEvents">Configuring Displayed Events</a>
    section, each event can be displayed with its individual color according to the <tt>color</tt> field of the event
    object. Though the value of the <tt>color</tt> field is optional and if it is not specified (has a value of
    <i>null</i>) then the appropriate event is displayed with the default event color. This color can be customized
    using the <b>defaultEventColor</b> attribute of <u>&lt;o:dayTable&gt;</u> tag.</p>

<p>There's a range of settings that define various aspects of how events are displayed and behaving in the <u>&lt;o:timetableEvent&gt;</u>
    tag, which should be placed inside of <u>&lt;o:dayTable&gt;</u> tag.</p>

<p>Event's border and background color is calculated automatically based on the event's <tt>color</tt> field.</p>

<p>The CSS style for the events can be customized with the <b>style</b> and <b>styleClass</b> attributes of the <u>&lt;o:timetableEvent&gt;</u>
    tag. The border is displayed in the unchanged event's color, and the background color is displayed in the same color
    but of less intensity. The level of color intensity for event's background can be customized with the <b>backgroundIntensity</b>,
    which is specified as a <tt>double</tt> number in range <tt>0..1</tt>. <tt>0</tt> corresponds to the least-intense
    color – white, and <tt>1</tt> corresponds to a fully intense color – a color specified for this event (the same
    color as used for displaying event's borders). The default value is <i>0.25</i> to ensure good reading contrast
    while still displaying the event color. Note that the behavior of automatic border and background calculation can be
    overridden by explicit specification of <tt>border</tt> and/or <tt>background</tt> CSS attributes in the
    <b>style</b> and <b>styleClass</b> attributes.</p>

<p>The event's background also has a certain degree of transparency, which can be customized with the <b>backgroundTransparency</b>
    attribute, which is also specified as a <tt>double</tt> value in range <tt>0..1</tt> where <tt>0</tt> corresponds to
    fully opaque background and <tt>1</tt> means fully transparent one (the default value is <i>0.2</i>).</p>

<p>The style for the rollover event (the event located under the mouse pointer) can be customized using the <b>rolloverStyle</b>/<b>rolloverClass</b>
    attributes of the <u>&lt;o:timetableEvent&gt;</u> tag.</p>

<p>By default, any HTML formatting characters contained in the event's name and description strings are escaped to show
    the pure textual representation as defined by the strings, which makes it impossible to use HTML constructs for
    example to highlight certain portions of name or description. The escaping behavior can be turned off by assigning
    <i>false</i> to the <b>escapeName</b> and/or <b>escapeDescription</b> attribute of the <u>
        &lt;o:timetableEvent&gt;</u> tag.<br>
    The style for the whole name and description strings can be customized separately using the <b>nameStyle</b>/<b>nameClass</b>
    and <b>descriptionStyle</b>/<b>descriptionClass</b> attributes respectively.</p>

<p>The <u>&lt;o:timetableEvent&gt;</u> tag also has a set of attributes allowing to specify client-side event handlers
    for the HTML element that displays the timetable event: <b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>, <b>onmousemove</b>,
    <b>onmouseout</b>, <b>onmouseover</b>, <b>onmouseup</b>. There's also an additional timetable-event-specific <b>oncreate</b>
    event, which is when a client-side representation element is created for each individual event. Each of these events
    receive the usual <tt>event</tt> variable, though this <tt>event</tt> variable has an additional field named <tt>timetableEvent</tt>,
    which refers to the client-side timetable event object for which the event is triggered. See the <a
            href="#DayTable2.x-ClientSideAPI">Client Side API</a> section for details on this object. This allows adding
    custom interactions for the event's HTML representation elements.</p>

<h5><a name="DayTable2.x-%22ReservedTime%22EventsAppearance"></a>"Reserved Time" Events Appearance</h5>

<p>As it was mentioned in the <a href="#DayTable2.x-ConfiguringDisplayedEvents">Configuring Displayed Events</a>
    section, there's a special type of events called "reserved events" and specified with <tt>ReservedTimeEvent</tt>
    instances in the event list. These events are displayed in a special way: they don't have a name and description and
    have a separate set of attributes that customize their appearance:</p>
<ul class="alternate" type="square">
    <li><b>reservedTimeEventColor</b> – the <tt>ReservedTimeEvent</tt> class doesn't have the <tt>color</tt> field, and
        all of the reserved time events are displayed with the color specified in this attribute.
    </li>
    <li><b>reservedTimeEventStyle</b>/<b>reservedTimeEventClass</b> – specify the CSS style for all reserved time
        events. In particular, the <tt>background</tt> CSS attribute will often be used to specify custom shading
        images.
    </li>
</ul>


<h5><a name="DayTable2.x-CustomizingEventActionBar"></a>Customizing Event Action Bar</h5>

<p>The event action bar is an area that appears on the event's bottom side when hovering a mouse over the event element.
    It contains an auxiliary text that notifies of the "click on edit" behavior, and contains the event deletion button
    by default. The contents of the event action bar can be customized using the <u>&lt;o:eventActionBar&gt;</u> tag,
    which should be placed into the <u>&lt;o:dayTable&gt;</u> tag.</p>

<p>Like background color of the event element, background color of the event action bar and its buttons is calculated
    using the event's color. The intensity of the action bar's background color can be customized using the <b>backgroundIntensity</b>
    attribute, and intensity for the various states of action bar's buttons is specified with the <b>actionRolloverBackgroundIntensity</b>/<b>actionPressedBackgroundIntensity</b>
    attributes. As usual, the style of the event action bar itself can be customized with the
    <b>style</b>/<b>styleClass</b> attributes.</p>

<p>The text displayed in the action bar can be changed using the <b>noteText</b> attribute. </p>

<p>And the main feature of the action bar is an ability to specify event-specific actions. By default, it just contains
    the "delete event" action, but you can add more events and/or remove the default one by placing one of the following
    tags inside of the <u>&lt;o:eventActionBar&gt;</u>:</p>
<ul class="alternate" type="square">
    <li><u>deleteEventAction</u> – the standard event deletion action, which can be specified explicitly to customize
        its appearance or remove it at all (see below).
    </li>
    <li><u>eventAction</u> – allows adding custom event actions.</li>
</ul>


<p>When at least one action tag is added inside of <u>&lt;o:eventActionBar&gt;</u>, the default set of buttons (or just
    the "delete" button actually) is removed and replaced with the explicitly specified set of actions. In order to
    remove the default "delete" button you should place the <u>deleteEventAction</u> tag and specify its <b>rendered</b>
    attribute with a value of <i>false</i>. Each of the action tags has a set of attributes that specify its appearance:
    <b>style</b>/<b>styleClass</b>, <b>rolloverStyle</b>/<b>rolloverClass</b>, <b>pressedStyle</b>/<b>pressedClass</b> –
    for customizing the styles, and <b>imageUrl</b>/<b>rolloverImageUrl</b>/<b>pressedImageUrl</b> for customizing
    action button's images in various state. There's also the <b>hint</b> attribute, which specifies the tool tip text
    for the action button.</p>

<p>The <u>&lt;o:deleteEventAction&gt;</u> tag has the <b>showConfirmation</b> attribute, which as the name says defines
    whether the event deletion confirmation will be shown when pressing the action button.</p>

<p>The <u>&lt;o:eventAction&gt;</u> tag has the usual attributes that are normally available for all button tags: <u>acitonListener</u>
    and <b>onclick</b> for implementing server-side and client-side event handlers appropriately. The <tt>event</tt>
    parameter of the <b>onclick</b> handler function has an additional non-standard field named <tt>timetableEvent</tt>
    which refers to the <a href="#DayTable2.x-ClientSideAPI">client-side timetable event</a> object corresponding to the
    event on which the action button is clicked. Specifying the <u>acitonListener</u> attribute will trigger the
    specified server action. The optional <u>scope</u> attribute specifies the amount of page's area, which can be
    affected by the server action:</p>
<ul class="alternate" type="square">
    <li><i>"page"</i> (default value) – the whole page is submitted and reloaded when the action is invoked;</li>
    <li><i>"timetable"</i> – only the timetable is submitted and reloaded with Ajax when the action is invoked.</li>
</ul>


<h5><a name="DayTable2.x-CustomizingEventDeletionConfirmation"></a>Customizing Event Deletion Confirmation</h5>

<p>The appearance of the event deletion confirmation (if not turned off as described in the <a
        href="#DayTable2.x-CustomizingEventActionBar">Customizing Event Action Bar</a> section above) can be customized
    by adding the <u>&lt;o:confirmation&gt;</u> tag to the <b>"deleteEventConfirmation"</b> facet of the <u>&lt;o:dayTable}</u>
    tag and customizing its attributes appropriately. Here's an example:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dayTable ...&gt;
  &lt;f:facet name=<span class="code-quote">"deleteEventConfirmation"</span>&gt;
    &lt;o:confirmation message=<span class="code-quote">"Removing event"</span> details=<span class="code-quote">"Proceed with removing?"</span> okButtonText=<span
            class="code-quote">"YES"</span> cancelButtonText=<span class="code-quote">"NO"</span>/&gt;
  &lt;/f:facet/&gt;
  ...
&lt;/o:dayTable&gt;
</pre>
    </div>
</div>

<h5><a name="DayTable2.x-AttachingAdditionalEventAreas"></a>Attaching Additional Event Areas</h5>

<p>If the standard output displayed in the event elements (name, description, action bar, etc.) is not enough, it is
    possible to attach custom output areas to event elements. This can be done by placing one or more <u>&lt;o:eventArea&gt;</u>
    tags inside of <u>&lt;o:dayTable&gt;</u> tag. Each <u>&lt;o:eventArea&gt;</u> defines an area that should be
    attached to each event element. Here's a simple example:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dayTable id=<span class="code-quote">"dayTable"</span> eventVar=<span class="code-quote">"event"</span> ...&gt;
  &lt;o:eventArea verticalAlignment=<span class="code-quote">"above"</span>&gt;
    &lt;o:commandLink render=<span class="code-quote">"dayTable"</span> actionListener=<span class="code-quote">"#{MyBean.postpone}"</span> value=<span
            class="code-quote">"Postpone #{event.name}"</span>/&gt;
  &lt;/o:eventArea&gt;
  ...
&lt;/o:dayTable&gt;
...

<span class="code-keyword">public</span> void postpone(ActionEvent actionEvent) {
  TimetableEvent event = Faces.<span class="code-keyword">var</span>(<span class="code-quote">"event"</span>, TimetableEvent.class);
  ...
}
</pre>
    </div>
</div>

<p>As you can see in the example, you can place any components into the <u>&lt;o:eventArea&gt;</u> tag and those
    components can use the request-scope variable whose name is specified in the <b>eventVar</b> attribute of the <u>
        &lt;o:dayTable&gt;</u> tag. This variable refers to the to the <tt>TimetableEvent</tt> whose event area is
    currently being rendered. Similarly, you can use the same variable in the event handler code to discover the <tt>TimetableEvent</tt>
    on which for which server-side event has been triggered. The <u>&lt;o:eventArea&gt;</u> tag has the following two
    attributes that define where the area is to be positioned relative to the event's rectangle:
    <b>horizontalAlignment</b> and <b>verticalAlignment</b>. The <b>horizontalAlignment</b> attribute can take one of
    the following values:</p>
<ul class="alternate" type="square">
    <li><i>"leftOutside"</i> – makes an area to be displayed to the left of an event rectangle.</li>
    <li><i>"left"</i> – makes the left edge of an area to be algined with the left edge of an event rectangle.</li>
    <li><i>"center"</i> – makes an area centered horizontally relative to an event rectangle.</li>
    <li><i>"right"</i> – makes the right edge of an area to be algined with the right edge of an event rectangle.</li>
    <li><i>"rightOutside"</i> – makes an area to be displayed to the right of an event rectangle rectangle.</li>
</ul>


<p>And the <b>verticalAlignment</b> attribute can take the following values:</p>
<ul class="alternate" type="square">
    <li><i>"above"</i> – makes an area to be displayed above an event rectangle.</li>
    <li><i>"top"</i> – makes the top edge of an area to be algined with the top edge of an event rectangle.</li>
    <li><i>"center"</i> – makes an area centered vertically relative to an event rectangle.</li>
    <li><i>"bottom"</i> – makes the bottom edge of an area to be algined with the bottom edge of an event rectangle.
    </li>
    <li><i>"below"</i> – makes an area to be displayed below an event rectangle.</li>
</ul>


<p>The event area doesn't have any style of its own by default, though you can specify one using the <b>style</b> and
    <b>styleClass</b> attributes. As usual, there's also the client-side event handler attributes: <b>onclick</b>, <b>ondblclick</b>,
    <b>onmousedown</b>, <b>onmousemove</b>, <b>onmouseout</b>, <b>onmouseover</b>, <b>onmouseup</b>.</p>

<p>It is possible to attach several event areas by specifying several <b>&lt;o:eventArea&gt;</b> tags.</p>

<h5><a name="DayTable2.x-DisplayingEventPreview"></a>Displaying Event Preview</h5>

<p>In certain application scenarios, event description can be quite a long one and since event height is identified by
    event's duration it might not be possible to read the full description in some cases. This can be solved by
    displaying the "event preview" area when the mouse hovers over an event for some time. This functionality can be
    turned on by placing the <u>&lt;o:eventPreview&gt;</u> tag to the <u>&lt;o:dayTable&gt;</u> tag. </p>

<p>Adding this tag will make the event preview rectangle to be displayed above the element automatically when the mouse
    hovers over the event for a while. The event preview area will show the full event name and description. The delay
    after which the preview is shown can be customized by specifying the appropriate number of milliseconds in the <b>showingDelay</b>
    tag of the <u>&lt;o:eventPreview&gt;</u> tag. The position relative to the event rectangle is customized with the
    <b>horizontalAlignment</b> and <b>verticalAlignment</b> attributes, which have the same values as the analogous
    attributes of the <b>eventArea</b> tag described in the <a href="#DayTable2.x-AttachingAdditionalEventAreas">Attaching
        Additional Event Areas</a> section above. In addition to the alignment attributes, it's also possible to specify
    the distance between the event rectangle and the event preview rectangle using the <b>horizontalDistance</b> and <b>verticalDistance</b>
    attributes. The event preview is automatically hidden when the user moves the mouse pointer out of the event
    rectangle.</p>

<p>The style for the event preview itself can be customized with the <b>style</b>/<b>styleClass</b> attributes, and the
    style for event name and description with the <b>eventNameStyle</b>/<b>eventNameClass</b> and <b>eventDescriptionStyle</b>/<b>eventDescriptionClass</b>
    respectively.</p>

<h5><a name="DayTable2.x-CustomizingEffects"></a>Customizing Effects</h5>

<p>The <b><cite>DayTable</cite></b> component smoothens transition between time-slots when using event drag&amp;drop.
    That is, when a user drags an event to another time slot, the event doesn't "jump" to the new position
    instantaneously but is gradually moved to the new position. The speed of this transition can be customized with the
    <b>dragAndDropTransitionPeriod</b> attribute which accepts the transition duration as a number in milliseconds. The
    default value is <i>70</i>. You can turn off smooth transition by specifying <i>0</i> as the value for this
    attribute. </p>

<p>When time-overlapping events are disabled with the <b>overlappedEventsAllowed</b> attribute of the <u>&lt;o:timetableEditingOptions&gt;</u>
    tag, and the user is trying to drag an event over another event or resize it so that it becomes overlapped with some
    other event, the <b><cite>DayTable</cite></b> returns the event to its original position as it was before
    moving/resizing. This is also done by gradual transition of event's rectangle instead of just "jumping" to the
    original place, and the duration for this transition is customizible with the <b>dragAndDropCancelingPeriod</b>.
</p>

<p>In addition, while a user is dragging an event and it is an "undroppable" position (that is over another event), the
    <b><cite>DayTable</cite></b> makes the dragged event semitransparent to let the user know of this situation. The
    transparency level for the "undroppable" state can be customized with the <b>undroppableEventTransparency</b>
    attribute (as a double number in range <tt>0..1</tt>), and the gradual transition period to and from "undroppable"
    state is customizible with the <b>undroppableStateTransitionPeriod</b> attribute.</p>

<h4><a name="DayTable2.x-CustomizingEventEditor"></a>Customizing Event Editor</h4>

<p>When a user clicks an event of an editable DayTable or clicks an empty area to create a new event, the event editor
    is shown. The default behavior is showing a dialog for event editing, though the kind of event editor and its
    appearance can be customized using the <tt>"eventEditor"</tt> facet of <u>&lt;o:dayTable&gt;</u> tag. There are two
    kinds of event editors that can be specified in this facet:</p>
<ul class="alternate" type="square">
    <li>Event editor dialog, which is specified by the <u>&lt;o:eventEditorDialog&gt;</u> tag. This is the default kind
        of event editor, though you use this tag explicitly to customize the dialog.
    </li>
    <li>Event editor page, which is specified by the <u>&lt;o:eventEditorPage&gt;</u> tag. Displays a custom event
        editor page instead of the dialog when a user clicks on an event.
    </li>
</ul>


<h5><a name="DayTable2.x-EventEditorDialog"></a>Event Editor Dialog</h5>

<p>You can customize the default event editor dialog by placing the <u>&lt;o:eventEditorDialog&gt;</u> tag into the <tt>"eventEditor"</tt>
    facet of <u>&lt;o:dayTable&gt;</u> tag. </p>

<p>Event editor dialog is displayed as a modal window, so most of the customization settings available for the Window
    component are available for the EventEditorDialog component as well. That is you can customize window options with
    the following attributes: </p>
<ul class="alternate" type="square">
    <li><b>draggable</b> and <b>draggableByContent</b> for customizing if and how an editor window can be dragged around
        on the page (by default, <b>draggable</b> is <i>true</i> and <b>draggableByContent</b> is <i>false</i>, which
        means that the window can be dragged by window's caption);
    </li>
    <li><b>resizable</b> for specifying whether the window is resizable (<i>true</i> by default);</li>
    <li><b>left</b>/<b>top</b> for customizing the default position of the editor window;</li>
    <li><b>style</b>/<b>styleClass</b>, <b>rolloverStyle</b>/<b>rolloverClass</b> for customizing style for the entire
        window;
    </li>
    <li><b>width</b>/<b>height</b> and <b>minWidth</b>/<b>minHeight</b> for customizing the default size and the minimal
        size for the editor window respectively;
    </li>
    <li><b>modalLayerStyle</b>/<b>modalLayerClass</b> for customizing the style of the background layer that covers the
        page when the window is shown;
    </li>
    <li><b>captionStyle</b>/<b>captionClass</b> and <b>contentStyle</b>/<b>contentClass</b> for customizing styles for
        window's caption area content areas respectively.
    </li>
</ul>


<p>The window's caption can be customized with the <b>createEventCaption</b> and <b>editEventCaption</b> attributes
    which specify a caption text to be shown in an editor window in case of creating a new event and editing an existing
    event respectively.</p>

<p>The texts for field labels and buttons in the editor dialog can be customized with the following attributes: <b>nameLabel</b>,
    <b>resourceLabel</b>, <b>startLabel</b>, <b>endLabel</b>, <b>descriptionLabel</b>, <b>okButtonText</b>, <b>cancelButtonText</b>,
    and <b>deleteButtonText</b>.</p>

<p>Style for the labels can be customized using the <b>labelStyle</b>/<b>labelClass</b> attributes. Button styles are
    customizeable using the following attributes: <b>okButtonStyle</b>/<b>okButtonClass</b>,
    <b>cancelButtonStyle</b>/<b>cancelButtonClass</b>, <b>deleteButtonStyle</b>/<b>deleteButtonClass</b>.</p>

<p>You can customize the style and appearance of all editing fields by placing the properly customized components into
    the appropriate facets as shown below. Note that no data-specific configuration should be performed when declaring
    the components because the data is managed by the dialog automatically. Instead, you can specify the style and
    appearance-related attributes to make these components look in an application-specific manner.</p>
<ul class="alternate" type="square">
    <li><tt>"nameField"</tt> facet. Accepts <u>&lt;h:inputText&gt;</u> or <u>&lt;o:inputText&gt;</u> components.</li>
    <li><tt>"resourceField"</tt> facet. Accepts <u>&lt;o:dropDownField&gt;</u> component.</li>
    <li><tt>"startDateField"</tt> and <tt>"endDateField"</tt> facets. Accept <u>&lt;o:dateChooser&gt;</u> components.
    </li>
    <li><tt>"startTimeField"</tt> and <tt>"endTimeField"</tt> facets. Accept <u>&lt;h:inputText&gt;</u> or <u>&lt;o:inputText&gt;</u>
        components.
    </li>
    <li><tt>"descriptionArea"</tt> facet. Accepts <u>&lt;h:inputTextarea&gt;</u> or <u>&lt;o:inputTextarea&gt;</u>
        components.
    </li>
</ul>


<p>Here's an example that demonstrates customizing editor dialog's caption, labels and some of the editor fields:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dayTable ...&gt;
  &lt;f:facet name=<span class="code-quote">"eventEditor"</span>&gt;
    &lt;o:eventEditorDialog labelStyle=<span
            class="code-quote">"font: normal 10pt Tahoma, Arial; color: darkgrey"</span>
            captionStyle=<span class="code-quote">"font: normal 12pt Tahoma, Arial; color: darkgrey"</span>
            deleteButtonStyle=<span class="code-quote">"color: red;"</span>&gt;
      &lt;f:facet name=<span class="code-quote">"nameField"</span>&gt;
        &lt;h:inputText style=<span class="code-quote">"color: blue"</span>/&gt;
      &lt;/f:facet&gt;
      &lt;f:facet name=<span class="code-quote">"startDateField"</span>&gt;
        &lt;o:dateChooser fieldStyle=<span class="code-quote">"color: blue"</span> calendarStyle=<span
            class="code-quote">"border: 1px solid blue"</span>/&gt;
      &lt;/f:facet&gt;
      &lt;f:facet name=<span class="code-quote">"descriptionArea"</span>&gt;
        &lt;o:inputTextarea promptText=<span class="code-quote">"Enter event description here"</span>/&gt;
      &lt;/f:facet&gt;
    &lt;/o:eventEditorDialog&gt;
  &lt;/f:facet&gt;
  ...
&lt;/o:dayTable&gt;
</pre>
    </div>
</div>
<p>Like the ordinary Window component, the event editor dialog has all of the standard events (<b>onclick</b>, <b>ondblclick</b>,
    <b>onmousedown</b>, <b>onmouseover</b>, <b>onmousemove</b>, <b>onmouseout</b>, <b>onmouseup</b>, <b>onkeydown</b>,
    <b>onkeyup</b>, <b>onhkeypress</b>), and two custom events <b>onshow</b> and <b>onhide</b> that are fired when the
    window is shown and hidden respectively.</p>

<h5><a name="DayTable2.x-EventEditorPage"></a>Event Editor Page</h5>

<p>You can replace the standard event editor dialog with a custom page for editing an event by placing the <u>&lt;o:eventEditorPage&gt;</u>
    tag into the <tt>"eventEditor"</tt> facet of <u>&lt;o:dayTable&gt;</u> tag.</p>

<p>You can specify the actual event editor page in two ways:</p>
<ul>
    <li>using the <b>url</b> attribute where you should specify a url of the editor page just like you would specify in
        an output link, or
    </li>
    <li>using the <b>action</b> attribute that allows executing an action on the server before showing the editor page.
        This attribute should be specified in the same way as the action attribute of <u>&lt;h:commandLink&gt;</u> tag,
        which means that the backing bean method should return a proper navigation string that will lead to the actual
        editor page.
    </li>
</ul>


<p>All of the parameters of the edited (or created) event are passed in the following request parameters:</p>
<ul>
    <li>"mode" parameter. Specifies the kind of editing that the user has requested – event creation ("create" value),
        or event * editing ("update" value). (*)
    </li>
    <li>"eventId" parameter. Applicable only for the "update" mode, e.g. when the user is editing an event. Specifies id
        of the event that should be edited. (*)
    </li>
    <li>"eventStart" parameter. Applicable only for the "create" mode, e.g. when the user is creating an event.
        Specifies the start time of the created event according to the user's click in the "dd/MM/yyyy HH:mm"
        format.(**)
    </li>
    <li>"eventEnd" parameter. Applicable only for the "create" mode, e.g. when the user is creating an event. Specifies
        the end time of the created event according to the user's click in the "dd/MM/yyyy HH:mm" format.(**)
    </li>
    <li>"resourceId" parameter. Applicable only for the "create" mode, e.g. when the user is creating an event.
        Specifies the resource id for the created event according to the user's click. You can ingnore this parameter
        for DayTables where resource separation is not used. (*)
    </li>
</ul>


<p>(*) You can simplify retrieving the request parameters by using the <tt>org.openfaces.util.Faces.var(String
    varName)</tt> function.<br>
    (**) You can simplify retrieving the request parameters formatted as date in the mentioned format by using the <tt>org.openfaces.util.Faces.requestParam(String
        paramName, Class&lt;T&gt; expectedType)</tt> function, e.g. <tt>Faces.requestParam("eventStart",
        Date.class)</tt>.</p>

<p>Note that these are passed as request parameters to the first request of the specified page and are not resubmitted
    automatically upon with a next request, so you'll need to save them in a "session" or another appropriate scope to
    save these parameters between requests.</p>

<p>Your custom editor page should process these parameters and configure the editing components appropriately. You can
    use the provided eventId for retrieval of all data data for the edited event.</p>

<p>Upon pressing on the "Save" button (or any analog on your page) you should manually update the underlying data
    storage for the DayTable component (or add a new event in case of event creation) and navigate back to the DayTable
    page.</p>

<h5><a name="DayTable2.x-CustomEventEditor"></a>Custom Event Editor</h5>

<p>You can create a custom event editor by placing the <u>&lt;o:customEventEditor&gt;</u> tag into the
    <tt>"eventEditor"</tt> facet of <u>&lt;o:dayTable&gt;</u> tag. This tag has the following two attributes:</p>
<ul class="alternate" type="square">
    <li><b>oncreate</b>: specifies the JavaScript code that should show the event editor for creating a new event
        according to the passed parameters.
    </li>
    <li><b>onedit</b>: specifies the JavaScript code that should show the event editor for editing an existing event
        according to the passed parameters.
    </li>
</ul>


<p>In both cases the code specified in these attributes has access to following variables</p>
<ul class="alternate" type="square">
    <li><tt>timetable</tt>: a reference to the <b><cite>DayTable</cite></b> component for which the editor is invoked.
    </li>
    <li><tt>timetableEvent</tt>: a reference to the timetable event object that should be edited. In case of event
        editing it contains the current data of the appropriate event, and in case of event creation this object
        contains just the start and end times according to user's click.
    </li>
</ul>


<p>The custom event editor should update the passed <tt>timetableEvent</tt> instance and invoke the following
    client-side methods of <b><cite>DayTable</cite></b> component depending on situation:</p>
<ul class="alternate" type="square">
    <li><tt>addEvent(event)</tt> when editing is finished on adding a new event and event should actually be created.
        This method will update event presentation and save data to the server if required by the current editing
        settings.
    </li>
    <li><tt>cancelEventCreation(event)</tt> when event creation is canceled within the custom editor. This method should
        be invoked to hide the temporary event presentation that was shown when a user clicked on a timetable to create
        an event. This method shouldn't be invoked when editor is shown for an existing event, or when a user confirms
        editing.
    </li>
    <li><tt>updateEvent(event)</tt> when editing for an existing event is completed and the appropriate timetable event
        fields are updated. This method will update event presentation and save data to the server if required by the
        current editing settings.
    </li>
    <li><tt>deleteEvent(event)</tt> if an event should be deleted.</li>
</ul>


<p>See the <a href="#DayTable2.x-ClientSideAPI">Client-Side API</a> section for the description of all
    <b><cite>DayTable</cite></b>'s client-side methods and event object fields.</p>

<h4><a name="DayTable2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <b><cite>DayTable</cite></b> component are listed in the following table:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getDay()</tt></td>
            <td class="confluenceTd"> Returns a <tt>Date</tt> object that defines a day currently selected in the
                <b><cite>DayTable</cite></b> component.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setDay(day)</tt></td>
            <td class="confluenceTd"> Switches the currently displayed day for the <b><cite>DayTable</cite></b>
                component. The <tt>day</tt> parameter should be a JavaScript <tt>Date</tt> object.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>nextDay()</tt></td>
            <td class="confluenceTd"> Switches the currently displayed day in the <b><cite>DayTable</cite></b> component
                to the next day.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>previousDay()</tt></td>
            <td class="confluenceTd"> Switches the currently displayed day in the <b><cite>DayTable</cite></b> component
                to the previous day.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>today()</tt></td>
            <td class="confluenceTd"> Switches the currently displayed day in the <b><cite>DayTable</cite></b> component
                to today.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>updateLayout()</tt></td>
            <td class="confluenceTd"> Updates layout for visible events in the <b><cite>DayTable</cite></b> component.
                This function can be useful in case of page layout changes where the size of
                <b><cite>DayTable</cite></b> is affected, and thus events might need a relayout.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>saveChanges()</tt></td>
            <td class="confluenceTd"> Sends all unsaved changes to the server and updates all events for the current
                day. This can particularly be useful for <b><cite>DayTable</cite></b></b>s with <tt>autoSaveChanges</tt>
                set to <i>false</i> in <u>&lt;o:timetableEditingOptions&gt;</u>.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>refreshEvents(serverAction)</tt></td>
            <td class="confluenceTd"> Reloads the displayed events from the server and invokes the specified server
                action as part of the request. The <tt>serverAction</tt> parameter should be specified in the <i>"Bean.methodName"</i>
                format.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getEventById(eventId)</tt></td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>addEvent(event)</tt></td>
            <td class="confluenceTd"> Adds a timetable event as specified by the passed event object (see below). The
                added event is also asynchronously saved in case when <tt>autoSaveChanges</tt> attribute of <u>&lt;o:timetableEditingOptions&gt;</u>
                is set to <i>true</i>.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>updateEvent(event)</tt></td>
            <td class="confluenceTd"> Accepts a timetable event object that exists in a timetable though contains some
                unsaved modifications. This method makes the changes in the passed event to be picked up and displayed
                appropriately. This method also asynchronously sends the modifications to the server if <tt>autoSaveChanges</tt>
                attribute of <u>&lt;o:timetableEditingOptions&gt;</u> is set to <i>true</i>.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>deleteEvent(event)</tt></td>
            <td class="confluenceTd"> Deletes the specified event from a timetable. This method asynchronously sends
                this modification to the server if <tt>autoSaveChanges</tt> attribute of <u>&lt;o:timetableEditingOptions&gt;</u>
                is set to <i>true</i>.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>cancelEventCreation(event)</tt></td>
            <td class="confluenceTd"> This method should be invoked when canceling an event creation in a custom event
                editor to remove the temporary event presentation.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>The client-side timetable event objects manipulated by the methods mentioned above are direct counterparts of
    server-side <tt>TimetableEvent</tt> instances. The timetable event objects have the following structure:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Member</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>id</tt></td>
            <td class="confluenceTd"> String identifier of this event. Counterpart of <tt>TimetableEvent</tt>'s
                <tt>id</tt> attribute.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>name</tt></td>
            <td class="confluenceTd"> Event name. Counterpart of <tt>TimetableEvent</tt>'s <tt>name</tt> attribute.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>description</tt></td>
            <td class="confluenceTd"> Event description. Counterpart of <tt>TimetableEvent</tt>'s <tt>description</tt>
                attribute.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>resourceId</tt></td>
            <td class="confluenceTd"> If specified, defines string identifier of a resource to which this event is
                assigned. Counterpart of <tt>TimetableEvent</tt>'s <tt>resourceId</tt> attribute.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>start</tt></td>
            <td class="confluenceTd"> Event start time as a JavaScript <tt>Date</tt> object. Counterpart of <tt>TimetableEvent</tt>'s
                <tt>start</tt> attribute.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>end</tt></td>
            <td class="confluenceTd"> Event end time as a JavaScript <tt>Date</tt> object. Counterpart of <tt>TimetableEvent</tt>'s
                <tt>end</tt> attribute.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>color</tt></td>
            <td class="confluenceTd"> An optional event color string as a hexadecimal value in a form <tt>#RRGGBB</tt>,
                e.g.<i>"#80FFB0"</i>. Counterpart of <tt>TimetableEvent</tt>'s <tt>color</tt> attribute.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>customProperties</tt></td>
            <td class="confluenceTd"> Associative JavaScript array of custom event's custom properties. This field can
                be undefined if an event has no custom properties. Counterpart of <tt>TimetableEvent</tt>'s <tt>customProperties</tt>
                attribute. Note that changes made in the custom properties array on the client-side are not sent back to
                the server as part of the saved data.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>type</tt></td>
            <td class="confluenceTd"> Defines the type of an event. It is equal to <i>"reserved"</i> for reserved time
                events and is undefined for ordinary events.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>mainElement</tt></td>
            <td class="confluenceTd"> A reference to a DOM element that displays this event. This variable can be
                undefined if a corresponding event is not being shown on the currently displayed day.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>backgroundElement</tt></td>
            <td class="confluenceTd"> A reference to an additional DOM element that displays a background this event.
                This variable can be undefined if a corresponding event is not being shown on the currently displayed
                day.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>updatePresentation()</tt></td>
            <td class="confluenceTd"> Updates presentation for this event according to the current state of this event's
                fields.
            </td>
        </tr>
        </tbody>
    </table>
</div>