<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#DropDownField2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#DropDownField2.x-SpecifyingListofItems">Specifying List of Items</a></li>
        <li><a href="#DropDownField2.x-RestrictingInputtoListItems">Restricting Input to List Items</a></li>
        <li><a href="#DropDownField2.x-EnteringNonStringValues">Entering Non-String Values</a></li>
        <li><a href="#DropDownField2.x-SpecifyingChildComponents">Specifying Child Components</a></li>
        <li><a href="#DropDownField2.x-CreatingMultiColumnDropDownList">Creating Multi-Column Drop-Down List</a></li>
        <li><a href="#DropDownField2.x-AutoSuggestion">Auto-Suggestion</a></li>
        <li><a href="#DropDownField2.x-PartialLoadingofDropDownList">Partial Loading of Drop-Down List</a></li>
        <li><a href="#DropDownField2.x-AutoCompletion">Auto-Completion</a></li>
        <li><a href="#DropDownField2.x-KeyboardNavigation">Keyboard Navigation</a></li>
        <li><a href="#DropDownField2.x-AutoClosingDropDownList">Auto-Closing Drop-Down List</a></li>
        <li><a href="#DropDownField2.x-CustomizingAppearance">Customizing Appearance</a></li>
        <li><a href="#DropDownField2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#DropDownField2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#DropDownField2.x-ServerSideEventListeners">Server-Side Event Listeners</a></li>
        <li><a href="#DropDownField2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <b><cite>DropDownField</cite></b> is an input component which allows either type in a value or select
    one of the values from an attached drop-down list. The component provides a way to show a list of
    suggestions based on user input and the ability to auto-complete user input in the input field. The
    drop-down list can be displayed in multiple columns and contain other JSF components.</p>
<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/DropDownField%202.x/dropDown_closed.gif"
        style="border: 0px solid black"></span></p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/DropDownField%202.x/dropDownField.gif"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/dropdownfield/DropDownField_client.jsf">Online Demo</a>
</p>


<h4><a name="DropDownField2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#DropDownField2.x-AutoSuggestion">Ajax-based and client-side suggestion feature</a></li>
    <li><a href="#DropDownField2.x-AutoCompletion">Auto-completion</a></li>
    <li><a href="#DropDownField2.x-PartialLoadingofDropDownList">Efficient handling of large data sets</a></li>
    <li><a href="#DropDownField2.x-CreatingMultiColumnDropDownList">Ability to specify columns within a drop-down
        list</a></li>
    <li><a href="#DropDownField2.x-KeyboardNavigation">Keyboard navigation</a></li>
    <li><a href="#DropDownField2.x-SpecifyingChildComponents">Ability to embed JSF components</a></li>
    <li>Flexible <a href="#DropDownField2.x-CustomizingStyles">style</a> and <a
            href="#DropDownField2.x-CustomizingAppearance">appearance</a> customization
    </li>
    <li><a href="#DropDownField2.x-ClientSideEvents">Standard and component-specific client-side events</a></li>
</ul>


<h4><a name="DropDownField2.x-SpecifyingListofItems"></a>Specifying List of Items</h4>

<p>To add the <b><cite>DropDownField</cite></b> component to a page, use the <u>&lt;o:dropDownField&gt;</u> tag. There
    are three ways to specify items that will be displayed in the drop-down list. Regardless of the way you choose, each
    item is assigned a value that becomes a selected value of the <b><cite>DropDownField</cite></b> component once an
    appropriate item is selected. The item value can either be a String or an arbitrary Object. See the <a
            href="#DropDownField2.x-EnteringNonStringValues">Entering Non-String Values</a> section for details of
    setting up the <b><cite>DropDownField</cite></b> component for selection from a list of Objects rather than Strings.
</p>

<p>You can specify drop-down list items in the following ways:</p>
<ul>
    <li>Create a fixed list of values right on the JSF page. To do so, you should use the <u>&lt;o:dropDownItem&gt;</u>
        tag to specify each separate item. The <b>value</b> attribute of the <u>&lt;o:dropDownItem&gt;</u> tag can
        either be a String literal, which specifies a string value for this item, or a value binding expression, which
        refers to an Object that will be the value for this item. The example below shows the
        <b><cite>DropDownField</cite></b> component containing three items in the list.
    </li>
</ul>


<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Red"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Yellow"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Blue"</span>/&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>
<p><a name="DropDownField2.x-ChildComponents"></a><br>
    It is also possible to add child components to the <u>&lt;o:dropDownItem&gt;</u> tag. The following example
    demonstrates this feature using color definitions along with their names. Note that when a color is selected (for
    example, <i>"Red"</i>), the text field will display not the name of the color, but its hexadecimal value
    (<i>#FF0000</i>).</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"#FF0000"</span> &gt;
    &lt;h:graphicImage url=<span class="code-quote">"/important.gif"</span>/&gt;
    &lt;h:outputText value=<span class="code-quote">"Red"</span>/&gt;
  &lt;/o:dropDownItem&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"#FFFF00"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"Yellow"</span>/&gt;
  &lt;/o:dropDownItem&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"#0000FF"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"Blue"</span>/&gt;
  &lt;/o:dropDownItem&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>
<ul>
    <li>Retrieve the list of items from a backing bean. To do so, you should use the <u>&lt;o:dropDownItems&gt;</u> tag.
        The <b>value</b> attribute of the <u>&lt;o:dropDownItems&gt;</u> tag should be bound to the collection or array
        of <tt>org.openfaces.component.input.DropDownItem</tt> instances or item value objects:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBackingBean.dropDownItems}"</span>/&gt;
&lt;/o:dropDownField&gt;
</pre>
            </div>
        </div>
        <p>And here's how the <b>dropDownItems</b> property is defined in the <b>DropDownBackingBean</b> class:</p>

        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> List getDropDownItems() {
  List itemValues = Arrays.asList(<span class="code-keyword">new</span> <span class="code-object">String</span>[]{<span
            class="code-quote">"Red"</span>, <span class="code-quote">"Yellow"</span>, <span
            class="code-quote">"Blue"</span>});
  <span class="code-keyword">return</span> itemValues;
}
</pre>
            </div>
        </div>
    </li>
</ul>


<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    You can specify only non-null item value objects in any approach you use to specify drop-down list items.
</blockquote>


<p>A selected value of the <b><cite>DropDownField</cite></b> component can be maintained using the <b>value</b>
    attribute of <u>&lt;o:dropDownField&gt;</u> tag. The usage of this attribute is similar to that in standard JSF
    input components such as <u>&lt;h:inputText&gt;</u> or <u>&lt;h:selectOneMenu&gt;</u>. This attribute should be
    bound to either a String or an Object attribute depending on the type of item value objects. See the <a
            href="#DropDownField2.x-EnteringNonStringValues">Entering Non-String Values</a> section for details of
    entering non-string values in the <b><cite>DropDownField</cite></b> component.</p>

<p>Here's an example of using the <b>value</b> attribute.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField value="#{DropDownBackingBean.selectedColor}&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Red"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Yellow"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Blue"</span>/&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>
<p>You can specify the prompt text for the <b><cite>DropDownField</cite></b> component using the <b>promptText</b>
    attribute.<br>
    The prompt text is a label or short instruction placed inside the <b><cite>DropDownField</cite></b> component.The
    specified text will be shown to the user while the value of the <b><cite>DropDownField</cite></b> component is empty
    and disappear from the screen once user types something into the <b><cite>DropDownField</cite></b> or it gets input
    focus.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField value=<span class="code-quote">"#{DropDownBackingBean.selectedColor} promptText="</span>Specify the color"&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Red"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Yellow"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Blue"</span>/&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>
<p>You can customize the styles of the prompt text by using the <b>promptTextStyle</b> and <b>promptTextClass</b>
    attributes.</p>

<p>Like any JSF <b><cite>UIInput</cite></b> component, the <b><cite>DropDownField</cite></b> component supports the
    standard <b>validator</b>, <b>required</b>, <b>converter</b>, <b>immediate</b> and <b>disabled</b> attributes. For
    more information about them, see JavaServer Faces specification (section "EditableValueHolder").</p>

<h4><a name="DropDownField2.x-RestrictingInputtoListItems"></a>Restricting Input to List Items</h4>

<p>The <b><cite>DropDownField</cite></b> component is an input component where the user can enter a value either by
    typing it in or by selecting it from the drop-down list. So it acts as a combination of an ordinary input field
    (such as <u>&lt;h:inputText&gt;</u>) and a combo-box component (such as <u>&lt;h:selectOneMenu&gt;</u>). Therefore,
    unlike the usual combo-box component, the user can type in any value, not necessarily available in the drop-down
    list. In some cases, it may be required to restrict the input only to the values from the predefined list, which
    means that a component should act like a combo-box.</p>

<p>The <b><cite>DropDownField</cite></b> component provides this ability while also enabling you to use features like <a
        href="#DropDownField2.x-AutoSuggestion">auto-suggestion</a> and <a href="#DropDownField2.x-AutoCompletion">auto-completion</a>
    and many others. This behavior can be triggered by setting the <b>customValueAllowed</b> attribute to <i>"false"</i>.
    This attribute defines whether it is possible to specify only a value that exists in the list of drop-down items
    (<i>"false"</i>) or whether it is possible to enter any value (<i>"true"</i>).</p>

<h4><a name="DropDownField2.x-EnteringNonStringValues"></a>Entering Non-String Values</h4>

<p>With the <b><cite>DropDownField</cite></b> component, you can enter non-string values, too. For instance, you may
    need to select an object from a set of JavaBean objects read from the database. In this case, you will need to
    specify these non-string objects as the drop-down list item values (using <u>&lt;o:dropDownItem&gt;</u> or <u>&lt;o:dropDownItems&gt;</u>
    tags). In addition, the following requirements must be met:</p>
<ul>
    <li>The <b><cite>DropDownField</cite></b> component's <b>value</b> attribute should be bound to a property having
        the type of objects you are selecting from.
    </li>
    <li>A converter for the appropriate type of objects should be specified. It can either be specified using the
        <b><cite>DropDownField</cite></b> component's <b>converter</b> attribute, or there should be an application-wide
        converter for this type. The converter is used for both converting a selected item for display in the field and
        converting the entered text value back to the appropriate object type.
    </li>
</ul>


<h4><a name="DropDownField2.x-SpecifyingChildComponents"></a>Specifying Child Components</h4>

<p>From the previous section, you already know that you can specify any child components within the <b><cite>DropDownItem</cite></b>
    component. However, <b><cite>DropDownItem</cite></b> components are used only when you have a fixed number of items.
    For a dynamic or big set of items, it is more suitable to use the <b><cite>DropDownItems</cite></b> component, which
    cannot include child components. However, if you need to specify a set of components that should be rendered inside
    of all items, you can specify these components as children of the <u>&lt;o:dropDownField&gt;</u> tag.</p>

<p>Child components of the <u>&lt;o:dropDownField&gt;</u> tag are used to render each drop-down item. Note that the same
    child components of the <b><cite>DropDownField</cite></b> are rendered in every drop-down item. So in order for
    these components to display different data for each respective item, you should use a request-scope variable
    referring to the current item value object. The item value object is an object that you specify in the corresponding
    <u>&lt;o:dropDownItem&gt;</u> tag or an entry in the <u>&lt;o:dropDownItems&gt;</u> collection or array. The name of
    this variable should be specified using the <b>var</b> attribute of the <u>&lt;o:dropDownField&gt;</u> tag.</p>

<p>The following example shows the <b><cite>DropDownField</cite></b> component specified using child components:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField value=<span class="code-quote">"#{DropDownBean.selectedBGColor}"</span>
                 <span class="code-keyword">var</span>=<span class="code-quote">"color"</span>
                 converter=<span class="code-quote">"#{DropDownBean.colorConverter}"</span>&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBean.colors}"</span>/&gt;

  &lt;h:outputText styleClass=<span class="code-quote">"colorRect"</span> style=<span class="code-quote">"background: #{color.name};"</span>/&gt;
  &lt;h:outputText value=<span class="code-quote">"#{color.name}"</span>/&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>
<p>It is also possible to use child components of the <b><cite>DropDownField</cite></b> component with the <b><cite>DropDownItem</cite></b>
    components. The values of the <b><cite>DropDownItem</cite></b> components are available using a request-scope
    variable specified in the <b>var</b> attribute of the <u>&lt;o:dropDownField&gt;</u> tag.</p>

<p>Here is an example of specifying child components of the <b><cite>DropDownField</cite></b> component with the <u>&lt;o:dropDownItem&gt;</u>
    tags:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField value=<span class="code-quote">"#{DropDownBean.selectedFont}"</span>
                 <span class="code-keyword">var</span>=<span class="code-quote">"size"</span>&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"9pt"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"10pt"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"12pt"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"14pt"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"16pt"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"18pt"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"20pt"</span>/&gt;

  &lt;h:outputText value=<span class="code-quote">"#{size}"</span> style=<span
            class="code-quote">"font-size: #{size};"</span>/&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>
<p>Note that if you specified child components both for <u>&lt;o:dropDownItem&gt;</u> and <u>&lt;o:dropDownField&gt;</u>,
    the components specified in the <u>&lt;o:dropDownItem&gt;</u> tag take priority over the components specified for
    all items, and only the children of the respective <u>&lt;o:dropDownItem&gt;</u> tag are displayed for such items.
</p>

<h4><a name="DropDownField2.x-CreatingMultiColumnDropDownList"></a>Creating Multi-Column Drop-Down List</h4>

<p>The <b><cite>DropDownField</cite></b> component lets you specify a drop-down list to be displayed in multiple
    columns. The list of columns is specified using the <u>&lt;o:column&gt;</u> tags within the <u>&lt;o:dropDownField&gt;</u>
    tag. Child components of the <u>&lt;o:column&gt;</u> tag are used to render each cell of the current item just like
    in the <u>&lt;o:dataTable&gt;</u> component. As in case of specifying child components described in the previous
    section, you should use a request-scope variable referring to the current item data in order for child components to
    display different data for each respective item.&nbsp;</p>

<p>You can specify the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable-2.x#DataTable2.x-ColumnFacets">"header" and "footer" facets </a>,
    <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable-2.x#DataTable2.x-ColumnStyles">styles</a> and <a
            href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable-2.x#DataTable2.x-SpecifyingUserEvents">client-side events</a> for the <u>&lt;o:column&gt;</u>
    tag. Also, the <u>&lt;o:column&gt;</u> tag has the <b>width</b>, <b>align</b> and <b>valign</b> attributes that are
    rendered onto the <u>&lt;col&gt;</u> tag of the respective column. In addition, it is possible to group several
    columns using the <u>&lt;o:columnGroup&gt;</u> tag and add additional group headers. For more details about the <u>
        &lt;o:column&gt;</u> and <u>&lt;o:columnGroup&gt;</u> tags, see the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable-2.x">DataTable 2.x</a>
    component documentation.</p>

<p>Here's an example of specifying a multi-column drop-down list in the <b><cite>DropDownField</cite></b> component:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField value=<span class="code-quote">"#{DropDownBean.selectedBGColor}"</span>
                 <span class="code-keyword">var</span>=<span class="code-quote">"color"</span>
                 converter=<span class="code-quote">"#{DropDownBean.colorConverter}"</span>&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBean.colors}"</span>/&gt;
  &lt;o:column width=<span class="code-quote">"12px"</span>&gt;
    &lt;h:outputText styleClass=<span class="code-quote">"colorRect"</span> style=<span class="code-quote">"background: #{color.name};"</span>/&gt;
  &lt;/o:column&gt;
  &lt;o:column&gt;
    &lt;h:outputText value=<span class="code-quote">"#{color.name}"</span>/&gt;
  &lt;/o:column&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>

<h4><a name="DropDownField2.x-AutoSuggestion"></a>Auto-Suggestion</h4>

<p>The <b><cite>DropDownField</cite></b> component can be configured to display a list of suggestions based on the input
    entered partially by the user. When this feature is turned on, the list of suggestions is updated on-the-fly as the
    user types text, and the user can select one of the provided suggestions any time when appropriate. This feature
    makes it easier to find items by typing only part of their text. You can turn on the auto-suggestion feature with
    the <b>suggestionMode</b> attribute. By default, this attribute is set to <i>"none"</i>, which means that this
    feature is turned off.</p>

<p>The <b><cite>DropDownField</cite></b> component supports different auto-suggestion modes, each of which can be
    specified using one of the following values:</p>
<ul>
    <li><i>"stringStart"</i> - Shows suggestions that begin with the entered value (works on the client side.)</li>
    <li><i>"substring"</i> - Shows suggestions that contain the entered value (works on the client side.)</li>
    <li><i>"stringEnd"</i> - Shows suggestions that end with the entered value (works on the client side.)</li>
    <li><i>"all"</i> - Shows all drop-down items in the list of suggestions (works on the client side.)</li>
    <li><i>"custom"</i> - Sends an Ajax request when the user is entering a value and returns a list of suggestions from
        the server (works on the server side using Ajax.)
    </li>
</ul>


<p>The first four auto-suggestion modes work on client side and can be used to introduce the most robust suggestion
    functionality because no server round-trips are required in this case. However, this way is not efficient in case of
    large lists, because all of the suggestions must be preloaded on the client in these modes. To avoid
    resource-intensive preloading as well as to implement more flexible auto-suggestion scenarios, you can take
    advantage of the <i>"custom"</i> suggestion mode.</p>

<p>When you use the <i>"custom"</i> suggestion mode, the <b>value</b> attribute of the <b><cite>DropDownItems</cite></b>
    components should be bound to the method that returns the list of suggestions corresponding to the entered string.
    You can get the entered value from the <b><cite>DropDownField</cite></b> component using the <b>"searchString"</b>
    request-scope variable. To retrieve a variable by its name, you can use the <tt>org.openfaces.util.Faces.var(String
        varName)</tt> method. Note that the <b>"searchString"</b> variable can have a <i>null</i> value. The <i>null</i>
    value is passed when requesting the default suggestion items that should be shown by manual opening the <b><cite>DropDownField</cite></b>
    without typing any text.</p>

<p>The example below shows usage of the <i>"custom"</i> auto-suggestion mode:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField value=<span class="code-quote">"#{DropDownBean.city}"</span>
                 converter=<span class="code-quote">"#{DropDownBean.cityNameConverter}"</span>
                 suggestionMode=<span class="code-quote">"custom"</span>&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBean.cities}"</span>/&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>
<p>Here is how the above example can be implemented in the backing bean:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> List getCities() {
  <span class="code-object">String</span> searchString = Faces.<span class="code-keyword">var</span>(<span
            class="code-quote">"searchString"</span>, <span class="code-object">String</span>.class);
  List filteredCities = searchString == <span class="code-keyword">null</span>
    ? myCitiesDB.getDefaultCities()
    : myCitiesDB.findCitiesStartingWithText(searchString);
  <span class="code-keyword">return</span> filteredCities;
}
</pre>
    </div>
</div>
<p><a name="DropDownField2.x-SuggestionRelatedAttributes"></a><br>
    There are two attributes that control how auto-suggestion and <a href="#DropDownField2.x-AutoCompletion">auto-completion</a>
    features are activated. The integer <b>suggestionMinChars</b> attribute specifies the minimum number of characters
    that should be typed for auto-completion and auto-suggestion features to be activated. By default, the <b>suggestionMinChars</b>
    attribute is set to <i>0</i>, which means that drop-down suggestion list appears after the user types at least one
    character and remains opened when the user clears the typed text.</p>

<p>You can set a delay that should elapse after the last key press before starting auto-suggestion and auto-completion.
    The time period for this delay should be specified for the <b>suggestionDelay</b> attribute in milliseconds (by
    default, <i>"350"</i>). This attribute is particularly useful when it's necessary to avoid too many Ajax requests
    that are sent to the server while the user is typing text. With the <b>suggestionDelay</b> attribute, you send only
    one Ajax request when the user has stopped typing.</p>

<p>Here's an example of using the <b>suggestionMinChars</b> and <b>suggestionDelay</b> attributes:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField value=<span class="code-quote">"#{DropDownBean.selectedBGColor}"</span>
                 <span class="code-keyword">var</span>=<span class="code-quote">"color"</span>
                 suggestionMode=<span class="code-quote">"custom"</span>
                 suggestionDelay=<span class="code-quote">"200"</span>
                 suggestionMinChars=<span class="code-quote">"3"</span>
                 converter=<span class="code-quote">"#{DropDownBean.colorConverter}"</span>&gt;
...
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>

<h4><a name="DropDownField2.x-PartialLoadingofDropDownList"></a>Partial Loading of Drop-Down List</h4>

<p>When the user explicitly opens the component's drop-down list, the full list of unfiltered items is shown. By
    default, this whole list is preloaded to avoid additional requests and quickly show the drop-down list. In cases
    when there are too many items it is possible to customize how drop-down items are loaded. First, you should switch
    your DropDownField to a "custom" auto-suggestion mode, as described in the previous section. The algorithm for
    loading custom suggestions is the same as described there with some additions, which are described below in this
    section. </p>

<p>It is possible to customize how much items are preloaded with the <b>preloadedItemCount</b> attribute. By default, it
    is equal to <i>-1</i>, which means that all items are preloaded, but you can change it to <i>0</i> or any positive
    number. Whenever <b>preloadedItemCount</b> is set to a non-default value, only a part of items is preloaded, and the
    rest of items are loaded on demand when the drop-down list is scrolled to the end, if more items are available. So
    the list is loaded in portions in this case. The number of rows in a portion can be controlled with the
    <b>pageSize</b> attribute, which can be set to <i>-1</i> (a default value), or any positive number. The special
    value of <i>-1</i> means that all of the remaining rows should be preloaded.</p>

<p>Note that unless <b>pageSize</b> is set to <i>-1</i>, it is needed to declare one more attribute for partial data
    loading to work: the <b>totalItemCount</b> attribute, which should be declared as a value binding expression that
    returns the total number of rows in the unfiltered list.</p>

<p>As it was already mentioned, the DropDownField component should have the "custom" auto-suggestion mode for partial
    loading to work. Just like described in the previous section, the method which returns data for the DropDownField
    component should use the <b>"searchString"</b> variable for looking up the records. In addition to this, it should
    also use the following two variables: <b>"pageStart"</b>, and <b>"pageSize"</b>. These are integer variables which
    specify the range of records in the result set which is currently being requested. This way only the portion that
    needs to be shown will have to be loaded from the database. Here's a modification of the <tt>getCities()</tt> method
    from the previous section, which is adapted for partial list loading:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> List getCities() {
  <span class="code-object">String</span> searchString = Faces.<span class="code-keyword">var</span>(<span
            class="code-quote">"searchString"</span>, <span class="code-object">String</span>.class);
  <span class="code-object">int</span> pageStart = Faces.<span class="code-keyword">var</span>(<span class="code-quote">"pageStart"</span>, <span
            class="code-object">Integer</span>.class);
  <span class="code-object">int</span> pageSize = Faces.<span class="code-keyword">var</span>(<span class="code-quote">"pageSize"</span>, <span
            class="code-object">Integer</span>.class);
  List filteredCities = searchString == <span class="code-keyword">null</span>
    ? myCitiesDB.getAllCities(pageStart, pageSize)
    : myCitiesDB.findCitiesStartingWithText(searchString, pageStart, pageSize);
  <span class="code-keyword">return</span> filteredCities;
}
</pre>
    </div>
</div>

<p>The <tt>getAllCities()</tt> and <tt>findCitiesStartingWithText</tt> methods here are supposed to issue database
    queries which return a range of records starting from the record whose number is specified with the
    <tt>pageStart</tt> variable, and return the maximum of <tt>pageSize</tt> records.</p>

<h4><a name="DropDownField2.x-AutoCompletion"></a>Auto-Completion</h4>

<p>The <b><cite>DropDownField</cite></b> component provides the auto-completion feature which in addition to
    auto-suggestion can be used to simplify selection of a value among the items specified with the <u>&lt;o:dropDownItem&gt;</u>
    or <u>&lt;o:dropDownItems&gt;</u> tags. When auto-completion is turned on, the <b><cite>DropDownField</cite></b>
    component completes partially entered text in the input field. The text is completed to the first drop-down item
    that starts with the typed text. The part added as a result of auto-completion is marked as selected.</p>

<p>The auto-completion feature can be turned on by setting the <b>autoComplete</b> attribute to <i>"true"</i> (default
    is <i>"false"</i>). Auto-completion, like the auto-suggestion feature, also depends on the <a
            href="#DropDownField2.x-SuggestionRelatedAttributes">suggestionMinChars and suggestionDelay</a> attributes,
    described in the previous section.</p>

<p>Below is an example of using the <b>autoComplete</b> attribute:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField value=<span class="code-quote">"#{DropDownBean.selectedBGColor}"</span>
                 <span class="code-keyword">var</span>=<span class="code-quote">"color"</span>
                 autoComplete=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                 suggestionDelay=<span class="code-quote">"200"</span>
                 suggestionMinChars=<span class="code-quote">"3"</span>
                 converter=<span class="code-quote">"#{DropDownBean.colorConverter}"</span>&gt;
...
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>

<h4><a name="DropDownField2.x-KeyboardNavigation"></a>Keyboard Navigation</h4>

<p>The <b><cite>DropDownField</cite></b> component supports keyboard navigation. The user can open a drop-down list by
    using the Down Arrow key. After opening a drop-down list, the user can navigate between drop-down items with the Up
    Arrow, Down Arrow, Home, End, Page Up, Page Down keys and then select an item with the Enter key. To close the list
    without changing the value, the user can press the Esc key.</p>

<h4><a name="DropDownField2.x-AutoClosingDropDownList"></a>Auto-Closing Drop-Down List</h4>

<p>By default, the drop-down list in the <b><cite>DropDownField</cite></b> component behaves like an ordinary combo box,
    i.e. it is hidden until the user clicks the drop-down button. Once the list is opened, it remains visible until the
    user selects an item or closes the list explicitly. To close the list without changing the value, the user can
    either press the Esc key or click anywhere outside of the component. However, in addition to the ability to close
    the drop-down list manually, you can specify a time period after which the list is closed automatically. To do so,
    set the time (in milliseconds) in the <b>timeout</b> attribute. The value of <b>timeout</b> equal to -1 (default)
    means that the drop-down list should not be closed automatically.</p>

<p>In the example below, the drop-down list closes in 3000 milliseconds (or 3 seconds):</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField timeout=<span class="code-quote">"3000"</span>&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBackingBean.dropDownItems}"</span>/&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>

<h4><a name="DropDownField2.x-CustomizingAppearance"></a>Customizing Appearance</h4>

<p>You can set an image for the drop-down button by using the <b>buttonImageUrl</b> attribute. The
    <b>buttonAlignment</b> attribute lets you specify whether the drop-down button is positioned to the right or to the
    left of the component. This attribute can take the <i>"right"</i> or <i>"left"</i> values only. The default location
    of the button is to the right of the input field.</p>

<p>In the example below, the drop-down button is left-aligned:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField buttonAlignment=<span class="code-quote">"left"</span>/&gt;
</pre>
    </div>
</div>
<p>In most cases, the width of the drop-down list is the same as the width of the <b><cite>DropDownField</cite></b>
    component itself. However, if the content of the list is too wide to fit in the <b><cite>DropDownField</cite></b>,
    the width of the drop-down list can exceed the width of the component. In this case, you can specify alignment of
    the drop-down list with the <b>listAlignment</b> attribute by setting its value to <i>"left"</i> (default), <i>"right"</i> or <i>"justified"</i>.
    The default left alignment means that the left edge of the drop-down list is aligned with the left edge of the
    <b><cite>DropDownField</cite></b> component.</p>

<p>The following example shows the <b><cite>DropDownField</cite></b> component with a right-aligned drop-down list.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField listAlignment=<span class="code-quote">"right"</span>&gt;
...
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>
<p>You can specify the maximum height and width of the drop-down list using the <b>height</b> and <b>width</b>
    properties of the <b>listStyle</b> attribute. If the number of drop-down items is too large to fit in the height of
    the drop-down list, a scroll is added.</p>

<p>Like the HTML &lt;input&gt; tag, <u>&lt;o:dropDownField&gt;</u> supports the <b>title</b>, <b>tabindex</b>, <b>accesskey</b>,
    and <b>maxlength</b> attributes. These attributes are rendered for a nested input field of the <b><cite>DropDownField</cite></b>
    component. Note that the <b>maxlength</b> attribute affects only the maximum number of characters that a user can
    type, but it is still possible to select any text from the drop-down list no matter how long it is.</p>

<h4><a name="DropDownField2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>You can apply styles for any part of the <b><cite>DropDownField</cite></b> component, both when it's in the normal
    and rollover states. The table below lists all style attributes:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Part of component</th>
            <th class="confluenceTh"> Style attributes</th>
            <th class="confluenceTh"> Class attributes</th>
            <th class="confluenceTh"> Rollover style attributes</th>
            <th class="confluenceTh"> Rollover class attributes</th>
            <th class="confluenceTh"> Focused style attributes</th>
            <th class="confluenceTh"> Focused class attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire <b><cite>DropDownField</cite></b> component</td>
            <td class="confluenceTd"><b>style</b></td>
            <td class="confluenceTd"><b>styleClass</b></td>
            <td class="confluenceTd"><b>rolloverStyle</b></td>
            <td class="confluenceTd"><b>rolloverClass</b></td>
            <td class="confluenceTd"><b>focusedStyle</b></td>
            <td class="confluenceTd"><b>focusedClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Input field</td>
            <td class="confluenceTd"><b>fieldStyle</b></td>
            <td class="confluenceTd"><b>fieldClass</b></td>
            <td class="confluenceTd"><b>rolloverFieldStyle</b></td>
            <td class="confluenceTd"><b>rolloverFieldClass</b></td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Drop-down button</td>
            <td class="confluenceTd"><b>buttonStyle</b></td>
            <td class="confluenceTd"><b>buttonClass</b></td>
            <td class="confluenceTd"><b>rolloverButtonStyle</b></td>
            <td class="confluenceTd"><b>rolloverButtonClass</b></td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Pressed drop-down button</td>
            <td class="confluenceTd"><b>pressedButtonStyle</b></td>
            <td class="confluenceTd"><b>pressedButtonClass</b></td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Drop-down list</td>
            <td class="confluenceTd"><b>listStyle</b></td>
            <td class="confluenceTd"><b>listClass</b></td>
            <td class="confluenceTd"><b>rolloverListStyle</b></td>
            <td class="confluenceTd"><b>rolloverListClass</b></td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> List item</td>
            <td class="confluenceTd"><b>listItemStyle</b></td>
            <td class="confluenceTd"><b>listItemClass</b></td>
            <td class="confluenceTd"><b>rolloverListItemStyle</b></td>
            <td class="confluenceTd"><b>rolloverListItemClass</b></td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Odd list item, if different from <b>listItemStyle</b></td>
            <td class="confluenceTd"><b>oddListItemStyle</b></td>
            <td class="confluenceTd"><b>oddListItemClass</b></td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Header row in a multi-column drop-down list <br class="atl-forced-newline"></td>
            <td class="confluenceTd"><b>listHeaderRowStyle</b></td>
            <td class="confluenceTd"><b>listHeaderRowClass</b></td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Footer row in a multi-column drop-down list</td>
            <td class="confluenceTd"><b>listFooterRowStyle</b></td>
            <td class="confluenceTd"><b>listFooterRowClass</b></td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
        </tr>
        </tbody>
    </table>
</div>

<p>This example shows usage of one class attribute and two style attributes for the <b><cite>DropDownField</cite></b>
    component.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">.dropDownList {
   background-color: red;
   }
...
&lt;o:dropDownField
        style=<span class="code-quote">"border-style: solid; border-width: 1px; border-color: silver;"</span>
        listClass=<span class="code-quote">"dropDownList"</span>
        rolloverButtonStyle=<span class="code-quote">"background-color: #ECECEC;"</span>&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBackingBean.dropDownItems}"</span>/&gt;
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>
<p>When you need to customize styles for grid lines in a multi-column drop-down list, use the following attributes:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <td class="confluenceTd"> Horizontal lines in the drop-down list</td>
            <td class="confluenceTd"><b>horizontalGridLines</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Vertical lines in the drop-down list</td>
            <td class="confluenceTd"><b>verticalGridLines</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> A line that separates the header from drop-down items</td>
            <td class="confluenceTd"><b>headerHorizSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Vertical lines between column headers</td>
            <td class="confluenceTd"><b>headerVertSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> A line that separates the footer from drop-down items</td>
            <td class="confluenceTd"><b>footerHorizSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Vertical lines between column footers</td>
            <td class="confluenceTd"><b>footerVertSeparator</b></td>
        </tr>
        </tbody>
    </table>
</div>

<blockquote>
<img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    All style attributes for a multi-column drop-down list should be specified as the CSS "border" property but without
    the prefix "border:".
</blockquote>

<p>Here's an example of applying styles to the grid lines of the drop-down list:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:dropDownField value=<span class="code-quote">"#{DropDownBean.selectedColor}"</span>
                 horizontalGridLines=<span class="code-quote">"1px dotted gray"</span>
                 verticalGridLines=<span class="code-quote">"1px dotted gray"</span>
                 headerHorizSeparator=<span class="code-quote">"3px solid gray"</span>
                 headerVertSeparator=<span class="code-quote">"1px solid gray"</span>
                 footerHorizSeparator=<span class="code-quote">"3px solid gray"</span>
                 footerVertSeparator=<span class="code-quote">"1px solid gray"</span>&gt;
  ...
&lt;/o:dropDownField&gt;
</pre>
    </div>
</div>

<h4><a name="DropDownField2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <b><cite>DropDownField</cite></b> component supports the following standard client-side events: <b>onchange</b>,
    <b>onkeypress</b>, <b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>,
    <b>onmousemove</b>, <b>onfocus</b>, <b>onblur</b>, <b>onkeydown</b>, <b>onkeyup</b>.</p>

<p>Please note that the mouse events work for the entire <b><cite>DropDownField</cite></b> component except for the
    drop-down list, while the keyboard events also work for the drop-down list. In addition, the
    <b><cite>DropDownField</cite></b> component provides two specific events:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Event name</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>ondropdown</b></td>
            <td class="confluenceTd"> Occurs when the drop-down list is opened.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>oncloseup</b></td>
            <td class="confluenceTd"> Occurs when the drop-down list is closed.</td>
        </tr>
        </tbody>
    </table>
</div>


<p>Note that when registering events on client-side (e.g. with JavaScript), there are some exceptions to the standard
    way of adding events for the <b>onchange</b>, and <b>onkeypress</b> events. To assign handlers for these events on
    client-side, you should assign the <tt>onchange_adapted</tt> and <tt>onkeypress_adapted</tt> fields of the component
    instance instead of the <tt>onchange</tt> and <tt>onkeypress</tt> ones. This exception is only applicable when
    assigning event handlers dynamically on client-side, and you can use the event attributes mentioned above as usual
    if you're specifying them on server-side (e.g. in the xhtml file).</p>

<h4><a name="DropDownField2.x-ServerSideEventListeners"></a>Server-Side Event Listeners</h4>

<p>Given that the <b><cite>DropDownField</cite></b> component is a <b><cite>UIInput</cite></b> component, it can fire
    <tt>javax.faces.event.ValueChangeEvent</tt> just like any other <b><cite>UIInput</cite></b> component does. To
    handle a value change event on the server side, the <b>valueChangeListener</b> attribute should be used in the same
    way as for the <b><cite>HTMLInputText</cite></b> component. You can also add a value change listener to the
    component by using the <u>&lt;f:valueChangeListener&gt;</u> tag.</p>

<h4><a name="DropDownField2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <b><cite>DropDownField</cite></b> component are listed below:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getValue()</tt></td>
            <td class="confluenceTd"> Gets the value from the <b><cite>DropDownField</cite></b> component on which this
                method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setValue (value)</tt></td>
            <td class="confluenceTd"> Sets the value for the <b><cite>DropDownField</cite></b> component on which this
                method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>dropDown()</tt></td>
            <td class="confluenceTd"> Opens the drop-down list for the <b><cite>DropDownField</cite></b> component on
                which this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>closeUp()</tt></td>
            <td class="confluenceTd"> Closes the drop-down list for the <b><cite>DropDownField</cite></b> component on
                which this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>isOpened()</tt></td>
            <td class="confluenceTd"> Returns <i>"true"</i> if the drop-down list is opened.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getDisabled()</tt></td>
            <td class="confluenceTd"> Returns a boolean value that specifies whether this component is disabled.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setDisabled(disabled)</tt></td>
            <td class="confluenceTd"> Specifies whether the component should be in a disabled state.</td>
        </tr>
        </tbody>
    </table>
</div>