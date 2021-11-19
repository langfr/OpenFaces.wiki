<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#SuggestionField2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#SuggestionField2.x-SpecifyingListofItems">Specifying List of Items</a></li>
        <li><a href="#SuggestionField2.x-RestrictingInputtoListItemsOnly">Restricting Input to List Items Only</a></li>
        <li><a href="#SuggestionField2.x-EnteringNonStringValues">Entering Non-String Values</a></li>
        <li><a href="#SuggestionField2.x-SpecifyingChildComponents">Specifying Child Components</a></li>
        <li><a href="#SuggestionField2.x-CreatingMultiColumnSuggestionList">Creating Multi-Column Suggestion List</a>
        </li>
        <li><a href="#SuggestionField2.x-AutoSuggestion">Auto-Suggestion</a></li>
        <li><a href="#SuggestionField2.x-PartialLoadingofDropDownList">Partial Loading of Drop-Down List</a></li>
        <li><a href="#SuggestionField2.x-AutoCompletion">Auto-Completion</a></li>
        <li><a href="#SuggestionField2.x-KeyboardNavigation">Keyboard Navigation</a></li>
        <li><a href="#SuggestionField2.x-CustomizingAppearance">Customizing Appearance</a></li>
        <li><a href="#SuggestionField2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#SuggestionField2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#SuggestionField2.x-ServerSideEventListeners">Server-Side Event Listeners</a></li>
        <li><a href="#SuggestionField2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <cite>SuggestionField</cite> component is an input component that shows a list of suggestions based
    on user input and completes user input right in the input field. It has a similar functionality to <a
            href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DropDownField+2.x" title="DropDownField 2.x">DropDownField</a>, but unlike
    <cite>DropDownField</cite> it looks like a plain text field. You can create a multi-column drop-down
    list and embed JSF components into it.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/suggestionField/1-suggestionField_closed.gif"
        style="border: 0px solid black"></span></p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/suggestionField/2-suggestionField.gif"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/suggestionfield/" class="external-link" rel="nofollow">Online
        Demo</a></p>

<h4><a name="SuggestionField2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#SuggestionField2.x-AutoSuggestion">Ajax-based and client-side suggestion feature</a></li>
    <li><a href="#SuggestionField2.x-AutoCompletion">Auto-completion</a></li>
    <li><a href="#SuggestionField2.x-PartialLoadingofDropDownList">Efficient handling of large data sets</a></li>
    <li><a href="#SuggestionField2.x-CreatingMultiColumnSuggestionList">Ability to create a multi-column suggestion
        list</a></li>
    <li><a href="#SuggestionField2.x-SpecifyingChildComponents">Ability to embed JSF components</a></li>
    <li><a href="#SuggestionField2.x-KeyboardNavigation">Keyboard navigation</a></li>
    <li>Flexible <a href="#SuggestionField2.x-CustomizingStyles">style</a> and <a
            href="#SuggestionField2.x-CustomizingAppearance">appearance</a> customization
    </li>
    <li><a href="#SuggestionField2.x-ClientSideEvents">Standard and component-specific client-side events</a></li>
</ul>


<h4><a name="SuggestionField2.x-SpecifyingListofItems"></a>Specifying List of Items</h4>

<p>To add the <cite>SuggestionField</cite> component to a page, use the <u>&lt;o:suggestionField&gt;</u> tag. In order
    for the <a href="#SuggestionField2.x-AutoSuggestion">input suggestion</a> feature to work properly, you should
    specify a list of suggestion items. There are three ways of specifying suggestion items. Regardless of the way you
    choose, each item is assigned a value that becomes a value of the <cite>SuggestionField</cite> component once an
    appropriate item is selected. The item value can either be a String or an arbitrary Object. See the <a
            href="#SuggestionField2.x-EnteringNonStringValues">Entering Non-String Values</a> section for details of
    setting up the <cite>SuggestionField</cite> component for selection from a list of Objects rather than Strings.</p>

<p>You can use the following ways to specify the list of suggestion items:</p>
<ul>
    <li>To create a fixed list of values right on the JSF page. To do so, you should use the <u>
        &lt;o:dropDownItem&gt;</u> tag to specify each separate item. The <b>value</b> attribute of the <u>&lt;o:dropDownItem&gt;</u>
        tag can either be a String literal, which specifies a string value for this item, or a value binding expression,
        which refers to an Object that will be the value for this item. The example below shows the <cite>SuggestionField</cite>
        component containing three items in the list.
    </li>
</ul>


<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Red"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Yellow"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Blue"</span>/&gt;
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>
<p><a name="SuggestionField2.x-ChildComponents"></a><br>
    It is also possible to add child components to the <u>&lt;o:dropDownItem&gt;</u> tag. The following example
    demonstrates this feature using color definitions along with their names. Note that when a color is selected (for
    example, <i>"Red"</i>), the text field will display not the name of the color, but its hexadecimal value
    (<i>#FF0000</i>).</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField&gt;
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
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>
<ul>
    <li>Retrieve the list of items from a backing bean. To do so, you should use the <u>&lt;o:dropDownItems&gt;</u> tag.
        The <b>value</b> attribute of the <u>&lt;o:dropDownItems&gt;</u> tag should be bound to the collection or array
        of <tt>org.openfaces.component.input.DropDownItem</tt> instances or item value objects:
    </li>
</ul>


<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBackingBean.dropDownItems}"</span>/&gt;
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>
<p>Here's how the <b>dropDownItems</b> property is defined in the <b>DropDownBackingBean</b> class:</p>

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
<ul>
    <li>Combine the two aforementioned approaches by specifying the <u>&lt;o:dropDownItem&gt;</u> and <u>&lt;o:dropDownItems&gt;</u>
        tags in any order you need.

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif"/>
    You can specify only non-null item value objects in any approach you use to specify suggestion
                        list items.
</blockquote>

        <p>A value of the <cite>SuggestionField</cite> component can be maintained using the <b>value</b> attribute of
            <u>&lt;o:dropDownItems&gt;</u> tag. The usage of this attribute is similar to that in standard JSF input
            components such as <u>&lt;h:inputText&gt;</u> or <u>&lt;h:selectOneMenu&gt;</u>. This attribute should be
            bound to either a String or an Object attribute depending on the type of item value objects. See the <a
                    href="#SuggestionField2.x-EnteringNonStringValues">Entering Non-String Values</a> section for
            details of entering non-string values in the <cite>SuggestionField</cite> component.<br>
            Here's an example of using the <b>value</b> attribute.</p>

        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField value="#{DropDownBackingBean.selectedColor}&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Red"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Yellow"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Blue"</span>/&gt;
&lt;/o:suggestionField&gt;
</pre>
            </div>
        </div>
        <p>You can specify the prompt text for the <cite>SuggestionField</cite> component using the <b>promptText</b>
            attribute.<br>
            The prompt text is a label or short instruction placed inside the <cite>SuggestionField</cite> component.The
            specified text will be shown to the user while the value of the <cite>SuggestionField</cite> component is
            empty and disappear from the screen once user types something into the <cite>SuggestionField</cite> or it
            gets input focus.</p>

        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField value=<span
        class="code-quote">"#{DropDownBackingBean.selectedColor}"</span> promptText=<span class="code-quote">"Select the color"</span>&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Red"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Yellow"</span>/&gt;
  &lt;o:dropDownItem value=<span class="code-quote">"Blue"</span>/&gt;
&lt;/o:suggestionField&gt;
</pre>
            </div>
        </div>
        <p>You can customize the styles of the prompt text by using the <b>promptTextStyle</b> and
            <b>promptTextClass</b> attributes.</p></li>
</ul>


<p>Like any JSF <cite>UIInput</cite> component, the <cite>SuggestionField</cite> component supports the standard <b>validator</b>,
    <b>required</b>, <b>converter</b>, <b>immediate</b> and <b>disabled</b> attributes. For more information about them,
    see JavaServer Faces specification (section "EditableValueHolder").<br>
    Note that if you want to reload <cite>SuggestionField</cite> component using RichFaces Ajax framework you will have
    to wrap <cite>SuggestionField</cite> component into any JSF container component and reload that container component.
    For example you can use the <u>&lt;h:panelGroup&gt;</u> tag as a container. There's no such restriction when using
    the OpenFaces Ajax features.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:panelGroup id=<span class="code-quote">"containerForSuggestionField"</span>&gt;
    &lt;o:suggestionField value="#{DropDownBackingBean.selectedColor}&gt;
        &lt;o:dropDownItem value=<span class="code-quote">"Red"</span>/&gt;
        &lt;o:dropDownItem value=<span class="code-quote">"Yellow"</span>/&gt;
        &lt;o:dropDownItem value=<span class="code-quote">"Blue"</span>/&gt;
    &lt;/o:suggestionField&gt;
&lt;/h:panelGroup&gt;
</pre>
    </div>
</div>

<h4><a name="SuggestionField2.x-RestrictingInputtoListItemsOnly"></a>Restricting Input to List Items Only</h4>

<p>The user can type in any value, not necessarily available in the suggestion list. In some cases, it may be required
    to restrict the input only to the values from the predefined list. The <cite>SuggestionField</cite> component
    provides this ability while also enabling you to use features like <a href="#SuggestionField2.x-AutoSuggestion">auto-suggestion</a>
    and <a href="#SuggestionField2.x-AutoCompletion">auto-completion</a> and many others. This behavior can be triggered
    by setting the <b>customValueAllowed</b> attribute to <i>"false"</i>. This attribute defines whether it is possible
    to specify only a value that exists in the list of suggestions (<i>"false"</i>) or whether it is possible to enter
    any value (<i>"true"</i>).</p>

<h4><a name="SuggestionField2.x-EnteringNonStringValues"></a>Entering Non-String Values</h4>

<p>With the <cite>SuggestionField</cite> component, you can enter non-string values, too. For instance, you may need to
    select an object from a set of JavaBean objects read from the database. In this case, you will need to specify these
    non-string objects as suggestion item values (using <u>&lt;o:dropDownItem&gt;</u> or <u>&lt;o:dropDownItems&gt;</u>
    tags). In addition, the following requirements must be met:</p>
<ul>
    <li>The <cite>SuggestionField</cite> component's <b>value</b> attribute should be bound to a property having the
        type of objects you are selecting from.
    </li>
    <li>A converter for the appropriate type of objects should be specified. It can either be specified using the <cite>SuggestionField</cite>
        component's <b>converter</b> attribute, or there should be an application-wide converter for this type. The
        converter is used for both converting a selected item for display in the field and converting the entered text
        value back to the appropriate object type.
    </li>
</ul>


<h4><a name="SuggestionField2.x-SpecifyingChildComponents"></a>Specifying Child Components</h4>

<p>From the previous section, you already know that you can specify any child components within the
    <cite>DropDownItem</cite> component. However, <cite>DropDownItem</cite> components are used only when you have a
    fixed number of items. For a dynamic or big set of items, it is more suitable to use the <cite>DropDownItems</cite>
    component, which cannot include child components. However, if you need to specify a set of components that should be
    rendered inside of all items, you can specify these components as children of the <u>&lt;o:suggestionField&gt;</u>
    tag.</p>

<p>Child components of the <u>&lt;o:suggestionField&gt;</u> tag are used to render each suggestion item. Note that the
    same child components of the <cite>SuggestionField</cite> are rendered in every suggestion item. So in order for
    these components to display different data for each respective item, you should use a request-scope variable
    referring to the current item value object. The item value object is an object that you specify in the corresponding
    <u>&lt;o:dropDownItem&gt;</u> tag or an entry in the <u>&lt;o:dropDownItems&gt;</u> collection or array. The name of
    this variable should be specified using the <b>var</b> attribute of the <u>&lt;o:suggestionField&gt;</u> tag.</p>

<p>In the example below, the <cite>SuggestionField</cite> component is specified using child components:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField value=<span class="code-quote">"#{DropDownBean.selectedBGColor}"</span>
                 <span class="code-keyword">var</span>=<span class="code-quote">"color"</span>
                 converter=<span class="code-quote">"#{DropDownBean.colorConverter}"</span>&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBean.colors}"</span>/&gt;

  &lt;h:outputText styleClass=<span class="code-quote">"colorRect"</span> style=<span class="code-quote">"background: #{color.name};"</span>/&gt;
  &lt;h:outputText value=<span class="code-quote">"#{color.name}"</span>/&gt;
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>
<p>It is also possible to use child components of the <cite>SuggestionField</cite> component with the
    <cite>DropDownItem</cite> components. The values of the <cite>DropDownItem</cite> components are available using a
    request-scope variable specified in the <b>var</b> attribute of the <u>&lt;o:suggestionField&gt;</u> tag.</p>

<p>Here is an example of specifying child components of the <cite>SuggestionField</cite> component with the <u>&lt;o:dropDownItem&gt;</u>
    tags:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField value=<span class="code-quote">"#{DropDownBean.selectedFont}"</span>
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
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>
<p>Note that if you specify child components both for <u>&lt;o:dropDownItem&gt;</u> and <u>&lt;o:suggestionField&gt;</u>,
    the components specified in the <u>&lt;o:dropDownItem&gt;</u> tag take priority over the components specified for
    all items, and only the children of the respective <u>&lt;o:dropDownItem&gt;</u> tag are displayed for such items.
</p>

<h4><a name="SuggestionField2.x-CreatingMultiColumnSuggestionList"></a>Creating Multi-Column Suggestion List</h4>

<p>The <cite>SuggestionField</cite> component lets you specify a suggestion list to be displayed in multiple columns.
    The list of columns is specified using the <u>&lt;o:column&gt;</u> tags within the <u>&lt;o:suggestionField&gt;</u>
    tag. Child components of the <u>&lt;o:column&gt;</u> tag are used to render each cell of the current item just like
    in the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable+2.x" title="DataTable 2.x">DataTable 2.x</a> component. As in case of
    specifying child components described in the previous section, you should use a request-scope variable referring to
    the current item data in order for child components to display different data for each respective item.</p>

<p>You can specify the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable+2.x#DataTable2.x-ColumnFacets">"header" and "footer" facets </a>,
    <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable+2.x#DataTable2.x-ColumnStyles">styles</a> and <a
            href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable+2.x#DataTable2.x-SpecifyingUserEvents">client-side events</a> for the <u>&lt;o:column&gt;</u>
    tag. Also, the <u>&lt;o:column&gt;</u> tag has the <b>width</b>, <b>align</b> and <b>valign</b> attributes that are
    rendered onto the <u>&lt;col&gt;</u> tag of the respective column. In addition, it is possible to group several
    columns using the <u>&lt;o:columnGroup&gt;</u> tag and add additional group headers. For more details about the <u>
        &lt;o:column&gt;</u> and <u>&lt;o:columnGroup&gt;</u> tags, see the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable+2.x"
                                                                               title="DataTable 2.x">DataTable 2.x</a>
    component documentation.</p>

<p>Here's an example of specifying a multi-column suggestion list in the <cite>SuggestionField</cite> component:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField value=<span class="code-quote">"#{DropDownBean.selectedBGColor}"</span>
                 <span class="code-keyword">var</span>=<span class="code-quote">"color"</span>
                 converter=<span class="code-quote">"#{DropDownBean.colorConverter}"</span>&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBean.colors}"</span>/&gt;
  &lt;o:column width=<span class="code-quote">"12px"</span>&gt;
    &lt;h:outputText styleClass=<span class="code-quote">"colorRect"</span> style=<span class="code-quote">"background: #{color.name};"</span>/&gt;
  &lt;/o:column&gt;
  &lt;o:column&gt;
    &lt;h:outputText value=<span class="code-quote">"#{color.name}"</span>/&gt;
  &lt;/o:column&gt;
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>

<h4><a name="SuggestionField2.x-AutoSuggestion"></a>Auto-Suggestion</h4>

<p>The <cite>SuggestionField</cite> component displays a list of suggestions based on the input entered partially by the
    user. The list of suggestions is updated on-the-fly as the user types text, and the user can select one of the
    provided suggestions any time when appropriate. This feature makes it easier to find items by typing only part of
    their text. You can turn off the auto-suggestion feature with the <b>suggestionMode</b> attribute. By default, this
    attribute is set to <i>"stringStart"</i>.</p>

<p>The <cite>SuggestionField</cite> component supports different auto-suggestion modes, each of which can be specified
    using one of the following values:</p>
<ul>
    <li><i>"stringStart"</i> - Shows suggestions that begin with the entered value (works on the client side.)</li>
    <li><i>"substring"</i> - Shows suggestions that contain the entered value (works on the client side.)</li>
    <li><i>"stringEnd"</i> - Shows suggestions that end with the entered value (works on the client side.)</li>
    <li><i>"all"</i> - Shows all suggestion items in the list of suggestions (works on the client side.)</li>
    <li><i>"custom"</i> - Sends an Ajax request when the user is entering a value and returns a list of suggestions from
        the server (works on the server side using Ajax.)
    </li>
</ul>


<p>The first four auto-suggestion modes work on client side and can be used to introduce the most robust suggestion
    functionality because no server round-trips are required in this case. However, this way is not efficient in case of
    large lists, because all of the suggestions must be preloaded on the client in these modes. To avoid
    resource-intensive preloading as well as to implement more flexible auto-suggestion scenarios, you can take
    advantage of the <i>"custom"</i> suggestion mode.</p>

<p>When you use the <i>"custom"</i> suggestion mode, the <b>value</b> attribute of the <cite>DropDownItems</cite>
    components should be bound to the method that returns the list of suggestions corresponding to the entered string.
    You can get the entered value from the <cite>SuggestionField</cite> component using the <b>"searchField"</b>
    request-scope variable. To retrieve a variable by its name, you can use the <tt>org.openfaces.util.Faces.var(String
        varName)</tt> method.</p>

<p>The example below shows usage of the <i>"custom"</i> auto-suggestion mode:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField value=<span class="code-quote">"#{DropDownBean.city}"</span>
                 converter=<span class="code-quote">"#{DropDownBean.cityNameConverter}"</span>
                 suggestionMode=<span class="code-quote">"custom"</span>&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBean.cities}"</span>/&gt;
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>
<p>Here is how the above example can be implemented in the backing bean:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> List getCities() {
  <span class="code-object">String</span> searchString = Faces.<span class="code-keyword">var</span>(<span
            class="code-quote">"searchString"</span>, <span class="code-object">String</span>.class);
  List filteredCities = myCitiesDB.findCitiesStartingWithText(searchString);
  <span class="code-keyword">return</span> filteredCities;
}
</pre>
    </div>
</div>
<p><a name="SuggestionField2.x-SuggestionRelatedAttributes"></a><br>
    There are two attributes that control how auto-suggestion and <a href="#SuggestionField2.x-AutoCompletion">auto-completion</a>
    features are activated. The integer <b>suggestionMinChars</b> attribute specifies the minimum number of characters
    that should be typed for auto-completion and auto-suggestion features to be activated. By default, the <b>suggestionMinChars</b>
    attribute is set to <i>"2"</i>.</p>

<p>You can set a delay that should elapse after the last key press before starting auto-suggestion and auto-completion.
    The time period for this delay should be specified for the <b>suggestionDelay</b> attribute in milliseconds (by
    default, <i>"350"</i>). This attribute is particularly useful when it's necessary to avoid too many Ajax requests
    that are sent to the server while the user is typing text. With the <b>suggestionDelay</b> attribute, you send only
    one Ajax request when the user has stopped typing.</p>

<p>Here's an example of using the <b>suggestionMinChars</b> and <b>suggestionDelay</b> attributes:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField value=<span class="code-quote">"#{DropDownBean.selectedBGColor}"</span>
                 <span class="code-keyword">var</span>=<span class="code-quote">"color"</span>
                 suggestionMode=<span class="code-quote">"custom"</span>
                 suggestionDelay=<span class="code-quote">"200"</span>
                 suggestionMinChars=<span class="code-quote">"3"</span>
                 converter=<span class="code-quote">"#{DropDownBean.colorConverter}"</span>&gt;
...
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>

<h4><a name="SuggestionField2.x-PartialLoadingofDropDownList"></a>Partial Loading of Drop-Down List</h4>

<p>When the user explicitly opens the component's drop-down list, the full list of unfiltered items is shown. By
    default, this whole list is preloaded to avoid additional requests and quickly show the drop-down list. In cases
    when there are too many items it is possible to customize how drop-down items are loaded. First, you should switch
    your SuggestionField to a "custom" auto-suggestion mode, as described in the previous section. The algorithm for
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

<p>As it was already mentioned, the SuggestionField component should have the "custom" auto-suggestion mode for partial
    loading to work. Just like described in the previous section, the method which returns data for the SuggestionField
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

<h4><a name="SuggestionField2.x-AutoCompletion"></a>Auto-Completion</h4>

<p>The <cite>SuggestionField</cite> component provides the auto-completion feature which in addition to auto-suggestion
    can be used to simplify selection of a value among the items specified with the <u>&lt;o:dropDownItem&gt;</u> or <u>
        &lt;o:dropDownItems&gt;</u> tags. When auto-completion is turned on, the <cite>SuggestionField</cite> component
    completes partially entered text in the input field. The text is completed to the first suggestion item that starts
    with the typed text. The part added as a result of auto-completion is marked as selected.</p>

<p>The auto-completion feature can be turned on by setting the <b>autoComplete</b> attribute to <i>"true"</i>. By
    default it is turned on. Auto-completion, like the auto-suggestion feature, also depends on the <a
            href="#SuggestionField2.x-SuggestionRelatedAttributes">suggestionMinChars and suggestionDelay</a>
    attributes, described in the previous section.</p>

<p>Below is an example of using the <b>autoComplete</b> attribute:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField value=<span class="code-quote">"#{DropDownBean.selectedBGColor}"</span>
                 <span class="code-keyword">var</span>=<span class="code-quote">"color"</span>
                 autoComplete=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
                 suggestionDelay=<span class="code-quote">"200"</span>
                 suggestionMinChars=<span class="code-quote">"3"</span>
                 converter=<span class="code-quote">"#{DropDownBean.colorConverter}"</span>&gt;
...
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>

<h4><a name="SuggestionField2.x-KeyboardNavigation"></a>Keyboard Navigation</h4>

<p>The <cite>SuggestionField</cite> component supports keyboard navigation. After opening a suggestion list, the user
    can navigate between suggestion items with the Up Arrow, Down Arrow, Home, End, Page Up, Page Down keys and then
    select an item with the Enter key. To close the list without changing the value, the user can press the Esc key.</p>

<p>By default, the suggestion list is opened only when the user starts typing in the field. You can change this behavior
    by setting the <b>manualListOpeningAllowed</b> attribute to <i>"true"</i>. This attribute specifies whether a
    suggestion list can be opened using the Down Arrow key.</p>

<p>By default, the suggestion list in the <cite>SuggestionField</cite> component is hidden until the user starts typing
    (or presses the Down Arrow key). Once the list is opened, it remains visible until the user selects an item. To
    close the list without changing the value, the user can either press the Esc key or click anywhere outside of the
    component. However, in addition to the ability to close the suggestion list manually, you can specify a time period
    after which the list is closed automatically. To do so, set the time (in milliseconds) in the <b>timeout</b>
    attribute. The value of <b>timeout</b> equal to <i>"-1"</i> (default) means that the suggestion list should not be
    closed automatically.</p>

<h4><a name="SuggestionField2.x-CustomizingAppearance"></a>Customizing Appearance</h4>

<p>In most cases, the width of the suggestion list is the same as the width of the <cite>SuggestionField</cite>
    component itself. However, if the content of the list is too wide to fit in the <cite>SuggestionField</cite>, the
    width of the suggestion list can exceed the width of the component. In this case, you can specify alignment of the
    suggestion list with the <b>listAlignment</b> attribute by setting its value to <i>"left"</i> (default) or <i>"right"</i>.
    The default left alignment means that the left edge of the suggestion list is aligned with the left edge of the
    <cite>SuggestionField</cite> component.</p>

<p>The following example shows the <cite>SuggestionField</cite> component with a right-aligned suggestion list.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField listAlignment=<span class="code-quote">"right"</span>&gt;
...
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>
<p>You can specify the maximum height and width of the suggestion list using the <b>height</b> and <b>width</b>
    properties of the <b>listStyle</b> attribute. If the number of suggestion items is too large to fit in the height of
    the suggestion list, a scroll is added.</p>

<p>Like the HTML &lt;input&gt; tag, <u>&lt;o:suggestionField&gt;</u> supports the <b>title</b>, <b>tabindex</b>, <b>accesskey</b>,
    <b>maxlength</b> and <b>size</b> attributes. Note that the <b>maxlength</b> attribute only affects the maximum
    number of characters that a user can type, but it is still possible to select any text from the drop-down list, no
    matter how long it is.</p>

<h4><a name="SuggestionField2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>You can apply styles for any part of the <cite>SuggestionField</cite> component, both when it's in the normal and
    rollover states. The table below lists all style attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>Part of component</pre></th>
            <th class="confluenceTh"> <pre>Style attributes</pre></th>
            <th class="confluenceTh"> <pre>Class attributes</pre></th>
            <th class="confluenceTh"> <pre>Rollover style attributes</pre></th>
            <th class="confluenceTh"> <pre>Rollover class attributes</pre></th>
            <th class="confluenceTh"> <pre>Focused style attributes</pre></th>
            <th class="confluenceTh"> <pre>Focused class attributes</pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire <cite>SuggestionField</cite> component</td>
            <td class="confluenceTd"><b>style</b></td>
            <td class="confluenceTd"><b>styleClass</b></td>
            <td class="confluenceTd"><b>rolloverStyle</b></td>
            <td class="confluenceTd"><b>rolloverClass</b></td>
            <td class="confluenceTd"><b>focusedStyle</b></td>
            <td class="confluenceTd"><b>focusedClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Suggestion list</td>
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
            <td class="confluenceTd"> Header row in a multi-column suggestion list <br class="atl-forced-newline"></td>
            <td class="confluenceTd"><b>listHeaderRowStyle</b></td>
            <td class="confluenceTd"><b>listHeaderRowClass</b></td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
            <td class="confluenceTd"> -</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Footer row in a multi-column suggestion list</td>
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

<p>This example shows usage of one class attribute and one style attribute for the <cite>SuggestionField</cite>
    component.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">.dropDownList {
   background-color: red;
   }
...
&lt;o:suggestionField
        style=<span class="code-quote">"border-style: solid; border-width: 1px; border-color: silver;"</span>
        listClass=<span class="code-quote">"dropDownList"</span>&gt;
  &lt;o:dropDownItems value=<span class="code-quote">"#{DropDownBackingBean.dropDownItems}"</span>/&gt;
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>
<p>When you need to customize styles for grid lines in a multi-column suggestion list, use the following attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <td class="confluenceTd"> Horizontal lines in the suggestion list</td>
            <td class="confluenceTd"><b>horizontalGridLines</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Vertical lines in the suggestion list</td>
            <td class="confluenceTd"><b>verticalGridLines</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> A line that separates the header from suggestion items</td>
            <td class="confluenceTd"><b>headerHorizSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Vertical lines between column headers</td>
            <td class="confluenceTd"><b>headerVertSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> A line that separates the footer from suggestion items</td>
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
    All style attributes for a multi-column suggestion list should be specified as the CSS "border" property
    but without the prefix "border:".
</blockquote>


<p>Here's an example of applying styles to the grid lines of the suggestion list:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:suggestionField value=<span class="code-quote">"#{DropDownBean.selectedColor}"</span>
                 horizontalGridLines=<span class="code-quote">"1px dotted gray"</span>
                 verticalGridLines=<span class="code-quote">"1px dotted gray"</span>
                 headerHorizSeparator=<span class="code-quote">"3px solid gray"</span>
                 headerVertSeparator=<span class="code-quote">"1px solid gray"</span>
                 footerHorizSeparator=<span class="code-quote">"3px solid gray"</span>
                 footerVertSeparator=<span class="code-quote">"1px solid gray"</span>&gt;
  ...
&lt;/o:suggestionField&gt;
</pre>
    </div>
</div>

<h4><a name="SuggestionField2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>SuggestionField</cite> component supports the following standard client-side events: <b>onchange</b>, <b>onkeypress</b>,
    <b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>,
    <b>onfocus</b>, <b>onblur</b>, <b>onkeydown</b>, <b>onkeyup</b>.</p>

<p>Please note that the mouse events work for the entire <cite>SuggestionField</cite> component except for the
    suggestion list, while the keyboard events also work for the suggestion list. In addition, the
    <cite>SuggestionField</cite> component provides two specific events:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Event name</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><font color="#ffa500">ondropdown</font></td>
            <td class="confluenceTd"> Occurs when the suggestion list is opened.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><font color="#ffa500">oncloseup</font></td>
            <td class="confluenceTd"> Occurs when the suggestion list is closed.</td>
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

<h4><a name="SuggestionField2.x-ServerSideEventListeners"></a>Server-Side Event Listeners</h4>

<p>Given that the <cite>SuggestionField</cite> component is a <cite>UIInput</cite> component, it can fire <tt>javax.faces.event.ValueChangeEvent</tt>
    just like any other <cite>UIInput</cite> component does. To handle a value change event on the server side, the <b>valueChangeListener</b>
    attribute should be used in the same way as for the <cite>HTMLInputText</cite> component. You can also add a value
    change listener to the component by using the <u>&lt;f:valueChangeListener&gt;</u> tag.</p>

<h4><a name="SuggestionField2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <cite>SuggestionField</cite> component are listed below:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getValue()</tt></td>
            <td class="confluenceTd"> Gets the value from the <cite>SuggestionField</cite> component on which this
                method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setValue (value)</tt></td>
            <td class="confluenceTd"> Sets the value for the <cite>SuggestionField</cite> on which this method is
                invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>dropDown()</tt></td>
            <td class="confluenceTd"> Opens the suggestion list for the <cite>SuggestionField</cite> component on which
                this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>closeUp()</tt></td>
            <td class="confluenceTd"> Closes the suggestion list for the <cite>SuggestionField</cite> component on which
                this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>isOpened()</tt></td>
            <td class="confluenceTd"> Returns <i>"true"</i> if the suggestion list is opened.</td>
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
</div>