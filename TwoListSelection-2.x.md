<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#TwoListSelection2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#TwoListSelection2.x-BasicAttributes">Basic Attributes</a></li>
        <li><a href="#TwoListSelection2.x-SpecifyingItems">Specifying Items</a></li>
        <li><a href="#TwoListSelection2.x-CustomizingAppearance">Customizing Appearance</a></li>
        <li><a href="#TwoListSelection2.x-CustomizingButtons">Customizing Buttons</a></li>
        <li><a href="#TwoListSelection2.x-Sorting">Sorting</a></li>
        <li><a href="#TwoListSelection2.x-ReorderingSelectedItems">Reordering Selected Items</a></li>
        <li><a href="#TwoListSelection2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#TwoListSelection2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#TwoListSelection2.x-ServerSideEventListeners">Server-Side Event Listeners</a></li>
        <li><a href="#TwoListSelection2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <cite>TwoListSelection</cite> component provides an alternative interface for selecting a list of
    items. It displays two lists of data and allows the user moving items between them thus constructing a
    list of selected items in one of them. As opposed to the ordinary selection components such as the
    standard <tt>HtmlSelectManyListbox</tt> it also allows the user to reorder the selected items.</p>

<p><span class="image-wrap" style="">
    <img
            src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/twoListSelection.png"
            style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/twolistselection/" class="external-link" rel="nofollow">Online
        Demo</a></p>

<h4><a name="TwoListSelection2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#TwoListSelection2.x-ReorderingSelectedItems">Reordering of selected items</a></li>
    <li><a href="#TwoListSelection2.x-Sorting">Sorting of selected items</a></li>
    <li><a href="#TwoListSelection2.x-CustomizingAppearance">Customizable appearance</a></li>
    <li><a href="#TwoListSelection2.x-CustomizingStyles">Flexible styles customization</a></li>
    <li><a href="#TwoListSelection2.x-ClientSideEvents">Component-specific client-side events</a></li>
</ul>


<h4><a name="TwoListSelection2.x-BasicAttributes"></a>Basic Attributes</h4>

<p>Being an input component, the TwoListSelection supports the tabindex attribute. Tabindex is rendered for all nested
    input fields of the TwoListSelection component (list boxes and buttons).</p>

<h4><a name="TwoListSelection2.x-SpecifyingItems"></a>Specifying Items</h4>

<p>Selection items for the <cite>TwoListSelection</cite> component are specified in almost the same way as for the
    standard selection components, i.e. using the standard <u>&lt;f:selectItem&gt;</u> and <u>&lt;f:selectItems&gt;</u>
    tags.</p>
<ul>
    <li>The <cite>UISelectItem</cite> component represents a single list item which you can specify using the following
        attributes:
    </li>
</ul>


<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>    Attribute    </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>itemLabel</b></td>
            <td class="confluenceTd"> The label of the item that is actually displayed for the user.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>itemValue</b></td>
            <td class="confluenceTd"> An object associated with this item.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>itemDisabled</b></td>
            <td class="confluenceTd"> Indicates whether the item is disabled. If an item is disabled, the user cannot
                move it to the other list. Note that disabled items can be present in both lists.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>value</b></td>
            <td class="confluenceTd"> Delegates storing of the item's data to another item. Must be a
                <tt>SelectItem</tt> object (or a value-binding expression for a <tt>SelectItem</tt> object). Note that
                if this property is set, <b>itemLabel</b> and <b>itemValue</b> are not used.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>itemDescription</b></td>
            <td class="confluenceTd"> Standard attribute. Not used.</td>
        </tr>
        </tbody>
    </table>
</div>

<ul>
    <li>The <cite>UISelectItems</cite> component represents a collection of list items which you should assign through
        the <b>value</b> attribute as a value-binding expression that references an array or collection of <tt>SelectItem</tt>
        instances, or a Map.
    </li>
</ul>


<p>Note that <cite>UISelectItem</cite> and <cite>UISelectItems</cite> are invisible components and should be specified
    as child components within the <cite>TwoListSelection</cite>. You can combine them in any order you want.</p>

<p>Selected items are specified in the <b>value</b> attribute of the <u>&lt;o:twoListSelection&gt;</u> tag, which must
    be bound to a list or an array of objects that correspond to the <b>itemValue</b> property of
    <cite>UISelectItem</cite> components. The following example demonstrates two ways of specifying list items in the
    <cite>TwoListSelection</cite> component.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:twoListSelection value=<span class="code-quote">"#{TLSBean.selectedItems}"</span>&gt;
    &lt;f:selectItems value=<span class="code-quote">"#{TLSBean.items}"</span>/&gt;
    &lt;f:selectItem itemValue=<span class="code-quote">"#ff0000"</span> itemLabel=<span class="code-quote">"red"</span>/&gt;
    &lt;f:selectItem itemValue=<span class="code-quote">"#0000ff"</span> itemLabel=<span
            class="code-quote">"blue"</span>/&gt;
&lt;/o:twoListSelection&gt;
</pre>
    </div>
</div>
<p>Like the JSF <cite>UIInput</cite> component, the <cite>TwoListSelection</cite> has the <b>validator</b>,
    <b>converter</b>, <b>required</b>, <b>immediate</b> and <b>disabled</b> attributes. For more information about these
    attributes, see JavaServer Faces specification (section "EditableValueHolder").</p>

<h4><a name="TwoListSelection2.x-CustomizingAppearance"></a>Customizing Appearance</h4>

<p>By default, the lists of the <cite>TwoListSelection</cite> have no labels. You can specify them using the <b>leftListboxHeader</b>
    and <b>rightListboxHeader</b> attributes. By default, each list of the <cite>TwoListSelection</cite> component
    allows viewing a maximum of 10 items at a time. You can change this number by specifying the <b>size</b> attribute.
    If there are more items than can fit in the list, the scrollbar will appear.</p>

<p>The following example demonstrates the use of these attributes:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:twoListSelection leftListboxHeader=<span class="code-quote">"Available items"</span>
       rightListboxHeader=<span class="code-quote">"Selected items"</span>
       size=<span class="code-quote">"15"</span>&gt;
    &lt;f:selectItems value=<span class="code-quote">"#{TLSBean.items}"</span>/&gt;
&lt;/o:twoListSelection&gt;
</pre>
    </div>
</div>

<h4><a name="TwoListSelection2.x-CustomizingButtons"></a>Customizing Buttons</h4>

<p>By default, the <cite>TwoListSelection</cite> component has four buttons to move items between the lists
    (<u><i>Add</i></u>, <u><i>Add All</i></u>, <u><i>Remove</i></u>, <u><i>Remove All</i></u>) and two buttons
    (<u><i>Up</i></u> and <u><i>Down</i></u>) to the right of the selected list to reorder its items. Note that it is
    impossible to change the arrangement and location of the buttons.</p>

<p>The <u><i>Add All</i></u> and <u><i>Remove All</i></u> buttons are often treated as optional. You can hide them by
    setting <b>allowAddRemoveAll</b> attribute to <i>"false"</i>.</p>

<p>By default, the buttons in the <cite>TwoListSelection</cite> component display arrows indicating the direction in
    which items are to be added and ordered. If necessary, you can set text and tool tip for each of the buttons by
    using the following attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Button</th>
            <th class="confluenceTh"> Text</th>
            <th class="confluenceTh"> Tool tip</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Add</td>
            <td class="confluenceTd"><b>addText</b></td>
            <td class="confluenceTd"><b>addHint</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Add All</td>
            <td class="confluenceTd"><b>addAllText</b></td>
            <td class="confluenceTd"><b>addAllHint</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Remove</td>
            <td class="confluenceTd"><b>removeText</b></td>
            <td class="confluenceTd"><b>removeHint</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Remove All</td>
            <td class="confluenceTd"><b>removeAllText</b></td>
            <td class="confluenceTd"><b>removeAllHint</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Up</td>
            <td class="confluenceTd"><b>moveUpText</b></td>
            <td class="confluenceTd"><b>moveUpHint</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Down</td>
            <td class="confluenceTd"><b>moveDownText</b></td>
            <td class="confluenceTd"><b>moveDownHint</b></td>
        </tr>
        </tbody>
    </table>

    <blockquote>
        <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    An item can also be moved to the other list by double-clicking on it.
    </blockquote>
</div>


<h4><a name="TwoListSelection2.x-Sorting"></a>Sorting</h4>

<p>An item added to either list of the <cite>TwoListSelection</cite> component always appears last in that list. To
    enable the user to quickly find an item in the selected list, you can provide the sorting capability. By default, it
    is turned off. To turn sorting on, you should first specify the text to be displayed in the header of the selected
    list and then set the <b>allowSorting</b> attribute to <i>"true"</i>. Subsequent clicks on the header changes the
    sort order from ascending to descending, and vice versa.</p>

<p>Note that sorting affects both the presentation and the order in which the items are saved to the backing bean.</p>

<p>The following example shows a sortable <cite>TwoListSelection</cite> component:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:twoListSelection leftListboxHeader=<span class="code-quote">"Available items"</span>
                    rightListboxHeader=<span class="code-quote">"Selected items"</span>
                    allowSorting=<span class="code-quote">"<span class="code-keyword">true</span>"</span>&gt;
  &lt;f:selectItems value=<span class="code-quote">"#{TLSBean.items}"</span>/&gt;
&lt;/o:twoListSelection&gt;
</pre>
    </div>
</div>

<h4><a name="TwoListSelection2.x-ReorderingSelectedItems"></a>Reordering Selected Items</h4>

<p>The <cite>TwoListSelection</cite> component lets the user change the order of selected items. This can be done by
    selecting one or more contiguous items and clicking the <u><i>Up</i></u> and <u><i>Down</i></u> buttons to move
    those items by one row up or down respectively. By default, this feature is turned on. To turn it off, set the <b>allowItemsOrdering</b>
    attribute to <i>"false"</i>. In this case, the <u><i>Up</i></u> and <u><i>Down</i></u> buttons will be unavailable.
</p>

<p>Note that items are saved to the backing bean in the order they are arranged.</p>

<p>The following example demonstrates&nbsp;the <cite>TwoListSelection</cite> component in which ordering is turned off.
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:twoListSelection allowItemsOrdering=<span class="code-quote">"<span class="code-keyword">false</span>"</span>&gt;
  &lt;f:selectItems value=<span class="code-quote">"#{TLSBean.items}"</span>/&gt;
&lt;/o:twoListSelection&gt;
</pre>
    </div>
</div>

<h4><a name="TwoListSelection2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>You can customize styles for any part of the <cite>TwoListSelection</cite> component such as list boxes, list headers
    and command buttons by using the following attributes.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Part of TwoListSelection</th>
            <th class="confluenceTh"> Attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire component</td>
            <td class="confluenceTd"><b>style</b> and <b>styleClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> List boxes</td>
            <td class="confluenceTd"><b>listStyle</b> and <b>listClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> List headers</td>
            <td class="confluenceTd"><b>headerStyle</b> and <b>headerClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Command buttons</td>
            <td class="confluenceTd"><b>buttonStyle</b> and <b>buttonClass</b></td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="TwoListSelection2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>TwoListSelection</cite> component supports the following specific client-side events:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Event name</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><font color="#ffa500">onadd</font></td>
            <td class="confluenceTd"> Occurs when an item(s) is added to the selected list.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><font color="#ffa500">onremove</font></td>
            <td class="confluenceTd"> Occurs when an item(s) is removed from the selected list.</td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="TwoListSelection2.x-ServerSideEventListeners"></a>Server-Side Event Listeners</h4>

<p>Like the <cite>UIInput</cite> component, the <cite>TwoListSelection</cite> has the <b>valueChangeListener</b>
    attribute. This attribute is a method-binding expression that must point to the method that accepts a <tt>javax.faces.event.ValueChangeEvent</tt>.
    <tt>ValueChangeListener</tt> for the <cite>TwoListSelection</cite> works the same way as for the standard <cite>UIInput</cite>
    component. You can also add a value change listener to the component by using the <u>
        &lt;f:valueChangeListener&gt;</u> tag.</p>

<h4><a name="TwoListSelection2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>The <cite>TwoListSelection</cite> component has the following public client API methods:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>    Method    </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getValue()</tt></td>
            <td class="confluenceTd"> Returns the value as an array of string values from the
                <cite>TwoListSelection</cite> component on which this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setValue(value)</tt></td>
            <td class="confluenceTd"> Sets the value for the <cite>TwoListSelection</cite> component on which this
                method is invoked. The <b>value</b> parameter is an array of string values.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>selectAll()</tt></td>
            <td class="confluenceTd"> Selects all items, which results in all items on the left to be moved to the right
                list.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>unselectAll()</tt></td>
            <td class="confluenceTd"> Unselects all items, which results in all items on the right to be moved to the
                left list.
            </td>
        </tr>
        </tbody>
    </table>
</div>
</div>