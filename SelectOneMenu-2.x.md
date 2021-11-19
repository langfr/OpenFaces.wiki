<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#SelectOneMenu2.x%28Incomplete%29-KeyFeatures">Key Features</a></li>
        <li><a href="#SelectOneMenu2.x%28Incomplete%29-SupportingallfeaturesofthestandardSelectOneMenucomponent">Supporting
            all features of the standard SelectOneMenu component</a></li>
        <li><a href="#SelectOneMenu2.x%28Incomplete%29-SpecifyingListofItems">Specifying List of Items</a></li>
        <li><a href="#SelectOneMenu2.x%28Incomplete%29-PresentationColumn">Presentation Column</a></li>
        <li><a href="#SelectOneMenu2.x%28Incomplete%29-AutoSuggestiondifference">Auto-Suggestion difference</a></li>
        <li>
            <a href="#SelectOneMenu2.x%28Incomplete%29-Differencebetween%3F%3FSelectOneMenu%3F%3Fand%3F%3FDropDownField%3F%3F">Difference
                between <cite>SelectOneMenu</cite> and <cite>DropDownField</cite></a></li>
        <li><a href="#SelectOneMenu2.x%28Incomplete%29-TODO%3A">TODO:</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <cite>SelectOneMenu</cite> component is an extended version of the standard JSF SelectOneMenu
    component, which adds such features as auto-suggestion for convenient support of large lists,&nbsp;embedding
    components to select items&nbsp;and multi-column drop-down lists.</p>

<p><span class="image-wrap" style="">
    <img
            src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/SelectOneMenu/1-main.png"
            style="border: 1px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/selectonemenu/" class="external-link" rel="nofollow">Online Demo</a></p>

<h4><a name="SelectOneMenu2.x%28Incomplete%29-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#SelectOneMenu2.x%28Incomplete%29-SupportingallfeaturesofthestandardSelectOneMenucomponent">Supporting
        all features of the standard SelectOneMenu component</a></li>
    <li><a href="#SelectOneMenu2.x%28Incomplete%29-SpecifyingListofItems">Specifying List of Items</a></li>
    <li><a href="#SelectOneMenu2.x%28Incomplete%29-PresentationColumn">Representing value by individual column</a>
    </li>
    <li><a href="#SelectOneMenu2.x%28Incomplete%29-AutoSuggestiondifference">Auto-Suggestion difference</a></li>
    <li><a href="#SelectOneMenu2.x%28Incomplete%29-DifferencebetweenSelectOneMenuandDropDownField">Difference
        between SelectOneMenu and DropDownField</a></li>
</ul>


<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    This documentation page is under construction
</blockquote>
<h4><a name="SelectOneMenu2.x%28Incomplete%29-SupportingallfeaturesofthestandardSelectOneMenucomponent"></a>Supporting
    all features of the standard SelectOneMenu component</h4>

<p>OpenFaces <u>&lt;o:selectOneMenu&gt;</u> API-compatible with its standard analog <u>&lt;h:selectOneMenu&gt;</u>.
    You can migrate to the OpenFaces version quite easily. For example you have the following code:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:selectOneMenu value=<span class="code-quote">"#{SelectOneMenuBean.selectedCity}"</span> converter=<span
        class="code-quote">"#{SelectOneMenuBean.cityConverter}"</span>&gt;
  &lt;f:selectItems value=<span class="code-quote">"#{SelectOneMenuBean.cityItems}"</span>/&gt;
&lt;/h:selectOneMenu&gt;
</pre>
    </div>
</div>
<p>You just need to replace <u>&lt;h:selectOneMenu&gt;</u> to <u>&lt;o:selectOneMenu&gt;</u></p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:selectOneMenu value=<span class="code-quote">"#{SelectOneMenuBean.selectedCity}"</span> converter=<span
        class="code-quote">"#{SelectOneMenuBean.cityConverter}"</span>&gt;
  &lt;f:selectItems value=<span class="code-quote">"#{SelectOneMenuBean.cityItems}"</span>/&gt;
&lt;/o:selectOneMenu&gt;
</pre>
    </div>
</div>
<p>After this you will be able to use all OpenFaces <cite>SelectOneMenu</cite> features. We still have one
    incompatibility between standard and OpenFaces realisation of this component - <u>&lt;f:selectItem&gt;</u>
    doesn't support the <b>itemDisabled</b> standard attribute, so you can't disable item for selection.<br>
    In the same way as in a standard <u>&lt;h:seleconeMenu&gt;</u> the value displayed in selected item doesn't
    always equal the value that will be submitted to server because it's just presentation value. In our component
    we actually make full html copy of SelectItem in suggestion list. So that means that all embedded components and
    styles from <u>&lt;f:selectItem&gt;</u> will be copied to selected item field after selection.</p>

<h4><a name="SelectOneMenu2.x%28Incomplete%29-SpecifyingListofItems"></a>Specifying List of Items</h4>

<p>To add the <cite>SelectOneMenu</cite> component to a page, use the <u>&lt;o:selectOneMenu&gt;</u> tag. There are
    three ways to specify items that will be displayed in the drop-down list. Regardless of the way you choose, each
    item is assigned a value which is an arbitrary Object that becomes a selected value of the
    <cite>SelectOneMenu</cite> component once an appropriate item is selected. You can specify
    <cite>SelectOneMenu</cite> list items in the following ways:</p>
<ul>
    <li>Create a fixed list of values right on the JSF page. To do so, you should use the <u>
        &lt;f:selectItem&gt;</u> tag to specify each separate item. The <b>value</b> attribute of the <u>&lt;f:selectItem&gt;</u>
        tag can either be a String literal, which specifies a string value for this item, or a value binding
        expression, which refers to an Object that will be the value for this item. The example below shows the
        <cite>SelectOneMenu</cite> component containing three items in the list.
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">	    &lt;f:selectItem value=<span class="code-quote">"Martin Luther King, Jr."</span>/&gt;
            &lt;f:selectItem value=<span class="code-quote">"Inauguration Day"</span>/&gt;
            &lt;f:selectItem value=<span class="code-quote">"Presidents Day"</span>/&gt;
</pre>
            </div>
        </div>
    </li>
</ul>


<p>It is also possible to add child components to the <u>&lt;f:selectItem&gt;</u> tag. The following example
    demonstrates this feature displaying not just name of the holiday, but also some icon which represent this
    holiday.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">            &lt;f:selectItem value=<span class="code-quote">"New Year's Day"</span>&gt;
                &lt;h:graphicImage url=<span class="code-quote">"../images/selectonemenu/newyear.png"</span>/&gt;
                &lt;h:outputText value=<span class="code-quote">"New Year's Day"</span> /&gt;
            &lt;/f:selectItem&gt;
            &lt;f:selectItem value=<span class="code-quote">"Martin Luther King, Jr."</span>&gt;
                &lt;h:graphicImage url=<span class="code-quote">"../images/selectonemenu/luterday.png"</span>/&gt;
                &lt;h:outputText value=<span class="code-quote">"Martin Luther King, Jr."</span> style=<span
            class="code-quote">"padding-left: 5px;"</span>/&gt;
            &lt;/f:selectItem&gt;
            &lt;f:selectItem value=<span class="code-quote">"Inauguration Day"</span>&gt;
                &lt;h:graphicImage url=<span class="code-quote">"../images/selectonemenu/inaguration.png"</span>/&gt;
                &lt;h:outputText value=<span class="code-quote">"Inauguration Day"</span> style=<span
            class="code-quote">"padding-left: 5px;"</span>/&gt;
            &lt;/f:selectItem&gt;
</pre>
    </div>
</div>
<p>When we embed some component into <u>&lt;f:selectItem&gt;</u> tag, the <b>value</b> attribute doesn't display
    anymore, so to display some text information we need to use <u>&lt;h:outputText&gt;</u> tag. But we still need
    to specify <b>value</b> attribute in <u>&lt;f:selectItem&gt;</u> tag, this value will be used for suggestions
    and also it will be submitted to server if the item is selected.</p>

<ul>
    <li>Retrieve the list of items from a backing bean. To do so, you should use the <u>&lt;f:selectItems/&gt;</u>
        tag, see JavaServer Faces specification for more information. The <b>value</b> attribute of the <u>&lt;f:selectItems/&gt;</u>
        tag should be bound to the collection or array of item value objects:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;f:selectItems value=<span
        class="code-quote">"#{SelectOneMenuBackingBean.availableItems}"</span>/&gt;
</pre>
            </div>
        </div>
        <p>And here's how the SelectItems property is defined in the SelectOneMenuBackingBean class:</p>

        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">    <span class="code-keyword">public</span> List getAvailableItems() {
      List itemValues = Arrays.asList(<span class="code-keyword">new</span> <span
            class="code-object">String</span>[]{<span class="code-quote">"1 star"</span>, <span class="code-quote">"2 stars"</span>, <span
            class="code-quote">"3 stars"</span>});
      <span class="code-keyword">return</span> itemValues;
    }
</pre>
            </div>
        </div>
        <p>Another more specific way to specify list of value is using of javax.faces.model.SelectItem:</p>

        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> List&lt;SelectItem&gt; getSelectItemsList() {
  List&lt;SelectItem&gt; selectItemsList = <span class="code-keyword">new</span> ArrayList&lt;SelectItem&gt;();
  selectItemsList.add(<span class="code-keyword">new</span> SelectItem(2, <span
            class="code-quote">"Two Stars Hotel"</span>));
  selectItemsList.add(<span class="code-keyword">new</span> SelectItem(3, <span
            class="code-quote">"Three Stars Hotel"</span>));
  selectItemsList.add(<span class="code-keyword">new</span> SelectItem(4, <span
            class="code-quote">"Four Stars Hotel"</span>));
  selectItemsList.add(<span class="code-keyword">new</span> SelectItem(5, <span
            class="code-quote">"Five Stars Hotel"</span>));
  <span class="code-keyword">return</span> selectItemsList;
}
...
&lt;o:selectOneMenu value=<span class="code-quote">"#{SelectOneMenuBackingBean.selectedHotelStars}"</span>&gt;
  &lt;f:selectItems <span class="code-keyword">var</span>=<span class="code-quote">"any"</span> value=<span
            class="code-quote">"#{SelectOneMenuBackingBean.selectItemsList}"</span>/&gt;
&lt;/o:selectOneMenu&gt;
</pre>
            </div>
        </div>
        <p>In the example above we will have <cite>SelectOneMenu</cite> with string values in the list, but when we
            select some value it will submit integer value to the server. See JavaServer Faces specification for
            more information about javax.faces.model.SelectItem.</p></li>
    <li>Combine the two aforementioned approaches by specifying the <u>&lt;/f:selectItem&gt;</u> and <u>&lt;f:selectItems&gt;</u>
        tags in any order you need, like in following example:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java"> &lt;f:selectItem value=<span class="code-quote">"Any value"</span>&gt;
 &lt;f:selectItems value=<span class="code-quote">"#{SelectOneMenuBackingBean.availableItems}"</span>/&gt;
</pre>
            </div>
        </div>
        <p>Like any JSF UIInput component, the SelectOneMenu component supports the standard <b>validator</b>, <b>required</b>,
            <b>converter</b>, <b>immediate</b> and <b>disabled</b> attributes. For more information about them, see
            JavaServer Faces specification (section "EditableValueHolder").</p></li>
</ul>


<h4><a name="SelectOneMenu2.x%28Incomplete%29-PresentationColumn"></a>Presentation Column</h4>

<p>As it was described above, after selecting any item in a list all it's content copied to selected item field. It
    can cause some problems, when you are using multi column displaying and do not want to copy all columns to
    selected item field. To solve this issue you can use <b>itemPresentationColumn</b> attribute. You need to
    specify number of column(default value -1) which will represent your selection in selected item field:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:selectOneMenu value=<span
        class="code-quote">"#{SelectOneMenuBackingBean.selectedBGColor}"</span>
<span class="code-keyword">var</span>=<span class="code-quote">"color"</span>&gt;
&lt;f:selectItems value=<span class="code-quote">"#{SelectOneMenuBackingBean.colors}"</span>/&gt;
&lt;o:column width=<span class="code-quote">"12px"</span>&gt;
 &lt;h:outputText styleClass=<span class="code-quote">"colorRect"</span> style=<span class="code-quote">"background: #{color.name};"</span>/&gt;
 &lt;/o:column&gt;
&lt;o:column&gt;
 &lt;h:outputText value=<span class="code-quote">"#{color.name}"</span>/&gt;
&lt;/o:column&gt;
&lt;/o:selectOneMenu&gt;
</pre>
    </div>
</div>
<p>In this example we use <b>itemPresentationColumn</b> attribute to specify that we want to display only color name
    value in selected value field. Below you can see results of using tag with <b>itemPresentationColumn</b>
    attribute and without it.<br>
        <span class="image-wrap" style=""><img
                src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/SelectOneMenu/2.png"
                style="border: 1px solid black"></span> <span class="image-wrap" style=""><img
            src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/SelectOneMenu/3-without_prescol.png"
            style="border: 1px solid black"></span></p>

<h4><a name="SelectOneMenu2.x%28Incomplete%29-AutoSuggestiondifference"></a>Auto-Suggestion difference</h4>

<p>When you are using client side auto suggestion of <cite>SelectOneMenu</cite>, it's important to remember that
    filtering will not be applied on outputted values, but it will be applied on the values which actually set to
    the <b>value</b> attribute of f:selectItem. If you are using non-string value for selectItem, filtering will be
    applied on toString() method of object or on the getAsString() method of jsf converter if you specified it.</p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    You can fully remove suggestions from component, by setting suggestioMode attribute to none. It also
    fully remove input field which show on element double click.
</blockquote>


<h4>
    <a name="SelectOneMenu2.x%28Incomplete%29-Differencebetween%3F%3FSelectOneMenu%3F%3Fand%3F%3FDropDownField%3F%3F"></a>Difference
    between <cite>SelectOneMenu</cite> and <cite>DropDownField</cite></h4>

<p>Although the <cite>SelectOneMenu</cite> looks very much like the <cite>DropDownField</cite> component, they have
    one key difference besides some API differences described above. The <cite>DropDownField</cite> component (as
    well as its cousin SuggestionField) is essentially an input component, like other standard input components such
    as <u>&lt;h:inputText&gt;</u>. In other words, despite it contains the drop-down list to choose items from, the
    purpose of the DropDownField component is just the entry of text, and the component's drop-down list as well as
    the autocompletion functionality just assists the text entry. This particularly means that if for example the
    drop-down list contains two items with the same name (say London, UK and London, OH), it won't be possible to
    distinguish between them - the <cite>DropDownField</cite> will just contain the "London" text when clicking on
    any of these items and it will be the same as if the user entered this text without even opening the drop-down
    list.<br>
    In contrast, the <cite>SelectOneMenu</cite> component is a select component, which means that although it allows
    typing item name in its embedded input field, its purpose is to select from a predefined list of items. So
    typing "London" (or a partial text) will open a drop-down list for selecting the desired option, and the
    selected item will be saved in the component and will properly reflect the original item object that corresponds
    to the selected item.</p>

<h4><a name="SelectOneMenu2.x%28Incomplete%29-TODO%3A"></a>TODO:</h4>

<p>Features from drop down field which need to be described here.<br>
    -Key Features<br>
    -Specifying List of Items<br>
    -Restricting Input to List Items<br>
    -Entering Non-String Values<br>
    +Specifying Child Components<br>
    +Creating Multi-Column Drop-Down List<br>
    +/-Auto-Suggestion<br>
    +Partial Loading of Drop-Down List<br>
    -Auto-Completion<br>
    +Keyboard Navigation<br>
    +Auto-Closing Drop-Down List<br>
    +Customizing Appearance<br>
    +Customizing Styles<br>
    +Client-Side Events<br>
    +Server-Side Event Listeners<br>
    +Client-Side API</p>
</div>