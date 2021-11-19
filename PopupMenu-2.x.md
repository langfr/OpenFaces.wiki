<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#PopupMenu2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#PopupMenu2.x-BasicUsage">Basic Usage</a></li>
        <li><a href="#PopupMenu2.x-TheThreeInvocationModes">The Three Invocation Modes</a></li>
        <li><a href="#PopupMenu2.x-CustomizingMenuAppearance">Customizing Menu Appearance</a></li>
        <li><a href="#PopupMenu2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p><cite>PopupMenu</cite> is a component that displays a set of actions in a pop-up box for a user to
    choose from, and is often used as a context menu. The <cite>PopupMenu</cite> component can be
    attached to any component to appear when any particular event occurs in that component. A <cite>PopupMenu</cite>
    can be configured to have sub-menus to represent complex hierarchies of actions. A user can either
    use keyboard or a mouse to select an item in a <cite>PopupMenu</cite>.</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/popupmenu.png"
        style="border: 0px solid black"></span><br>
    <a href="http://openfaces.org/demo/popupmenu/" class="external-link" rel="nofollow">Online Demo</a></p>

<h4><a name="PopupMenu2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#PopupMenu2.x-TheThreeInvocationModes">Flexible invocation mechanism</a></li>
    <li><a href="#PopupMenu2.x-BasicUsage">Client-side and Ajax event handlers</a></li>
    <li><a href="#PopupMenu2.x-BasicUsage">Keyboard support</a></li>
    <li><a href="#PopupMenu2.x-BasicUsage">Embedding JSF components</a></li>
    <li><a href="#PopupMenu2.x-CustomizingMenuAppearance">Customizible appearance</a></li>
</ul>


<h4><a name="PopupMenu2.x-BasicUsage"></a>Basic Usage</h4>

<p>The simplest way to create a PopupMenu component is to place the <u>&lt;o:popupMenu&gt;</u> tag into a component
    to which the PopupMenu should be attached. This will make the PopupMenu to be shown when the user clicks the
    right mouse button over the parent component (that is the menu is attached to the parent's
    <tt>"contextmenu"</tt> event by default). The parent component's event which should invoke the popup menu can be
    customized using the <b>event</b> attribute of the <u>&lt;o:popupMenu&gt;</u> tag. Popup menu's items are
    specified by placing one or more <u>&lt;o:menuItem&gt;</u> tags into the <u>&lt;o:popupMenu&gt;</u> tag.</p>

<p>Here's a simple example of declaring the PopupMenu component for a <u>&lt;h:panelGroup&gt;</u> component:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:panelGroup id=<span class="code-quote">"itemView"</span> ...&gt;
  &lt;o:popupMenu&gt;
    &lt;o:menuItem value=<span class="code-quote">"Select Item"</span> onclick=<span
            class="code-quote">"selectItem();"</span>/&gt;
    &lt;o:menuItem value=<span class="code-quote">"Unselect Item"</span> onclick=<span class="code-quote">"unselectItem();"</span>/&gt;
    &lt;o:menuSeparator/&gt;
    &lt;o:menuItem value=<span class="code-quote">"Update This View"</span> action=<span class="code-quote">"#{MyBean.updateView}"</span> render=<span
            class="code-quote">"itemView"</span>/&gt;
    &lt;o:menuSeparator/&gt;
    &lt;o:menuItem value=<span class="code-quote">"Show Main View"</span> action=<span class="code-quote">"#{MyBean.showMainView}"</span>/&gt;
  &lt;/o:popupMenu&gt;
  ...
&lt;/h:panelGroup&gt;
</pre>
    </div>
</div>

<p>As you can see from the example above, using <u>&lt;o:menuItem&gt;</u> is very similar to using ordinary command
    components such as <u>&lt;h:commandButton&gt;</u> or <u>&lt;h:commandLink&gt;</u> – the text displayed in the
    item is specified with the <b>value</b> attribute, and you can define the menu item activation event handler in
    different ways:</p>
<ul class="alternate" type="square">
    <li>Pure client-side event handling using the <b>onclick</b> attribute.</li>
    <li>Ajax event handling using the built-in <b>render</b> and <b>execute</b> attributes.</li>
    <li>Server-side event handler with form submission using the <u>action</u> attribute.</li>
</ul>


<p>You can turn on the Ajax mode and configure the button to reload the specified set of components instead of
    reloading the whole page by specifying its <b>render</b> attribute. This attribute is specified as a
    space-separated list of component Ids in the same way as the <b>render</b> attribute of the <cite>
        <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax+2.x" title="Ajax 2.x">Ajax</a></cite> component. Specifying this attribute will
    also make <b>action</b> and/or <b>actionListener</b> specified for the button to be executed during the Ajax
    request as well. If the Ajax mode is turned on for the button it doesn't submit data for form's components for
    processing on the server by default, so if you'd like to include some particular components into the Ajax
    request, for their data to be available during action execution or be saved through bindings, you can specify
    the <b>execute</b> attribute. Like the <b>action</b> attribute, this attribute is specified as a space-delimited
    list of component Ids in the same way as for the <cite><a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Ajax+2.x"
                                                              title="Ajax 2.x">Ajax</a></cite>
    component.</p>

<p>The separator between menu items can be specified with the <u>&lt;o:menuSeparator&gt;</u> tag.</p>

<p>Besides using the <cite>PopupMenu</cite> component with mouse, it allows item navigation with Up/Down keys,
    sub-menu navigation with Left/Right keys and item selection with the Enter key.</p>

<p>Among the other frequently-used ways of customizing the <cite>PopupMenu</cite> are the possibilities to add
    sub-menus, place the icon besides a menu icon, and specify a non-text item content. Sub-menu can be added just
    by placing another <u>&lt;o:popupMenu&gt;</u> tag inside of the appropriate <u>&lt;o:menuItem&gt;</u> tag. The
    <b>iconUrl</b> attribute specified for the <u>&lt;o:menuItem&gt;</u> tag lets you specify the icon that should
    be displayed in the menu's indent area to the left of the menu item. And finally, in cases when you need to
    specify a more sophisticated item's content than just plain text, which might be required to fulfill some
    specific design requirements, you can skip using the <b>value</b> attribute, and specify any components that
    should be displayed in a menu item as child tags for the <u>&lt;o:menuItem&gt;</u> tag. Here's an example that
    shows declaring a menu with sub-menus, icons besides menu items, and the content of the root items displayed
    with images instead of text.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:popupMenu&gt;
  &lt;o:menuItem&gt;
    &lt;o:graphicImage url=<span class="code-quote">"icons/<span class="code-keyword">new</span>.png"</span>&gt;
    &lt;o:popupMenu&gt;
      &lt;o:menuItem iconUrl=<span class="code-quote">"icons/newItem.png"</span> value=<span
            class="code-quote">"Item"</span> onclick=<span class="code-quote">"newItem();"</span>/&gt;
      &lt;o:menuItem iconUrl=<span class="code-quote">"icons/newCategory.png"</span> value=<span class="code-quote">"Category"</span> onclick=<span
            class="code-quote">"newCategory();"</span>/&gt;
    &lt;/o:popupMenu&gt;
  &lt;/o:menuItem&gt;
  &lt;o:menuItem&gt;
    &lt;o:graphicImage url=<span class="code-quote">"icons/edit.png"</span>&gt;
    &lt;o:popupMenu&gt;
      &lt;o:menuItem iconUrl=<span class="code-quote">"icons/cut.png"</span> value=<span class="code-quote">"Cut"</span> onclick=<span
            class="code-quote">"cut();"</span>/&gt;
      &lt;o:menuItem iconUrl=<span class="code-quote">"icons/copy.png"</span> value=<span
            class="code-quote">"Copy"</span> onclick=<span class="code-quote">"copy();"</span>/&gt;
      &lt;o:menuItem iconUrl=<span class="code-quote">"icons/paste.png"</span> value=<span
            class="code-quote">"Paste"</span> onclick=<span class="code-quote">"paste();"</span>/&gt;
    &lt;/o:popupMenu&gt;
  &lt;/o:menuItem&gt;
  &lt;o:menuSeparator/&gt;
  &lt;o:menuItem&gt;
    &lt;o:graphicImage url=<span class="code-quote">"icons/editItem.png"</span>&gt; 
  &lt;/o:menuItem&gt;
  &lt;o:menuItem&gt;
    &lt;o:graphicImage url=<span class="code-quote">"icons/deleteItem.png"</span>&gt; 
  &lt;/o:menuItem&gt;
&lt;/o:popupMenu&gt;
</pre>
    </div>
</div>

<p>There are also some attributes that define certain aspects of <cite>PopupMenu</cite>'s behavior. The
    <b>disabled</b> attribute of <u>&lt;o:menuItem&gt;</u> tag allows disabling a menu item so that it cannot be
    activated by the user. The <b>submenuShowDelay</b> and <b>submenuHideDelay</b> attributes of <u>&lt;o:popupMenu&gt;
        tag allow customizing the period between mouse movement over (or out) the parent menu item and automatic
        menu showing (or hiding). These values are specified in milliseconds and the default value for both is
    </u><i>500</i>, which corresponds to a half of a second. You can turn off automatic sub-menu showing and/or
    hiding by specifying <i>-1</i> in the appropriate attribute(s).</p>

<h4><a name="PopupMenu2.x-TheThreeInvocationModes"></a>The Three Invocation Modes</h4>

<p>As it was described in the previous section, the simplest way of invoking the <cite>PopupMenu</cite> is binding
    it for automatic invocation by placing it into a component for which it should be invoked. By default, the
    <cite>PopupMenu</cite> will be invoked when <tt>"contextmenu"</tt> event is triggered into the parent component,
    which basically means showing the <cite>PopupMenu</cite> on right mouse click (or via ctrl-click in Opera
    browser where right mouse click cannot be intercepted). The event to which the <cite>PopupMenu</cite> is
    attached can be customized with the <b>event</b> attribute of <u>&lt;o:popupMenu&gt;</u> tag. Be sure to specify
    the event name without the "on" prefix, for example you should use the "click" value instead of "onclick", like
    this:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:panelGroup ...&gt;
  &lt;o:popupMenu event=<span class="code-quote">"click"</span>&gt;
    ...
  &lt;/o:popupMenu&gt;
  ...
&lt;/panelGroup&gt;
</pre>
    </div>
</div>
<p>Albeit simple, the first approch of automatic <cite>PopupMenu</cite> binding by adding it inside of a component
    works only for JSF components and can't be used if you need to bind a <cite>PopupMenu</cite> to an HTML tag that
    is just part of page's markup and is not a JSF component.</p>

<p>The second way of how <cite>PopupMenu</cite> invocation can be configured is placing the <u>&lt;popupMenu&gt;</u>
    tag outisde of the component or HTML element to which it should be attached, and referring that
    component/element by declaring the <b>for</b> attribute of the <u>&lt;popupMenu&gt;</u> tag. The for attribute
    should be assigned with the id of a JSF component or id of any HTML element, whose event should be listened to.
    Here's a formal description of how this attribute should be defined:</p>
<ul class="alternate" type="square">
    <li>The first way of specifying this attribute is for referencing JSF components and it is similar to the way of
        specifying the <b>for</b> attribute of the standard <u>&lt;h:outputLabel&gt;</u> and <u>
            &lt;h:message&gt;</u> tags. It can either be an "absolute" identifier that begins with a colon and
        includes ids of all naming container parents, such as <i>":form:button1"</i>, or it can be a relative
        identifier that refers to another child in the same naming container, for example <i>"button2"</i>. The
        formal rules of finding the component by identifier are described in API reference for the <tt>UIComponent.findComponent()</tt>
        method.
    </li>
    <li>The second way of specifying this attribute is for referring HTML elements rather than JSF components.
        Referring to HTML elements is similar to referring JSF components with an absolute identifier – you just
        need to prepend actual element id with a colon symbol. For example in order to refer a an HTML button tag
        declared as <tt>&lt;input id="myHtmlButton" type="button" value="Test"/&gt;</tt> you should use the <i>":myHtmlButton"</i>
        value of the for attribute.
    </li>
</ul>


<p>And finally, there's one more way of invoking the <cite>PopupMenu</cite> component called a "standalone"
    invocation mode, where a <cite>PopupLayer</cite> can be declared anywhere on the page and then shown
    programmatically using client-side API, which provides the full control over how and when the
    <cite>PopupLayer</cite> should be shown and/or hidden. This mode is turned on by declaring the <b>standalone</b>
    attribute with a value of <i>"true"</i>. Doing so turns off automatic <cite>PopupMenu</cite> binding to a parent
    component (or a component referred to by the <b>for</b> attribute). The <cite>PopupMenu</cite> in the standalone
    mode can be shown using one of the following methods: <tt>show()</tt>, <tt>showAtXY(x, y)</tt>, or <tt>showForEvent(event)</tt>.
    You can choose the method that suits the desired <cite>PopupMenu</cite> positioning algorithm (see the <a
            href="#PopupMenu2.x-ClientSideAPI">Client-Side API</a> section for the description of these methods).
    Regardless of the mode, the <cite>PopupMenu</cite> is hidden automatically when a menu item is chosen, Esc
    pressed, or mouse clicked outside of the <cite>PopupMenu</cite>, and it's also possible to hide the
    <cite>PopupMenu</cite>
    programmatically with the client-side <tt>hide()</tt> function. Study the <a href="#PopupMenu2.x-ClientSideAPI">Client-Side
        API</a> section for the full list of methods that can be used to inspect and manipulate the state of the
    <cite>PopupMenu</cite> component.</p>

<h4><a name="PopupMenu2.x-CustomizingMenuAppearance"></a>Customizing Menu Appearance</h4>

<p>By default, a <cite>PopupMenu</cite> displays an indent area on the left of the menu for menu item icons.
    Visibility for the indent area can be customized using the <b>indentVisible</b> attribute of the <u>&lt;o:popupMenu&gt;</u>
    tag, and its style is customized with the <b>indentStyle</b>/<b>indentClass</b> attributes.</p>

<p>You can learn the full set of customization options by reading the <a
        href="http://openfaces.org/documentation/tagReference/index.html" class="external-link" rel="nofollow">tag
    library documentation</a> for <font color="gray"><a
        href="http://openfaces.org/documentation/tagReference/o/popupMenu.html" class="external-link"
        rel="nofollow">&lt;o:popupMenu&gt;</a></font>, <font color="gray"><a
        href="http://openfaces.org/documentation/tagReference/o/menuItem.html" class="external-link" rel="nofollow">
    &lt;o:menuItem&gt;</a></font> and <font color="gray"><a
        href="http://openfaces.org/documentation/tagReference/o/menuSeparator.html" class="external-link"
        rel="nofollow">&lt;o:menuSeparator&gt;</a></font>.</p>

<h4><a name="PopupMenu2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods are listed in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>   Method   </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>show()</tt></td>
            <td class="confluenceTd"> Displays the <cite>PopupMenu</cite> at its current position as defined by the
                component's placement in the page's source code or the position specified explicitly with
                <tt>setLeft</tt>
                and <tt>setTop</tt> methods.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>showAtXY(x, y)</tt></td>
            <td class="confluenceTd"> Displays the <cite>PopupMenu</cite> component at the specified absolute
                <b>x</b> and <b>y</b> coordinates
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>showForEvent(event)</tt></td>
            <td class="confluenceTd"> Displays the <cite>PopupMenu</cite> component at the current mouse coordinates
                according to the passed <tt>event</tt> object.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>hide()</tt></td>
            <td class="confluenceTd"> Hides the <cite>PopupMenu</cite> component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setLeft(x)</tt></td>
            <td class="confluenceTd"> Sets the integer <b>x</b> coordinate in pixels that will be used by the
                <tt>show()</tt>
                function.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setTop(y)</tt></td>
            <td class="confluenceTd"> Sets the integer <b>y</b> coordinate in pixels that will be used by the
                <tt>show()</tt>
                function.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>isVisible()</tt></td>
            <td class="confluenceTd"> Returns <i>true</i> if the <cite>PopupMenu</cite> is visible.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getLeft()</tt></td>
            <td class="confluenceTd"> Returns the <tt>x</tt> coordinate of the top-left corner of the
                <cite>PopupMenu</cite>
                in pixels.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getTop()</tt></td>
            <td class="confluenceTd"> Returns the <tt>y</tt> coordinate of the top-left corner of the
                <cite>PopupMenu</cite>
                in pixels.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>focus()</tt></td>
            <td class="confluenceTd"> Gives the keyboard focus to the <cite>PopupMenu</cite> component on which this
                method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>blur()</tt></td>
            <td class="confluenceTd"> Removes the keyboard focus from the <cite>PopupMenu</cite> component on which
                this method is invoked.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>There are also the following methods for manipulating individual <u>&lt;o:menuItem&gt;</u> components (you can
    locate an of menu item component on client-side by its client id for invoking these methods):</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getDisabled()</tt></td>
            <td class="confluenceTd"> Returns a boolean value that specifies whether this menu item is disabled.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setDisabled(disabled)</tt></td>
            <td class="confluenceTd"> Specifies whether the menu item should be in a disabled state.</td>
        </tr>
        </tbody>
    </table>
</div>