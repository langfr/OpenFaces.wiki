<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#SelectOneRadio2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#SelectOneRadio2.x-BasicConfiguration">Basic Configuration</a></li>
        <li><a href="#SelectOneRadio2.x-CustomizingStyles">Customizing Styles</a></li>
        <li><a href="#SelectOneRadio2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#SelectOneRadio2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <cite>SelectOneRadio</cite> component supports all of the features of the standard JSF
    RadioButton component and extends it with some additional features like customizing radio button
    images, rollover and focused styles and so on.</p>

<p><span class="image-wrap" style="">
                <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/selectOneRadio/selectoneradio-main.png"
                     style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/selectoneradio/" class="external-link" rel="nofollow">Online
        Demo</a></p>

<h4><a name="SelectOneRadio2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#SelectOneRadio2.x-BasicConfiguration">All features of the standard SelectOneRadio component</a>
    </li>
    <li><a href="#SelectOneRadio2.x-BasicConfiguration">Customizing appearance of radio buttons with images</a></li>
    <li><a href="#SelectOneRadio2.x-CustomizingStyles">Extended styling</a></li>
</ul>


<h4><a name="SelectOneRadio2.x-BasicConfiguration"></a>Basic Configuration</h4>

<p>The <cite>SelectOneRadio</cite> component can be added to a page using the <u>&lt;o:selectOneRadio&gt;</u> tag.
    This tag is just an extended version of the standard <u>&lt;h:selectOneRadio&gt;</u> tag. Therefore, you can
    safely replace the standard SelectOneRadio components with OpenFaces SeledctOneRadio components which provide
    you an additional functionality. Just like in the standard <u>&lt;h:selectOneRadio&gt;</u> the value attribute
    lets you specify the current value of the component.</p>

<p>The following example shows a definition of a simple <cite>SelectOneRadio</cite> component with three items.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:selectOneRadio value=<span class="code-quote">"#{RadioPanel.radioGroupExample}"</span>&gt;
  &lt;f:selectItem value=<span class="code-quote">"1"</span> itemLabel=<span class="code-quote">"Option 1"</span>/&gt;
  &lt;f:selectItem value=<span class="code-quote">"2"</span> itemLabel=<span class="code-quote">"Option 2"</span>/&gt;
  &lt;f:selectItem value=<span class="code-quote">"3"</span> itemLabel=<span class="code-quote">"Option 3"</span>/&gt;
&lt;/o:selectOneRadio&gt;
</pre>
    </div>
</div>
<p>It is possible to can customize the look of component's radio buttons with images. This can be done using the
    following attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>selectedImageUrl</tt></td>
            <td class="confluenceTd"> URL of the image file corresponding to a selected radio button.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>unselectedImageUrl</tt></td>
            <td class="confluenceTd"> URL of the image file corresponding to an unselected radio button.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>rolloverSelectedImageUrl</tt></td>
            <td class="confluenceTd"> URL of the image file corresponding to a selected radio button in the rollover
                state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>rolloverUnselectedImageUrl</tt></td>
            <td class="confluenceTd"> URL of the image file corresponding to an unselected radio button in the
                rollover state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>pressedSelectedImageUrl</tt></td>
            <td class="confluenceTd"> URL of the image file corresponding to a selected radio button in the pressed
                state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>pressedUnselectedImageUrl</tt></td>
            <td class="confluenceTd"> URL of the image file corresponding to an unselected radio button in the
                pressed state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>disabledSelectedImageUrl</tt></td>
            <td class="confluenceTd"> URL of the image file corresponding to a selected radio button in the disabled
                state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>disabledUnselectedImageUrl</tt></td>
            <td class="confluenceTd"> URL of the image file corresponding to an unselected radio button in the
                disabled state.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>When you click on any of the options its view changes appropriately depending on its state.<br>
    You can also specify a custom style for this component as described below.</p>

<h4><a name="SelectOneRadio2.x-CustomizingStyles"></a>Customizing Styles</h4>

<p>You can apply styles for the <cite>SelectOneRadio</cite> when it is in the enabled or disabled state, selected or
    unselected state, focused or rollover state.</p>

<p>The table below lists all style attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>enabledStyle</tt> and <tt>enabledClass</tt></td>
            <td class="confluenceTd"> A style is applied to the entire <cite>SelectOneRadio</cite> component in the
                enabled state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>disabledStyle</tt> and <tt>disabledClass</tt></td>
            <td class="confluenceTd"> A style is applied to the entire <cite>SelectOneRadio</cite> component in the
                disabled state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>focusedStyle</tt> and <tt>focusedClass</tt></td>
            <td class="confluenceTd"> A style is applied to the entire <cite>SelectOneRadio</cite> component when it
                is focused.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>rolloverStyle</tt> and <tt>rolloverClass</tt></td>
            <td class="confluenceTd"> A style is applied to the entire <cite>SelectOneRadio</cite> component in the
                rollover state.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>The following example demonstrates the usage of style-related attributes of the <cite>SelectOneRadio</cite>
    component:
    <br class="atl-forced-newline"></p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:selectOneRadio id=<span class="code-quote">"selectOneRadioStyled"</span>
                  value=<span class="code-quote">"#{RadioPanel.radioGroupExample}"</span>
       enabledClass=<span class="code-quote">"enClass"</span> enabledStyle=<span class="code-quote">"background-color: #B0AFFF;"</span>
       disabledClass=<span class="code-quote">"desClass"</span> disabledStyle=<span class="code-quote">"background-color: #6F6F6F;"</span>
       selectedClass=<span class="code-quote">"selClass"</span> selectedStyle=<span class="code-quote">"border: 1px solid #7FD2FF;"</span>
       unselectedClass=<span class="code-quote">"unselClass"</span> unselectedStyle=<span class="code-quote">"border: 1px solid #FF4F56;"</span>
       focusedClass=<span class="code-quote">"focClass"</span> focusedStyle=<span class="code-quote">"border: 1px solid #DDDF29;"</span>
       rolloverClass=<span class="code-quote">"rollovClass"</span> rolloverStyle=<span class="code-quote">"border: 1px solid #33DF29;"</span>&gt;
  &lt;f:selectItem value=<span class="code-quote">"1"</span> itemLabel=<span class="code-quote">"Option 1"</span>/&gt;
  &lt;f:selectItem value=<span class="code-quote">"2"</span> itemLabel=<span class="code-quote">"Option 2"</span>/&gt;
  &lt;f:selectItem value=<span class="code-quote">"3"</span> itemLabel=<span class="code-quote">"Option 3"</span>/&gt;
&lt;/o:selectOneRadio&gt;
</pre>
    </div>
</div>

<p>You can also apply styles to the labels of the <cite>SelectOneRadio</cite> items. You can specify their view in
    the focused, selected, rollover, and pressed state.</p>

<p>The table below lists all style attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>focusedItemStyle</tt> and <tt>focusedItemClass</tt></td>
            <td class="confluenceTd"> A style is applied to the label of the given item of the
                <cite>SelectOneRadio</cite> component when it is in a focused state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>selectedItemStyle</tt> and <tt>selectedItemClass</tt></td>
            <td class="confluenceTd"> A style is applied to the label of the given item of the
                <cite>SelectOneRadio</cite> component when it is selected.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>rolloverItemStyle</tt> and <tt>rolloverItemClass</tt></td>
            <td class="confluenceTd"> A style is applied to the label of the given item of the
                <cite>SelectOneRadio</cite> component when it is in a rollover state.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>pressedItemStyle</tt> and <tt>pressedItemClass</tt></td>
            <td class="confluenceTd"> A style is applied to the label of the given item of the
                <cite>SelectOneRadio</cite> component when it is pressed.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="SelectOneRadio2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <cite>SelectOneRadio</cite> component supports a set of standard client-side events such as <b>onclick</b>,
    <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>,
    <b>onmousemove</b>, <b>onselect</b>, <b>onchange</b>, <b>onfocus</b>, <b>onblur</b>, <b>onkeyup</b>,
    <b>onkeydown</b>,
    <b>onkeypress</b>.</p>

<h4><a name="SelectOneRadio2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <cite>SelectOneRadio</cite> component are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getValue()</tt></td>
            <td class="confluenceTd"> Returns a value currently entered in the <cite>SelectOneRadio</cite> component
                on which this function is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setValue(text)</tt></td>
            <td class="confluenceTd"> Sets a value for the <cite>SelectOneRadio</cite> component.</td>
        </tr>
        </tbody>
    </table>
</div>
</div>