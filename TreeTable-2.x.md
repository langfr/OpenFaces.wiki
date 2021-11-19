<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#TreeTable2.x-KeyFeatures">Key Features</a></li>
        <ul>
            <ul>
                <li><a href="#TreeTable2.x-InteractiveDataNavigation">Interactive Data Navigation</a></li>
                <li><a href="#TreeTable2.x-RepresentingComplexDataStructures">Representing Complex Data Structures</a>
                </li>
                <li><a href="#TreeTable2.x-EfficientDataHandling">Efficient Data Handling</a></li>
                <li><a href="#TreeTable2.x-FlexibleDataVisualization">Flexible Data Visualization</a></li>
            </ul>
        </ul>
        <li><a href="#TreeTable2.x-SpecifyingtheContent">Specifying the Content</a></li>
        <ul>
            <li><a href="#TreeTable2.x-RequestScopeVariables">Request-Scope Variables</a></li>
            <li><a href="#TreeTable2.x-ModelNodeObjectsRequirements">Model Node Objects Requirements</a></li>
            <li><a href="#TreeTable2.x-StaticTreeStructure">Static Tree Structure</a></li>
            <li><a href="#TreeTable2.x-DynamicTreeStructure">Dynamic Tree Structure</a></li>
            <li><a href="#TreeTable2.x-SpecifyingColumns">Specifying Columns</a></li>
            <li><a href="#TreeTable2.x-SpecifyingDynamicColumns">Specifying Dynamic Columns</a></li>
            <li><a href="#TreeTable2.x-CombiningColumnsintoGroups">Combining Columns into Groups</a></li>
            <li><a href="#TreeTable2.x-ChangingColumnOrder">Changing Column Order</a></li>
        </ul>
        <li><a href="#TreeTable2.x-Drag%26DropColumnReordering">Drag &amp; Drop Column Reordering</a></li>
        <li><a href="#TreeTable2.x-ColumnResizing">Column Resizing</a></li>
        <li><a href="#TreeTable2.x-DisplayingColumnMenus">Displaying Column Menus</a></li>
        <li><a href="#TreeTable2.x-FetchingDataonTreeTableRendering">Fetching Data on TreeTable Rendering</a></li>
        <li><a href="#TreeTable2.x-ConcurrentDataModifications">Concurrent Data Modifications</a></li>
        <li><a href="#TreeTable2.x-InspectingtheDisplayedRows">Inspecting the Displayed Rows</a></li>
        <li><a href="#TreeTable2.x-HeadersandFooters">Headers and Footers</a></li>
        <li><a href="#TreeTable2.x-EmptyDataMessage">Empty Data Message</a></li>
        <li><a href="#TreeTable2.x-ContentScrolling">Content Scrolling</a></li>
        <li><a href="#TreeTable2.x-Sorting">Sorting</a></li>
        <ul>
            <li><a href="#TreeTable2.x-SortingRelatedStyles">Sorting-Related Styles</a></li>
        </ul>
        <li><a href="#TreeTable2.x-Filtering">Filtering</a></li>
        <ul>
            <li><a href="#TreeTable2.x-BasicUsage">Basic Usage</a></li>
            <li><a href="#TreeTable2.x-UsingCompositeFilter">Using Composite Filter</a></li>
            <li><a href="#TreeTable2.x-CustomizingFilteringOptions">Customizing Filtering Options</a></li>
            <li><a href="#TreeTable2.x-CustomizingFilteringBehavior">Customizing Filtering Behavior</a></li>
            <li><a href="#TreeTable2.x-CustomizingFilter%27sAppearance">Customizing Filter's Appearance</a></li>
            <li><a href="#TreeTable2.x-FilteringRelatedStyles">Filtering-Related Styles</a></li>
        </ul>
        <li><a href="#TreeTable2.x-NodeSelection">Node Selection</a></li>
        <ul>
            <li><a href="#TreeTable2.x-SingleSelectionMode">Single Selection Mode</a></li>
            <li><a href="#TreeTable2.x-MultipleSelectionMode">Multiple Selection Mode</a></li>
            <li><a href="#TreeTable2.x-HierarchicalSelectionMode">Hierarchical Selection Mode</a></li>
            <li><a href="#TreeTable2.x-UsingaSelectionColumn">Using a Selection Column</a></li>
            <li><a href="#TreeTable2.x-UsingaSelectRowCheckbox">Using a Select Row Checkbox</a></li>
        </ul>
        <li><a href="#TreeTable2.x-UsingaCheckboxColumn">Using a Checkbox Column</a></li>
        <li><a href="#TreeTable2.x-DynamicDataLoading">Dynamic Data Loading</a></li>
        <ul>
            <li><a href="#TreeTable2.x-Specifyingthecontentofthe%22above%22and%22below%22facets">Specifying the content
                of the "above" and "below" facets</a></li>
        </ul>
        <li><a href="#TreeTable2.x-ExpandingandPreloadingNodes">Expanding and Preloading Nodes</a></li>
        <li><a href="#TreeTable2.x-KeyboardNavigation">Keyboard Navigation</a></li>
        <li><a href="#TreeTable2.x-CustomizingIndividualRowsandCells">Customizing Individual Rows and Cells</a></li>
        <ul>
            <li><a href="#TreeTable2.x-SupportforMergingRowCells">Support for Merging Row Cells</a></li>
        </ul>
        <li><a href="#TreeTable2.x-CustomizingStyles">Customizing Styles</a></li>
        <ul>
            <li><a href="#TreeTable2.x-SectionStyles">Section Styles</a></li>
            <li><a href="#TreeTable2.x-RowStyles">Row Styles</a></li>
            <li><a href="#TreeTable2.x-StylesExample">Styles Example</a></li>
            <li><a href="#TreeTable2.x-ColumnStyles">Column Styles</a></li>
            <li><a href="#TreeTable2.x-OtherStyles">Other Styles</a></li>
            <li><a href="#TreeTable2.x-GridlineStyles">Gridline Styles</a></li>
            <li><a href="#TreeTable2.x-ColumnGroupSeparators">Column Group Separators</a></li>
            <li><a href="#TreeTable2.x-ConditionalStyles">Conditional Styles</a></li>
            <li><a href="#TreeTable2.x-StyleHierarchy">Style Hierarchy</a></li>
        </ul>
        <li><a href="#TreeTable2.x-SpecifyingUserEvents">Specifying User Events</a></li>
        <li><a href="#TreeTable2.x-ClientSideAPI">Client-Side API</a></li>
        <ul>
            <li><a href="#TreeTable2.x-ClientSideNodeKeys">Client-Side Node Keys</a></li>
        </ul>
        <li><a href="#TreeTable2.x-SpecialCases">Special Cases</a></li>
        <ul>
            <li><a href="#TreeTable2.x-AbsoluteorRelativePositionedContentWithQuirksMode">Absolute or Relative
                Positioned Content With Quirks Mode</a></li>
        </ul>
        <li><a href="#TreeTable2.x-Limitations">Limitations</a></li>
    </ul>
</div>
<p>TOCEND</p>


<p>The <cite>TreeTable</cite> component is used to display hierarchical data in a tabular format. It
    provides flexible configuration of the tree structure and content and supports such advanced features as
    sorting, interactive filtering, node selection (both multiple and single), keyboard navigation, and
    dynamic data loading (using Ajax). You can also specify a node preloading mode for expanding <cite>TreeTable</cite>
    nodes on the client or server side.</p>

<p><span class="image-wrap" style="">
                <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/1-main.png"
                     style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/treetable/" class="external-link" rel="nofollow">Online Demo</a>
</p>

<h4><a name="TreeTable2.x-KeyFeatures"></a>Key Features</h4>

<h6><a name="TreeTable2.x-InteractiveDataNavigation"></a>Interactive Data Navigation</h6>

<p>TreeTable lets the user interactively query the data in virtually any way to meet a wide variety of usage
    scenarios.</p>
<ul>
    <li><a href="#TreeTable2.x-Sorting">Data sorting</a></li>
    <li><a href="#TreeTable2.x-Filtering">Interactive filternig</a></li>
    <li><a href="#TreeTable2.x-ContentScrolling">Content scrolling with fixed header rows and/or columns</a></li>
    <li><a href="#TreeTable2.x-SingleSelectionMode">Single</a>, <a
            href="#TreeTable2.x-MultipleSelectionMode">multiple</a> and <a
            href="#TreeTable2.x-HierarchicalSelectionMode">hierarchical</a> node selection
    </li>
    <li><a href="#TreeTable2.x-UsingaSelectionColumn">Selection column</a> for easy selection, and other <a
            href="#TreeTable2.x-UsingaSelectRowCheckbox">selection aids</a></li>
    <li><a href="#TreeTable2.x-KeyboardNavigation">Keyboard navigation</a></li>
    <li><a href="#TreeTable2.x-DisplayingColumnMenus">Displaying column menus</a></li>
</ul>


<h6><a name="TreeTable2.x-RepresentingComplexDataStructures"></a>Representing Complex Data Structures</h6>

<p>These features allow to represent and provide convenient user interface for displaying complex entity types organized
    as tree structures, for example in cases where fields are grouped into complex sub-types, or the number of fields
    (aka columns) is dynamic.</p>
<ul>
    <li><a href="#TreeTable2.x-CombiningColumnsintoGroups">Multiple headers and footers with grouped columns</a></li>
    <li><a href="#TreeTable2.x-SpecifyingDynamicColumns">Dynamic columns</a></li>
    <li><a href="#TreeTable2.x-Drag%26DropColumnReordering">Drag &amp; drop column reordering</a></li>
    <li><a href="#TreeTable2.x-DisplayingColumnMenus">Showing/hiding columns interactively</a></li>
    <li><a href="#TreeTable2.x-ColumnResizing">Column resizing</a></li>
    <li><a href="#TreeTable2.x-SupportforMergingRowCells">Support for merging row cells</a></li>
</ul>


<h6><a name="TreeTable2.x-EfficientDataHandling"></a>Efficient Data Handling</h6>

<p>The following features allow optimizing the network traffic and memory, and allow convenient data source declaration
    depding on the nature of data.</p>
<ul>
    <li><a href="#TreeTable2.x-ExpandingandPreloadingNodes">Configurable nodes preloading to the client</a></li>
    <li><a href="#TreeTable2.x-DynamicDataLoading">Dynamic data loading using Ajax</a></li>
    <li><a href="#TreeTable2.x-StaticTreeStructure">Static</a> and <a
            href="#TreeTable2.x-DynamicTreeStructure">dynamic</a> tree structure for on-page and programmatic tree
        declaration respectively.
    </li>
</ul>


<h6><a name="TreeTable2.x-FlexibleDataVisualization"></a>Flexible Data Visualization</h6>

<p>There is a number of ways for customizing how a "raw" data is displayed to address various design requirements.</p>
<ul>
    <li><a href="#TreeTable2.x-CustomizingIndividualRowsandCells">Ability to customize individual rows and cells (with
        custom styles, events, content, etc.)</a></li>
    <li><a href="#TreeTable2.x-CustomizingStyles">Flexible style customization (for table sections, rows, columns, grid
        lines, etc.)</a></li>
    <li><a href="#TreeTable2.x-ChildTags">Ability to embed JSF components</a></li>
</ul>


<h4><a name="TreeTable2.x-SpecifyingtheContent"></a>Specifying the Content</h4>

<p>To add the <cite>TreeTable</cite> component to a page, use the <u>&lt;o:treeTable&gt;</u> tag. To specify the content
    of the <cite>TreeTable</cite>, you should configure the tree structure and columns. The tree structure is specified
    as a hierarchy of objects storing node data. The <cite>TreeTable</cite> component displays a row for each tree node.
    Specifying the columns defines how the cell contents are derived from the node data that corresponds to the row
    which holds this cell.</p>

<p>The tree structure in the <cite>TreeTable</cite> component can be specified either right in the page or in a backing
    bean. See the sections <a href="#TreeTable2.x-StaticTreeStructure">Static Tree Structure</a> and <a
            href="#TreeTable2.x-DynamicTreeStructure">Dynamic Tree Structure</a> below for more details.</p>

<p><a name="TreeTable2.x-ChildTags"></a><br>
    Columns in the <cite>TreeTable</cite> component are configured in the way similar to the <cite>DataTable</cite>
    configuration, i.e. by nesting appropriate column tags within the <u>&lt;o:treeTable&gt;</u> tag. The <cite>TreeTable</cite>
    component supports several column types: <u>&lt;o:column&gt;</u>, <u>&lt;o:treeColumn&gt;</u> and <u>&lt;o:selectionColumn&gt;</u>
    (for more information, see the section <a href="#TreeTable2.x-SpecifyingColumns">Specifying Columns</a> below). In
    addition you can specify dynamic number of columns using the <a href="#TreeTable2.x-SpecifyingDynamicColumns">&lt;o:columns&gt;</a>
    tag. Child components of the column tag define the contents of the column cells based on the corresponding row's
    node data. When the <cite>TreeTable</cite> component is being rendered, it repeatedly makes current the node data
    for each row and renders all cells for that row based on the list of columns.</p>

<p>Note that the same child components of a column are rendered in every cell of that column. So in order for these
    components to display different data for each respective row, you should use a request-scope variable referring to
    the current row's data (see the next section).</p>

<h5><a name="TreeTable2.x-RequestScopeVariables"></a>Request-Scope Variables</h5>

<p>When specifying child components to be displayed in <cite>TreeTable</cite> columns, you can use request-scope
    variables that reference the current row's node parameters. There are four such variables. To use any of them, you
    should declare its name in the corresponding attribute of the <u>&lt;o:treeTable&gt;</u> tag:</p>
<ul>
    <li><b>var</b> (required) - The name of a request-scope variable under which the current node data is available.
    </li>
    <li><b>nodePathVar</b> (optional) - The name of a request-scope variable under which the full path of the current
        node is available. This variable has the <tt>org.openfaces.component.table.TreePath</tt> type. Instances of the
        <tt>TreePath</tt> class are used to reference a node in the tree structure by its node value and node values of
        all its parent nodes.
    </li>
    <li><b>nodeLevelVar</b> (optional) - The name of an integer request-scope variable under which the level number of
        the current node is available, where <i>"0"</i> corresponds to the top-most level.
    </li>
    <li><b>nodeHasChildrenVar</b> (optional) - The name of a boolean request-scope variable under which the flag
        indicating whether a node has children is available.
    </li>
</ul>


<p>In addition there are two more variables provided to define a cell style condition. These variables are available
    when specifying the condition for the <u>&lt;o:cell&gt;</u> and <u>&lt;o:cellStyle&gt;</u> tags:</p>
<ul>
    <li><b>columnIndexVar</b> - The name of a request-scope variable under which the column index is available. It is a
        zero-based integer number.
    </li>
    <li><b>columnIdVar</b> - The name of a request-scope variable under which the column ID ia available. It is a string
        variable that contains the ID specified in the corresponding column tag.
    </li>
</ul>


<p>After their declaration, the variables will be available under the declared names when specifying attribute values in
    JSP source with EL code. If the value is evaluated by a backing bean method, you can use the <tt>org.openfaces.util.Faces.var(String
        varName)</tt> method to retrieve a variable by its name.<br>
    Note that the request-scope variables are available only for a limited set of the <cite>TreeTable</cite> attributes.
</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span
        class="code-quote">"nodeObject"</span> nodeLevelVar=<span class="code-quote">"nodeLevel"</span>&gt;
...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h5><a name="TreeTable2.x-ModelNodeObjectsRequirements"></a>Model Node Objects Requirements</h5>

<p>There are two ways of defining the tree structure of the <cite>TreeTable</cite> component. Either way, the node data
    objects provided by the tree structure must meet the following requirements:</p>
<ul>
    <li>They should be serializable.</li>
    <li>They should correctly implement the <tt>equals</tt> and <tt>hashCode</tt> methods.</li>
</ul>


<p>If node data objects do not meet these requirements, then each node should provide a "node key" object that must
    uniquely identify the appropriate node and satisfy the above mentioned requirements. The way node keys are specified
    depends on the type of the tree structure used. For more information about the tree structure, see the sections <a
            href="#TreeTable2.x-StaticTreeStructure">Static Tree Structure</a> and <a
            href="#TreeTable2.x-DynamicTreeStructure">Dynamic Tree Structure</a> below.</p>

<h5><a name="TreeTable2.x-StaticTreeStructure"></a>Static Tree Structure</h5>

<p>In a static tree structure, the hierarchy of nodes is defined right in the page within the <u>&lt;o:treeTable&gt;</u>
    tag. To specify the static structure, you should place the <u>&lt;o:staticTreeStructure&gt;</u> tag into the <u>&lt;o:treeTable&gt;</u>
    tag. This tag should contain a hierarchy of the <u>&lt;o:treeNode&gt;</u> tags for each node.</p>

<p>The <u>&lt;o:treeNode&gt;</u> tag has two attributes: <b>value</b> (required) and <b>nodeKey</b> (optional). The <b>value</b>
    attribute specifies the node data object and can be either a value-binding expression that references any object or
    just a String (as in the example below). If present, the <b>nodeKey</b> attribute specifies the node key object for
    this node, as described in the section above.</p>

<p>The following example shows the <cite>TreeTable</cite> component with an explicitly defined hierarchy of nodes.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"color"</span>&gt;
  &lt;o:staticTreeStructure&gt;
    &lt;o:treeNode value=<span class="code-quote">"Colors"</span>&gt;
      &lt;o:treeNode value=<span class="code-quote">"Warm colors"</span>&gt;
         &lt;o:treeNode value=<span class="code-quote">"Red"</span>/&gt;
         &lt;o:treeNode value=<span class="code-quote">"Yellow"</span>/&gt;
      &lt;/o:treeNode&gt;
      &lt;o:treeNode value=<span class="code-quote">"Cold colors"</span>&gt;
        &lt;o:treeNode value=<span class="code-quote">"Blue"</span>/&gt;
        &lt;o:treeNode value=<span class="code-quote">"Purple"</span>/&gt;
      &lt;/o:treeNode&gt;
    &lt;/o:treeNode&gt;
  &lt;/o:staticTreeStructure&gt;
  &lt;o:treeColumn&gt;
    &lt;h:outputText value=<span class="code-quote">"#{color}"</span>&gt;
    &lt;/h:outputText&gt;
  &lt;/o:treeColumn&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h5><a name="TreeTable2.x-DynamicTreeStructure"></a>Dynamic Tree Structure</h5>

<p>In case of a dynamic tree structure, the nodes are not specified explicitly; instead, you specify the rules of how to
    retrieve the nodes. This gives you the ability to provide flexible hierarchies of objects from any data source.</p>

<p>To specify a dynamic tree structure, use the <u>&lt;o:dynamicTreeStructure&gt;</u> tag. The hierarchy in the dynamic
    tree structure is defined by specifying an expression for retrieving child nodes of a given node. This expression is
    specified using the <b>nodeChildren</b> attribute. Whenever the <cite>TreeTable</cite> component needs to retrieve a
    list of children for a specific node, it makes this node current and evaluates the expression specified by the <b>nodeChildren</b>
    attribute. The parameters of the current node are available in the expression through request-scope variables.</p>

<p>Building of the tree structure starts from retrieving the list of top-level nodes. As with any other nodes, the
    top-level nodes are calculated with the <b>nodeChildren</b> attribute, but in their case there is no parent node.
    After retrieving the top-level nodes, the <cite>TreeTable</cite> component retrieves child nodes for each of them
    recursively using the same attribute.</p>

<p>The <u>&lt;o:dynamicTreeStructure&gt;</u> tag provides the following attributes:</p>
<ul>
    <li><b>nodeChildren</b> - This is a required attribute that should be defined as a value-binding expression. This
        expression should provide a list of child node data objects for the parent node. The parent node whose children
        should be retrieved can be identified through the request-scope variables whose names are specified with the <b>var</b>,
        <b>nodePathVar</b>, or <b>nodeLevelVar</b> attributes of the <u>&lt;o:treeTable&gt;</u> tag (for more
        information about these attributes, see the section <a href="#TreeTable2.x-RequestScopeVariables">Request-Scope
            Variables</a> above). For retrieving top-level nodes, these variables have the following values: <b>var</b>
        has a value of <i>null</i>, <b>nodePathVar</b> has a value of <i>null</i>, and <b>nodeLevelVar</b> has a value
        of <i>-1</i>.
    </li>
    <li><b>nodeHasChildren</b> - This is an optional boolean attribute that specifies whether the node has children or
        not. When the attribute is set, the <cite>TreeTable</cite> component doesn't calculate the <b>nodeChildren</b>
        attribute when it's necessary to know whether a node has any children. This defers retrieval of child nodes
        until they are actually needed and can greatly reduce the time of the tree model retrieval if calculation of the
        <b>nodeChildren</b> attribute's expression is time-consuming. The <b>nodeHasChildren</b> attribute must be set
        as a value-binding expression. The node that should be checked for the presence of children can be identified
        using the same request-scope variables as in the <b>nodeChildren</b> attribute.
    </li>
    <li><b>nodeKey</b> - This attribute defines the key node object if it is required (see the section <a
            href="#TreeTable2.x-ModelNodeObjectsRequirements">Model Node Objects Requirements</a> for more details). The
        node for which the node key should be returned can be identified using the same request-scope variables as in
        the <b>nodeChildren</b> attribute.
    </li>
</ul>


<p>This example shows the <cite>TreeTable</cite> component that references the Messages backing bean.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>&gt;
  &lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span>
                          nodeHasChildren=<span class="code-quote">"#{Messages.nodeHasChildren}"</span>
                          nodeKey=<span class="code-quote">"#{message.id}"</span>/&gt;
  &lt;o:treeColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Subject"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
  &lt;o:column&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Author"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{message.author}"</span>/&gt;
  &lt;/o:column&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>In the following example, you can see a method from the backing bean of the previous example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> List getNodeChildren() {
    ForumMessage message = Faces.<span class="code-keyword">var</span>(<span class="code-quote">"message"</span>, ForumMessage.class);
    <span class="code-keyword">if</span> (message == <span class="code-keyword">null</span>)
      <span class="code-keyword">return</span> myRootMessages;
    <span class="code-keyword">else</span>
      <span class="code-keyword">return</span> message.getReplies();
  }

  <span class="code-keyword">public</span> <span class="code-object">boolean</span> isNodeHasChildren() {
    ForumMessage message = Faces.<span class="code-keyword">var</span>(<span class="code-quote">"message"</span>, ForumMessage.class);
    <span class="code-keyword">return</span> message.hasReplies();
  }
</pre>
    </div>
</div>

<h5><a name="TreeTable2.x-SpecifyingColumns"></a>Specifying Columns</h5>

<p>Specifying columns defines the contents of all the cells of the <cite>TreeTable</cite> component. Each table column
    defines the content of its header, footer, and body cells. The content for the body cells is specified using row
    request-scope variables (for more details about them, see the section <a href="#TreeTable2.x-RequestScopeVariables">Request-Scope
        Variables</a>).</p>

<p>The <cite>TreeTable</cite> component supports three types of columns:</p>
<ul class="alternate" type="square">
    <li><u>&lt;o:column&gt;</u> - This is a basic column that renders the specified cell contents.</li>
    <li><u>&lt;o:treeColumn&gt;</u> - This column shows the hierarchy position of each node by indenting it and also
        provides controls for expanding/collapsing child nodes (called "expansion toggle button").
    </li>
    <li><u>&lt;o:selectionColumn&gt;</u> - This column shows check boxes for <a
            href="#TreeTable2.x-MultipleSelectionMode">multiple row selection</a> or radio buttons for <a
            href="#TreeTable2.x-SingleSelectionMode">single row selection</a>. The selection column is an alternative
        way for the user to change selection and see which row(s) is selected.
    </li>
</ul>


<p>The list of columns is specified using the <u>&lt;o:column&gt;</u> tag for each column. The use of the <u>&lt;o:column&gt;</u>
    tag is the same as for the <cite>DataTable</cite> component. The content of the <u>&lt;o:column&gt;</u> tag is used
    for rendering the cells belonging to that column. The column also has the <b>"header"</b>, <b>"subHeader"</b> and
    <b>"footer"</b> facets that can be used to specify its header, sub-header (usually displays filtering component) and
    footer respectively.</p>

<p>When specifying child components to be displayed in the column, in addition to the variable specified in the
    <b>var</b> attribute, you can use variables whose names are specified in the <b>nodeLevelVar</b>, <b>nodePathVar</b>
    or <b>nodeHasChildren</b> attributes of the <cite>TreeTable</cite> component (see the section <a
            href="#TreeTable2.x-RequestScopeVariables">Request-Scope Variables</a> for more details). Note that these
    variables are not mandatory and you can use them as needed.</p>

<p>To specify a column for displaying the tree structure, use the <u>&lt;o:treeColumn&gt;</u> tag. The use of the <u>
    &lt;o:treeColumn&gt;</u> tag is similar to the <u>&lt;o:column&gt;</u> tag with the exception of some features
    described below.</p>

<p>The following example shows a two-column <cite>TreeTable</cite> component with headers for each column.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>&gt;
  &lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span> /&gt;
  &lt;o:treeColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Subject"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
  &lt;o:column&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"From"</span>/&gt;
    &lt;/f:facet&gt;
      &lt;h:outputText value=<span class="code-quote">"#{message.author.userName}"</span>/&gt;
  &lt;/o:column&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>The <u>&lt;o:treeColumn&gt;</u> tag provides several additional attributes for customizing its appearance and nodes.
    The <b>levelIndent</b> attribute lets you specify the horizontal offset between the node levels. It can be specified
    in pixels (px), millimeters (mm), em dashes (em), etc. For example, <i>"30px"</i>. The <b>showAsTree</b> boolean
    attribute (<i>"true"</i> by default) allows you to dynamically change the column appearance. So when the attribute
    is set to <i>"false"</i>, the column looks like an ordinary column specified with the <u>&lt;o:column&gt;</u> tag.
    The <b>expansionToggleCellStyle</b> and <b>expansionToggleCellClass</b> attributes are used to define a style for a
    cell that contains expansion toggle (+ and -) buttons. And you can customize expansion toggle images (+/-), using
    the <b>expandedToggleImageUrl</b> and <b>collapsedToggleImageUrl</b> attributes.</p>

<p><a name="TreeTable2.x-treeColumnToggleStyles"></a><br>
    The following example shows the <cite>TreeTable</cite> component in which the nodes are indented by 30 pixels and a
    style is applied to the cell with an expansion toggle button:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>&gt;
  &lt;o:treeColumn
    levelIndent=<span class="code-quote">"30px"</span>
    expansionToggleCellStyle=<span class="code-quote">"vertical-align: top; padding-top: 4px"</span>&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Subject"</span>/&gt;
    &lt;/f:facet&gt;
      &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<p>Please also read the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable+2.x#DataTable2.x-SpecifyingHeaderandFooter">Specifying Header and
    Footer</a> section in DataTable documentation for the description of two ways of specifying column's header and
    footer and a way of specifying column name for bound components such as a composite filter or a column visibility
    menu.</p>

<h5><a name="TreeTable2.x-SpecifyingDynamicColumns"></a>Specifying Dynamic Columns</h5>

<p>In addition to column types listed in section <a href="#TreeTable2.x-SpecifyingColumns">Specifying Columns</a> the
    <cite>TreeTable</cite> provides an ability to specify dynamic list of columns. This can be done by adding the <u>
        &lt;o:columns&gt;</u> child tag to the <u>&lt;o:treeTable&gt;</u> tag. This tag can be used in any place where
    the ordinary &lt;o:column&gt; tag can be used.</p>

<p>The list of the dynamic columns is specified using the <b>value</b> attribute of the <u>&lt;o:columns&gt;</u> tag.
    This attribute should be specified as a value-binding expression that refers to an array or a collection of objects
    that serve as column data objects. The <u>&lt;o:columns&gt;</u> tag results in adding one column per each object
    found in this collection. The column data objects must be serializable and correctly implement <tt>equals</tt> and
    <tt>hashCode</tt> methods. You should make sure to provide objects that identify their respective columns in any way
    that should be sufficient for distinguishing between columns when they are rendered or their properties are
    calculated. See below for the places where column data objects are used. Please note the <b>var</b> request-scope
    variable of the <cite>TreeTable</cite> is not available when you specify the <b>value</b> attribute of the <u>&lt;o:columns&gt;</u>
    tag.</p>

<p>Most of the attributes of <u>&lt;o:columns&gt;</u> tag are analogous to their counterparts in the <u>
    &lt;o:column&gt;</u> tag but they have one valuable difference – an ability for the attributes to be specified as
    value binding expressions that allow specifying column attributes on a per-column basis. You need to use the column
    data request-scope variable in value binding expressions in order to specify column-specific attribute values. The
    name of this request-scope variable should be specified in the <b>var</b> attribute of the <u>&lt;o:columns&gt;</u>
    tag. In some cases it is more convenient to use column index instead of column data value when specifying values
    that should depend upon the column in which they are used. For this purpose, you can use an additional column index
    variable, whose name can be specified in the indexVar attribute of &lt;o:columns&gt; tag. This variable and the
    column data variable can be used to identify the currently displayed column.</p>

<p>Similarly to the ordinary columns, the content displayed in dynamic columns is specified by the set of child
    components located in the &lt;o:columns&gt; tag. The difference from the ordinary columns here is that with &lt;o:column&gt;
    tag, you have to use only the variable(s) identifying the currently displayed row, and in case of &lt;o:columns&gt;
    tag, you have to use variable(s) that identify the currently displayed column as well. The combination of these row-
    and column- identifying variables gives you the information on which cell is currently being displayed.</p>

<p>The <u>&lt;o:columns&gt;</u> tag does not have the <b>id</b> or <b>rendered</b> attributes. However, you can specify
    the identifier and a flag that indicates whether or not a column is visible for each dynamic column using the <b>columnId</b>
    and <b>columnRendered</b> attributes of the <u>&lt;o:columns&gt;</u> tag, respectively. These attributes should be
    specified as value-binding expressions that refer to identifier or a flag indicating whether column is visible for
    each dynamic column. You can use a column data variable specified in the <b>var</b> attribute in the expression for
    these attributes. Please note that column identifiers evaluated for columns inside the <u>&lt;o:columns&gt;</u> tag
    are used in the same way as <b>id</b> attributes of ordinary <u>&lt;o:column&gt;</u> tags, so the identifiers
    evaluated using this expression should be unique in bounds of the containing <cite>TreeTable</cite>.</p>

<p>The following example demonstrates the usage of the <u>&lt;o:columns&gt;</u> tag:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"node"</span>&gt;
&lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{TreeTableBean.nodeChildren}"</span>/&gt;
&lt;o:treeColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"name"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{node.name}"</span>/&gt;
&lt;/o:treeColumn&gt;
&lt;o:columns value=<span class="code-quote">"#{TreeTableBean.columnDatas}"</span>
           <span class="code-keyword">var</span>=<span class="code-quote">"col"</span>
           indexVar=<span class="code-quote">"colIndex"</span>&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"#{col.name}"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{node.columnValues[colIndex]}"</span>/&gt;
&lt;/o:columns&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>Similarly to an ordinary <u>&lt;o:column&gt;</u> tag, the <u>&lt;o:columns&gt;</u> tag supports <a
        href="#TreeTable2.x-Sorting">sorting</a>, <a href="#TreeTable2.x-Filtering">filtering</a>, <a
        href="#TreeTable2.x-ColumnStyles">style customization</a> and <a href="#TreeTable2.x-SpecifyingUserEvents">columns-specific
    events</a>.</p>

<h5><a name="TreeTable2.x-CombiningColumnsintoGroups"></a>Combining Columns into Groups</h5>

<p>It is possible to combine columns into groups to reflect their logical connections. This can be done by enclosing
    several column tags into the <u>&lt;o:columnGroup&gt;</u> tag. This tag has the set of features similar to that of
    ordinary columns:</p>
<ul class="alternate" type="square">
    <li>Specifying the <b>"header"</b> and <b>"footer"</b> facets for a group of columns. This will show an additional
        header (or footer) that spans across all of the inner columns.
    </li>
    <li>Specifying style for a group of columns as described in the <a href="#TreeTable2.x-ColumnStyles">Column
        Styles</a> section.
    </li>
    <li>Specifying events for a group of columns as described in the <a href="#TreeTable2.x-SpecifyingUserEvents">Specifying
        User Events</a> section.
    </li>
</ul>


<p>Here's a simple example of using column groups:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable value=<span class="code-quote">"#{TreeTableBean.folders}"</span> <span
        class="code-keyword">var</span>=<span class="code-quote">"folder"</span>&gt;
  &lt;o:treeColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"Name"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{folder.name}"</span>/&gt;
  &lt;/o:treeColumn&gt;
  &lt;o:column&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"Date created"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{folder.creationDate}"</span>/&gt;
  &lt;/o:column&gt;
  &lt;o:columnGroup&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"Attributes"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;o:column&gt;
        &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
            &lt;h:outputText value=<span class="code-quote">"Read-only"</span>/&gt;
        &lt;/f:facet&gt;
        &lt;h:outputText value=<span class="code-quote">"#{product.attributes.readOnly}"</span>/&gt;
    &lt;/o:column&gt;
    &lt;o:column&gt;
        &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
            &lt;h:outputText value=<span class="code-quote">"Hidden"</span>/&gt;
        &lt;/f:facet&gt;
        &lt;h:outputText value=<span class="code-quote">"#{product.attributes.hidden}"</span>/&gt;
    &lt;/o:column&gt;
  &lt;/o:columnGroup&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>Note that there are both the columns those are enclosed into <u>&lt;o:columnGroup&gt;</u> tag and the columns those
    are not part of any group. It is also possible to create nested column groups, thus establishing an arbitrary
    hierarchy of columns.</p>

<p>It is possible to emphasize separation of columns into groups with a feature of customizing gridlines for different
    levels of columns (or groups). See the <a href="#TreeTable2.x-ColumnGroupSeparators">Column Group Separators</a>
    section for details.</p>

<h5><a name="TreeTable2.x-ChangingColumnOrder"></a>Changing Column Order</h5>

<p>The <b>columnsOrder</b> attribute of the <u>&lt;o:treeTable&gt;</u> tag lets you explicitly specify the order in
    which the columns will be displayed. This attribute should be declared as a value-binding expression and the bound
    value should be a list containing column IDs for each column in the order you want them to appear. If the <b>columnsOrder</b>
    attribute is not specified, all columns are rendered in the order they are defined. Otherwise, only the columns
    whose IDs are included into this list are rendered.</p>

<p>In the example below, the columns in the <cite>TreeTable</cite> component are ordered explicitly.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>
              columnsOrder=<span class="code-quote">"#{Messages.columnsOrder}"</span>&gt;
  &lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span> /&gt;
  &lt;o:treeColumn id = <span class="code-quote">"subjectColumn"</span>&gt; ... &lt;/o:treeColumn&gt;
  &lt;o:column id = <span class="code-quote">"authorColumn"</span>&gt; ... &lt;/o:column&gt;
  &lt;o:column id = <span class="code-quote">"sentColumn"</span>&gt; ... &lt;/o:column&gt;
  &lt;o:column id = <span class="code-quote">"sizeColumn"</span>&gt; ... &lt;/o:column&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h4><a name="TreeTable2.x-Drag%26DropColumnReordering"></a>Drag &amp; Drop Column Reordering</h4>

<p>It is possible to let the user reorder columns interactively with drag &amp; drop by adding the <u>&lt;o:columnReordering&gt;</u>
    tag into the <u>&lt;o:treeTable&gt;</u> tag. When this feature is turned on, the user can drag the column by its
    header and drop it into the appropriate place in-between columns. The current drop target is highlighted for user's
    convenience. In case of ??TreeTable??s with horizontal scrolling enabled (see the <a
            href="#TreeTable2.x-ContentScrolling">Content Scrolling</a> section), the autoscroll areas will pop up on
    the header's left and/or right sides allowing the user to scroll the table while dragging the column.</p>

<p>The order of columns is read from and saved to the <b>columnsOrder</b> attribute of <u>&lt;o:treeTable&gt;</u> tag,
    so you can bind this attribute to your backing bean if you'd like to receive the column order changes. See the <a
            href="#TreeTable2.x-ChangingColumnOrder">Changing Column Order</a> section for the description of <b>columnsOrder</b>
    attribute.</p>

<p>Mere adding of the <u>&lt;o:columnReordering&gt;</u> tag will turn on the reordering behavior though you can also
    configure the attributes of this tag to adjust styles and appearance of various parts of UI that participate in the
    reordering process.</p>

<p>Dragging the column header creates a visual copy of the header cell that the user is dragging, and it's possible to
    apply an additional style to the dragged cell using the <b>draggedCellStyle</b> and <b>draggedCellClass</b>
    attributes. By default, the dragged cell is displayed as semitransparent and the transparency level can be
    configured using the <b>draggedCellTransparency</b> attribute, where <i>0.0</i> corresponds to the fully-opaque
    display, and <i>1.0</i> corresponds to the fully-transparent display.</p>

<p>The appearance of drop target can be customized with the following attributes</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dropTargetStyle</b>, <b>dropTargetClass</b></td>
            <td class="confluenceTd"> The CSS class applied to the drop target area. The usual attributes that should be
                configured for drop target style are the "background" and "width" CSS attributes.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dropTargetTopImageUrl</b>, <b>dropTargetBottomImageUrl</b></td>
            <td class="confluenceTd"> Allow customizing images that are displayed above and below the drop target (the
                default images display the arrows).
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>Finally, the appearance of the auto-scroll areas that appear on the horizontally-scrollable tables can be configured
    with the following attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>autoScrollAreaStyle</b>, <b>autoScrollAreaClass</b></td>
            <td class="confluenceTd"> The style for the autoscroll areas. You will usually want to configure the
                background, width and possibly border CSS attributes.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>autoScrollAreaTransparency</b></td>
            <td class="confluenceTd"> The transparency level for the autoscroll areas. The default value is <i>0.5</i>,
                which means a semitransparent display. The value of <i>0.0</i> corresponds to the fully opaque display
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>autoScrollLeftImageUrl</b>, <b>autoScrollRightImageUrl</b></td>
            <td class="confluenceTd"> The images that are displayed in the left and right autoscrolling areas
                respectively
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>Here's an example of turning on the column reordering feature for TreeTable with customizing the drop target color
    and binding the column order to a backing bean:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable ...
    columnsOrder=<span class="code-quote">"#{Messages.columnsOrder}"</span>&gt;

  &lt;o:columnReordering dropTargetStyle=<span class="code-quote">"background: red"</span>/&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h4><a name="TreeTable2.x-ColumnResizing"></a>Column Resizing</h4>

<p>It is possible to let the user resize columns by adding the <u>&lt;o:columnResizing&gt;</u> tag as a child of <u>&lt;o:treeTable&gt;</u>
    tag. When column resizing is turned on, the user can drag the column header separators to resize columns. The total
    TreeTable width is not affected by the process of resizing columns. It should also be noted that if a TreeTable
    doesn't have a fixed width specification, for example when it is declared to have 100% width, then table layout
    behavior is slightly changed when column resizing is turned on. The TreeTable is loaded with its width properly
    calculated using the specified relative width, though after the page is loaded the TreeTable's width is fixed and is
    not recalculated.</p>

<p>The <u>&lt;o:columnResizing&gt;</u> tag can be added without specifying any attributes, though there are some
    optional configuration attributes. The <b>resizeHandleWidth</b> attribute specifies the size of the "dragging area"
    near the column header separator. This area can be wider than the separator itself to make it easier for the user to
    locate the draggable area. The <b>minColWidth</b> attribute can be used to specify the minimum width that a column
    can take after resizing. Both of these attributes can be specified in any CSS units except percent.</p>

<p>Here's an example of adding the column resizing capability to a TreeTable:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>
              columnsOrder=<span class="code-quote">"#{Messages.columnsOrder}"</span>
              width=<span class="code-quote">"100%"</span>&gt;
  &lt;o:columnResizing resizeHandleWidth=<span class="code-quote">"10px"</span> minColWidth=<span class="code-quote">"50px"</span>/&gt;

  &lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span> /&gt;
  &lt;o:treeColumn id = <span class="code-quote">"subjectColumn"</span>&gt; ... &lt;/o:treeColumn&gt;
  &lt;o:column id = <span class="code-quote">"authorColumn"</span>&gt; ... &lt;/o:column&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    The TreeTable's <b>width</b> attribute must be specified when using the column resizing feature.
</blockquote>

<p>There are also two per-column attributes that are applicable only when TreeTable has the column resizing feature. It
    is possible to make certain column non-resizeable by assigning <i>"false"</i> to the column's <b>resizeable</b>
    attribute. There is also the possibility to specify the minimum resizing width on a per-column basis. Specifying the
    column's <b>minResizingWidth</b> attribute overrides the default minimum width value defined by the <u>&lt;o:columnResizing&gt;</u>
    tag.</p>

<p>Column width changes made by the user can be persisted between different visits of the appropriate page using the <u>
    &lt;o:columnResizing&gt;</u> tag's <b>resizingState</b> attribute. This attribute can be bound to a backing bean
    property having the <tt>org.openfaces.component.table.ColumnResizingState</tt> type. This property will be written
    to save the current column widths when columns are resized, and will be read when the table is rendered next time.
    The additional <u>&lt;o:autoSaveState&gt;</u> attribute defines when the resizing state is sent to the server (and
    thus when the <b>resizingState</b> attribute binding is updated). By default it is set to <b>true</b>, which means
    that column widths are saved on-the-fly with Ajax requests after any column is resized. Setting this attribute to
    <b>false</b> will turn off the column width saving Ajax requests and will make the column widths data to be sent to
    the server along with the nearest form submission (or Ajax TreeTable component submission).</p>

<h4><a name="TreeTable2.x-DisplayingColumnMenus"></a>Displaying Column Menus</h4>

<p>It is possible to add the column menu to allow performing the standard column operations such as sorting, showing and
    hiding columns, or to provide custom column-specific operations. The column menu feature is turned on by specifying
    the <b>"columnMenu"</b> facet. Specifying this facet makes a drop-down button to appear in the column's header when
    the user hovers over the header, and pressing this button shows the menu. You can either specify the standard column
    menu with the <u>&lt;o:columnMenu&gt;</u> tag in this facet, or a custom menu with the <u>&lt;o:popupMenu&gt;</u>
    facet. By default, this menu will be available through the header of all columns except selection and check-box
    columns. You can turn off the displaying of column menu for a certain column(s), or turn it on for
    selection/check-box columns using the <b>menuAllowed</b> boolean attribute on <u>&lt;o:column&gt;</u> or other
    column tags.</p>

<p>It is possible to customize the content and appearance of the standard menu by customizing the <u>&lt;o:columnMenu&gt;</u>
    tag's attributes and child tags. Adding any menu item tags inside of the <u>&lt;o:columnMenu&gt;</u> tag will
    replace the standard structure with the custom menu item hierarchy. This provides the full flexibility for
    reordering, restyling or removing the standard items and adding the custom ones. The standard menu items can be
    specified with the following tags:</p>
<ul class="alternate" type="square">
    <li><u>sortAscendingMenuItem</u> tag as the name says allows sorting the column in an ascending order;</li>
    <li><u>sortDescendingMenuItem</u> tag allows sorting the column in an descending order;</li>
    <li><u>hideColumnMenuItem</u> allows hiding the column;</li>
    <li><u>columnVisibilityMenu</u> tag can be embedded into the ordinary <u>&lt;o:menuItem&gt;</u> tag to display the
        column visibility customization sub-menu, where all columns are listed with check-boxes against each of them.
    </li>
</ul>


<p>Additionally you can place a <u>&lt;o:menuSeparator&gt;</u> tag to insert separators and a <u>&lt;o:menuItem&gt;</u>
    tag to add custom menu items. Similarly, you can avoid displaying the standard menu at all, and specify the <u>popupMenu</u>
    tag as the content of the <b>"columnMenu"</b> facet for an entirely custom column menu.</p>

<p>Here's a simple example of displaying the customized menu, with two additional "Select Column" and "Unselect Column"
    menu items:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">  &lt;o:treeTable id=<span class="code-quote">"treeTable"</span> ...&gt;
    ...
    &lt;f:facet name=<span class="code-quote">"columnMenu"</span>&gt;
      &lt;o:columnMenu indentStyle=<span class="code-quote">"color: yellow"</span>&gt;
        &lt;o:sortAscendingMenuItem/&gt;
        &lt;o:sortDescendingMenuItem/&gt;
        &lt;o:hideColumnMenuItem/&gt;
        &lt;o:menuSeparator/&gt;
        &lt;o:menuItem value=<span class="code-quote">"Columns"</span>&gt;
          &lt;o:columnVisibilityMenu/&gt;
        &lt;/o:menuItem&gt;
        &lt;o:menuSeparator/&gt;
        &lt;o:menuItem value=<span class="code-quote">"Select Column"</span> onclick=<span class="code-quote">"selectColumn(O$('form:treeTable').getCurrentColumn().index);"</span>/&gt;
        &lt;o:menuItem value=<span class="code-quote">"Unselect Column"</span> onclick=<span class="code-quote">"unselectColumn(O$('form:treeTable').getCurrentColumn().index);"</span>/&gt;
      &lt;/o:columnMenu&gt;
    &lt;/f:facet&gt;
    ...
  &lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<p>Note that in order to implement functionality for custom menu items, you can use the <tt>getCurrentColumn()</tt>
    client-side method to detect the column for which the popup menu is invoked. This function returns the client-side
    column object where only one field is currently available: <tt>index</tt>. This is a zero-based index of a column in
    a list of currently rendered columns.</p>

<p>The standard menu and menu item tags can be customized with the same attributes as the usual <u>popupMenu</u> and <u>
    &lt;o:menuItem&gt;</u> tags (except some obvious non-applicable attributes such as <b>subMenuImageUrl</b> for <u>sortAscendingMenuItem</u>
    since it can't have a sub-menu, etc).</p>

<p>The column visibility sub-menu (displayed as part of the standard menu or specified in a customized menu with the <u>columnVisibilityMenu</u>)
    has a two-fold way of detecting the column names for displaying in the menu. First, it checks the optional column's
    <u>header</u> attribute (which exists in all column tags), and if this attribute is not defined, then it inspects
    the content of the <b>"header"</b> facet of the appropriate column and takes the value of the first
    <tt>UIOutput</tt> component found in that facet (such as <u>&lt;h:outputText&gt;</u>).</p>

<p>The appearance of the drop-down button that appears in the column header and invokes the column's popup menu can be
    customized with the <b>"columnMenuButton"</b> facet. This facet must contain the <u>&lt;o:captionButton&gt;</u> tag
    where you can customize all appearance properties for the menu invoker button.</p>

<p>Note that the column visibility changes made with the column menu are reflected into the <b>columnsOrder</b>
    attribute of the <u>&lt;o:treeTable&gt;</u> tag, so you can bind that attribute to be able to save column visibility
    between different page visits.</p>

<h4><a name="TreeTable2.x-FetchingDataonTreeTableRendering"></a>Fetching Data on TreeTable Rendering</h4>

<p>When the <cite>TreeTable</cite> component is rendered the data is fetched two times from the data source, the same as
    for the standard <u>&lt;h:dataTable&gt;</u> component. However, on the post requests, the data is fetched only once
    for the display-only <cite>TreeTables</cite>. The display-only mode means that there is no <cite>UIInput</cite>,
    <cite>UICommand</cite> components and the checkbox column and selection features are disabled. If the <cite>TreeTable</cite>
    is not in display-only mode, the data is fetched twice just like in the standard <cite>DataTable</cite> component.
</p>

<h4><a name="TreeTable2.x-ConcurrentDataModifications"></a>Concurrent Data Modifications</h4>

<p>The <cite>TreeTable</cite> component allows you to embed any editable components in its cells, for example <cite>HTMLInputText</cite>,
    <cite>HTMLSelectManyCheckBox</cite>, <cite>HTMLSelectOneListBox</cite>, etc. However, in this case, a problem with
    concurrent data modification may arise. For example, while one user is editing some nodes, the other can delete one
    of these nodes. The <cite>TreeTable</cite> component provides a mechanism for resolving this kind of problems. If
    node data meets the <a href="#TreeTable2.x-ModelNodeObjectsRequirements">node objects requirements</a>, edited data
    is saved properly, even if the node order has changed.</p>

<h4><a name="TreeTable2.x-InspectingtheDisplayedRows"></a>Inspecting the Displayed Rows</h4>

<p>There are several factors that affect the list of items displayed in the table, such as filtering, sorting and node
    preloading strategies. You can get the list of data objects for the currently displayed rows in two ways:</p>
<ul class="alternate" type="square">
    <li>Declare the <b>displayedRowDatas</b> attribute in your <b>&lt;o:treeTable&gt;</b> tag as a value binding that
        refers to a property of a list, set or array type. Note that the specified property will never be read by the
        TreeTable, and will only be written to.
    </li>
    <li>Use the <tt>getDisplayedrowDatas()</tt> object of <tt>TreeTable</tt> class if you'd like to use a programmatic
        approach.
    </li>
</ul>


<p>Note that the lists received in this way will include rows for all preloaded nodes, regardless of whether they are
    expanded or not.</p>

<h4><a name="TreeTable2.x-HeadersandFooters"></a>Headers and Footers</h4>

<p>The <cite>TreeTable</cite> component has the header and footer areas that are displayed as the first and the last
    rows of the table and span the width of the component. The contents of the areas can be specified with the <b>"header"</b>
    and <b>"footer"</b> facets of the <u>&lt;o:treeTable&gt;</u> tag. The styles for the areas can also be customized
    (see the section <a href="#TreeTable2.x-SectionStyles">Section Styles</a>).</p>

<p>The <cite>TreeTable</cite> component also has two special areas that are located right before and after the table.
    The contents of these areas can be specified with the <b>"above"</b> and <b>"below"</b> facets of the <u>&lt;o:treeTable&gt;</u>
    tag.</p>

<p>Note that the content of all the facets described above is refreshed after Ajax requests that reload the entire
    <cite>TreeTable</cite> content (as in the case of filtering and sorting updates).</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span> style=<span
        class="code-quote">"border:dotted 1px gray"</span>&gt;
...
      &lt;f:facet name=<span class="code-quote">"above"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"'Above' facet goes before the TreeTable"</span>/&gt;
      &lt;/f:facet&gt;
      &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"'Header' facet goes as the first row of the TreeTable"</span>/&gt;
      &lt;/f:facet&gt;
      &lt;f:facet name=<span class="code-quote">"footer"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"'Footer' facet goes as the last row of the TreeTable"</span>/&gt;
      &lt;/f:facet&gt;
      &lt;f:facet name=<span class="code-quote">"below"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"'Below' facet goes after the TreeTable"</span>/&gt;
      &lt;/f:facet&gt;&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>The following figure shows all the facets defined in the previous example:</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/2-treeTableFacets.gif"
        style="border: 0px solid black"></span></p>

<h4><a name="TreeTable2.x-EmptyDataMessage"></a>Empty Data Message</h4>

<p>If there are no records to display in the cells of the <cite>TreeTable</cite> component, a default <i>"No
    records"</i> message is displayed. To turn it off, set the <b>noDataMessageAllowed</b> attribute to <i>"false"</i>
    (by default, it is <i>"true"</i>). You can specify your own message text by using the <b>noDataMessage</b> facet of
    the <u>&lt;o:treeTable&gt;</u> tag. To apply styles to the row displaying this message, use the
    <b>noDataRowStyle</b> and <b>noDataRowClass</b> attributes of the <u>&lt;o:treeTable&gt;</u> tag.</p>

<p>If there is data in the data source but no records satisfy the current filtering settings (see the section <a
        href="#TreeTable2.x-Filtering">Filtering</a> below), then a different message <i>"No records satisfying the
    filtering criteria"</i> is displayed. You can change this message text by using the <b>noFilterDataMessage</b>
    facet.</p>

<p>The example below shows a customized message for empty data in the <cite>TreeTable</cite> component.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>
       noDataRowStyle=<span class="code-quote">"color:red; font-weight:bold; font-size:20pt"</span>&gt;
  &lt;f:facet name=<span class="code-quote">"noDataMessage"</span>&gt;
       &lt;h:outputText value=<span class="code-quote">"There is no data to display"</span>&gt;
  &lt;/f:facet&gt;
...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h4><a name="TreeTable2.x-ContentScrolling"></a>Content Scrolling</h4>

<p>It is possible to configure the <cite>TreeTable</cite> component to scroll its content when all rows (and/or columns)
    cannot fit within the allotted area. This can be done simply by placing the <u>&lt;o:scrolling&gt;</u> inside of the
    <u>&lt;o:treeTable&gt;</u> tag. Adding this attribute makes the <cite>TreeTable</cite> to show the vertical
    scrollbar allowing the user to scroll through the <cite>TreeTable</cite>'s data rows. Header and footer rows remain
    fixed independent of scrolling.</p>

<p>The <u>&lt;o:scrolling&gt;</u> tag makes it possible to turn on vertical or horizontal scrolling modes, or allow both
    scrolling directions at the same time. This can be done using the <b>vertical</b> and <b>horizontal</b> attributes
    of the <u>&lt;o:scrolling&gt;</u> tag, which are equal to <i>true</i> and false by default respectively. By default,
    assigning <i>true</i> to any of these attributes makes the appropriate scroll-bar to be displayed regardless of
    where all data (rows or columns) entirely fits in the visible area or not. You can set the <b>autoScrollbars</b>
    attribute to <i>true</i> to show the scrollbars only when there's something to scroll, so that they are
    automatically hidden when the data entirely fits in the visible area.</p>

<p>If vertical scrolling is turned on, the table's height is fixed according to the CSS height attribute specified for
    the table (through table's <b>style</b> or <b>styleClass</b> attributes). It is also possible to modify this
    behavior by setting the <b>minimizeHeight</b> attribute of <u>&lt;o:scrolling&gt;</u> tag to <i>true</i>. Setting
    this attribute will make the table reduce its height by removing the empty space that remains when there's little
    rows and no scrolling is required.</p>

<p>It is possible to exclude one or more columns from horizontal scrolling and fix them on the <cite>TreeTable</cite>'s
    left or right side by specifying the <b>fixed</b> attribute of the appropriate column(s) or column group(s). Note
    that only the first (and/or last) column(s) are allowed to be fixed, which means that you can't declare the
    <b>fixed</b> attribute for a column that resides in the middle of column list and is surrounded by non-fixed
    columns.</p>

<p>The following example outlines the declaration of a <cite>TreeTable</cite> with both horizontal and vertical
    scrolling having its first two columns fixed:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable ...&gt;
  &lt;o:scrolling horizontal=<span class="code-quote">"<span class="code-keyword">true</span>"</span>/&gt;
  ...

  &lt;o:checkboxColumn fixed=<span class="code-quote">"<span class="code-keyword">true</span>"</span> .../&gt;
  &lt;o:column fixed=<span class="code-quote">"<span class="code-keyword">true</span>"</span> .../&gt;
  &lt;o:column .../&gt;
  &lt;o:column .../&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<p>The current scroll position can be detected and manipulated using the <b>position</b> property of the <u>&lt;o:scrolling&gt;</u>
    tag. This attribute should be bound to a variable of type <tt>java.awt.Point</tt>.</p>

<h4><a name="TreeTable2.x-Sorting"></a>Sorting</h4>

<p>The <cite>TreeTable</cite> component supports column-wise sorting. The user should click the header of any sortable
    column to sort the data displayed in it. Subsequent clicks on the header changes the sort order from ascending to
    descending, and vice versa.</p>

<p>Data can be sorted only by "sorting-aware" columns. To make a specific column sortable, you should specify the <b>sortingExpression</b>
    and, optionally, <b>sortingComparator</b> attribute for that column. The <b>sortingExpression</b> attribute
    specifies the value that should be used when sorting the rows by that column. It should be declared as a
    value-binding expression. The <b>sortingComparator</b> attribute defines the comparator that is used to compare the
    values provided by the <b>sortingExpression</b> attribute. This attribute should be specified as a value-binding
    expression and should reference the object that implements the <tt>java.util.Comparator</tt> interface. If the <b>sortingComparator</b>
    attribute is not specified, <b>sortingExpression</b> should evaluate to either a primitive type or an object that
    implements the <tt>java.lang.Comparable</tt> interface, for example <tt>String</tt>. To perform case-insensitive
    comparison of String values, the <b>sortingComparator</b> attribute provides a special <i>"caseInsensitiveText"</i>
    value.</p>

<p>The following example shows the <cite>TreeTable</cite> component in which messages appear sorted by subject on page
    load:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span> sortLevel=<span
        class="code-quote">"0"</span>&gt;
  &lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span> /&gt;
  &lt;o:treeColumn id=<span class="code-quote">"subjectColumn"</span>
                sortingExpression=<span class="code-quote">"#{message.subject}"</span>&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Subject"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
  &lt;o:column id=<span class="code-quote">"authorColumn"</span>&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"From"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{message.author.userName}"</span>/&gt;
  &lt;/o:column&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p><a href="#TreeTable2.x-SpecifyingDynamicColumns">Dynamic columns</a> support sorting as well. Just like ordinary
    columns, dynamic columns can be made sortable by specifying the <b>sortingEnabled</b> attribute in <u>&lt;o:columns&gt;</u>
    tag. In this case, all dynamic columns become sortable. Though in some cases it's needed to make only a portion of
    columns sortable. This can be accomplished by declaring the <b>sortingEnabled</b> attribute of the <u>&lt;o:columns&gt;</u>
    tag. This attribute can be specified as a value-binding expression that refers to a boolean value indicating whether
    or not the current dynamic column is sortable based on the column data variable. You can also optionally specify the
    <b>sortingComparator</b> attribute. Note that the purpose and usage of <b>sortingEnabled</b> and <b>sortingComparator</b>
    attributes are the same as for the <u>&lt;o:column&gt;</u> tag, but they must be specified as a value-binding
    expressions that include a column data variable for specifying different sorting values and different sorting
    comparators for each column.</p>

<p>Here is an example of using the sorting feature in dynamic columns:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"node"</span>&gt;
  &lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{TreeTableBean.nodeChildren}"</span>/&gt;
  &lt;o:treeColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"name"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{node.name}"</span>/&gt;
  &lt;/o:treeColumn&gt;
  &lt;o:columns value=<span class="code-quote">"#{TreeTableBean.dynamicColumns}"</span>
           <span class="code-keyword">var</span>=<span class="code-quote">"col"</span>
           sortingExpression=<span class="code-quote">"#{node.dynamicColumns[col]}"</span>&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
        &lt;h:outputText value=<span class="code-quote">"#{col}"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:inputText value=<span class="code-quote">"#{node.dynamicColumns[col]}"</span>/&gt;
  &lt;/o:columns&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>It is also possible to make the selection and check-box columns sortable. This can be done simply by setting their
    <b>sortable</b> attribute to <i>"true"</i>. Here's an example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable value=<span class="code-quote">"#{tableBean.tableValue}"</span>
             <span class="code-keyword">var</span>=<span class="code-quote">"row"</span>&gt;
  &lt;o:multipleNodeSelection/&gt;
  &lt;o:selectionColumn sortable=<span class="code-quote">"<span class="code-keyword">true</span>"</span>/&gt;
  &lt;o:checkBoxColumn sortable=<span class="code-quote">"<span class="code-keyword">true</span>"</span>/&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>When the <cite>TreeTable</cite> component is loaded for the first time, its data is rendered unsorted. You can
    specify which column will be sorted on page load and in what order using the <b>sortColumnId</b> and <b>sortAscending</b>
    attributes. The <b>sortColumnId</b> attribute is a string attribute, where you specify the ID of the column by which
    to sort the table. The <b>sortAscending</b> boolean attribute is used to specify the sort order. When <b>sortAscending</b>
    is <i>"true"</i>, the table is sorted in ascending order, and vice versa.</p>

<p>Because the <cite>TreeTable</cite> component displays hierarchical data, sorting can be performed only across a
    certain level of the hierarchy, i.e. by comparing the nodes only with their siblings. So sorting in the <cite>TreeTable</cite>
    component is performed among children of each separate node, without mixing with nodes of different parents.</p>

<p>The level at which to perform sorting is specified by the <b>sortLevel</b> integer attribute of the <u>&lt;o:treeTable&gt;</u>
    tag. The default value is <i>-1</i>, which means that sorting is applied to all levels of the hierarchy in the
    <cite>TreeTable</cite> component. When set to <i>"0"</i> (top-most level) or greater, sorting is restricted to only
    one specified level. For example, a value <i>"0"</i> means that only the nodes at the top-most level are sorted
    against each other, while all their children remain unsorted. A value <i>"1"</i> means that only the nodes of the
    level next to the top-most one are sorted, while all other levels are not affected.</p>

<p>The image that displays the sort direction is customizable. To change it, use the <b>sortedAscendingImageUrl</b> and
    <b>sortedDescendingImageUrl</b> attributes. Note that in order to have the column header text and sort image
    correctly aligned, the sort image should be approximately of the same height as characters in the header.</p>

<h5><a name="TreeTable2.x-SortingRelatedStyles"></a>Sorting-Related Styles</h5>

<p>It is possible to highlight headers of sortable columns using the following styling attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Description</th>
            <th class="confluenceTh"> <pre>   Style attributes     </pre></th>
            <th class="confluenceTh"> <pre>   Class attributes     </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"> Sortable column header</td>
            <td class="confluenceTd"><b>sortableHeaderStyle</b></td>
            <td class="confluenceTd"><b>sortableHeaderClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Rollover style for sortable column header</td>
            <td class="confluenceTd"><b>sortableHeaderRolloverStyle</b></td>
            <td class="confluenceTd"><b>sortableHeaderRolloverClass</b></td>
        </tr>
        </tbody>
    </table>
</div>

<p>The styles different parts of a sorted column can be customized using the following attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Parts of a sorted column</th>
            <th class="confluenceTh"> <pre>    Style attributes     </pre></th>
            <th class="confluenceTh"> <pre>    Class attributes     </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire column</td>
            <td class="confluenceTd"><b>sortedColumnStyle</b></td>
            <td class="confluenceTd"><b>sortedColumnClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column header</td>
            <td class="confluenceTd"><b>sortedColumnHeaderStyle</b></td>
            <td class="confluenceTd"><b>sortedColumnHeaderClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column body</td>
            <td class="confluenceTd"><b>sortedColumnBodyStyle</b></td>
            <td class="confluenceTd"><b>sortedColumnBodyClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column footer</td>
            <td class="confluenceTd"><b>sortedColumnFooterStyle</b></td>
            <td class="confluenceTd"><b>sortedColumnFooterClass</b></td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="TreeTable2.x-Filtering"></a>Filtering</h4>

<p>The <cite>TreeTable</cite> component provides a powerful mechanism for interactive data filtering to make it easier
    for the users to browse data sets of any size and complexity. It is possible to:</p>
<ul class="alternate" type="square">
    <li>define column data filters,</li>
    <li>define filters that search data on a complex expression rather than a single-column expression,</li>
    <li>use different types of filter components,</li>
    <li>place filter components inside of the table or anywhere on the page,</li>
    <li>customize all aspects of filtering behavior including search condition, case sensitivity, etc.,</li>
    <li>customize all aspects of filters' visual appearance,</li>
    <li>use the composite filter builder (the <cite><a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/CompositeFilter+2.x"
                                                       title="CompositeFilter 2.x">CompositeFilter</a></cite> component)
        as a universal filter component to allow the user build complex filter criteria interactively.
    </li>
    <li>eaily add support for handling large data sets while utilizing all kinds of filters attached to the table.</li>
</ul>


<h5><a name="TreeTable2.x-BasicUsage"></a>Basic Usage</h5>

<p>Even though it has a lot of features and customization possibilities, filtering is quite easy to incroporate into a
    table. The filtering functionality is<br>
    defined using the filter tags, which when attached to a table, add a filtering interface and behavior according to
    the tag's customization. There are the following filter tags:</p>
<ul class="alternate" type="square">
    <li><u>&lt;o:inputTextFilter&gt;</u> – displays a text field that filters the data according to the expression
        specified in the filter.
    </li>
    <li><u>&lt;o:dropDownFieldFilter&gt;</u> – displays a drop-down field that filters the data according to the
        expression specified in the filter. The drop-down list contains all values that present in a table for the
        filter's expression or a custom list, so the user can type a value manually or select one from the list.
    </li>
    <li><u>&lt;o:comboBoxFilter&gt;</u> – displays a combobox that filters the data according to the expression
        specified in the filter. The combobox contains all values that present in a table for the filter's expression,
        or a custom list.
    </li>
    <li><u>&lt;o:compositeFilter&gt;</u> – displays a filter builder component where the user can compose a set of
        criteria based on table's columns. See the <a href="#TreeTable2.x-UsingCompositeFilter">Using Composite
            Filter</a> section below and the <cite><a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/CompositeFilter+2.x"
                                                      title="CompositeFilter 2.x">CompositeFilter</a></cite> component
        documentation.
    </li>
</ul>


<p>These filters can be added in two ways:</p>
<ul class="alternate" type="square">
    <li>Declared anywhere on a page and bound to the table using the filter's <b>for</b> attribute, which is used in the
        same way as the <b>for</b> attribute for the standard <u>&lt;h:outputLabel&gt;</u> and <u>&lt;h:message&gt;</u>
        components.
    </li>
    <li>Placed into a <b>"subHeader"</b> (or other) facet of a table's column, which will automatically bind the filter
        to a containing table without using the <b>for</b> attribute (not applicable for <u>
            &lt;o:compositeFilter&gt;</u>).
    </li>
</ul>


<p>Here's a simple example of specifying both an out-of-table filter and column filters:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:inputTextFilter <span class="code-keyword">for</span>=<span
        class="code-quote">"tasksTree"</span> expression=<span class="code-quote">"#{task.name}"</span>/&gt;
...
&lt;o:treeTable id=<span class="code-quote">"tasksTree"</span> <span class="code-keyword">var</span>=<span
            class="code-quote">"task"</span> ...&gt;
  &lt;o:dynamicTreeStructure .../&gt;
  &lt;o:treeColumn ...&gt;
    &lt;f:facet name=<span class="code-quote">"subHeader"</span>&gt;
      &lt;o:inputTextFilter/&gt;
    &lt;/f:facet&gt;
    &lt;h:inputText value=<span class="code-quote">"#{task.name}"</span>
  &lt;/o:treeColumn&gt;
  &lt;o:column ...&gt;
    &lt;f:facet name=<span class="code-quote">"subHeader"</span>&gt;
      &lt;o:dropDownFieldFilter/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{task.owner}"</span>/&gt;
  &lt;/o:column&gt;
  &lt;o:column ...&gt;
    &lt;f:facet name=<span class="code-quote">"subHeader"</span>&gt;
      &lt;o:comboBoxFilter/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{task.priority}"</span>/&gt;
  &lt;/o:column&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<p>The <b>expression</b> attribute defines a value that will be searched for (or filtered) with this filter. As you can
    see in the example above this attribute can be omitted when filter tag is declared inside of column. In this case
    the filter will automatically detect the expression from the first output component (<tt>UIOutput</tt> descendant)
    displayed by the column. Though you can specify the <b>expression</b> attribute explicitly if it should differ from
    the autodetected one, or if there's no output component in a column.</p>

<h5><a name="TreeTable2.x-UsingCompositeFilter"></a>Using Composite Filter</h5>

<p>As opposed to the simple one-field filters like those defined with <u>&lt;o:inputTextFilter&gt;</u>, <u>&lt;o:dropDownFieldFilter&gt;</u>,
    and <u>&lt;o:comboBoxFilter&gt;</u> tags, the composite filter (defined with <u>&lt;o:compositeFilter&gt;</u> tag)
    is a complex type of filter where the user interactively builds search criteria for searching across one or more
    columns.</p>

<p>Just like the simple filters, composite filter can be placed anywhere on a page and bound to a table with the
    <b>for</b> attribute, as demonstrated in this example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:compositeFilter <span class="code-keyword">for</span>=<span class="code-quote">"employeesTable"</span>/&gt;
...
&lt;o:treeTable id=<span class="code-quote">"employeesTable"</span> <span class="code-keyword">var</span>=<span
            class="code-quote">"employee"</span> ...&gt;
  &lt;o:dynamicTreeStructure .../&gt;
  &lt;o:treeColumn ...&gt;
    &lt;h:outputText value=<span class="code-quote">"#{task.owner}"</span>/&gt;
  &lt;/o:treeColumn&gt;
  &lt;o:column ...&gt;
    &lt;h:outputText value=<span class="code-quote">"#{employee.priority}"</span>/&gt;
  &lt;/o:column&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<p>This simple declaration attaches the composite filter to a table and makes it autodetect the set of columns, with
    their types and names from the attached table. Though you can turn off the autodetection functionality and specify
    the column data for this filter explicitly if the list of columns in this filter should be different than the
    autodetected one. See <cite>CompositeFilter</cite> documentation for details.</p>

<p>A composite filter doesn't conflict with the other filters attached to the same table, so you can for example
    optionally declare column filters as well, and the table will display the data that takes into account all of the
    attached filters.</p>

<p>The <cite>CompositeFilter</cite> component can also be used as a standalone filter where the user-composed filter
    criteria can be used by the application code without explicit attachment to a table. Please read the full
    information about using the composite filter on the <a href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/CompositeFilter+2.x"
                                                           title="CompositeFilter 2.x"><cite>CompositeFilter</cite>
        documentation</a> page, and the sections below cover the details of using the simple filters.</p>

<h5><a name="TreeTable2.x-CustomizingFilteringOptions"></a>Customizing Filtering Options</h5>

<p>The <u>&lt;o:inputTextFilter&gt;</u>, <u>&lt;o:dropDownFieldFilter&gt;</u>, and <u>&lt;o:comboBoxFilter&gt;</u>
    filters can filter any type of data (through the <b>expression</b> attribute or the autodetected column expression).
    The converter for this type of data is detected by the filter automatically from the parent column or filter
    expression type (when expression is specified explicitly). It is also possible to specify the converter explicitly
    with the <b>converter</b> attribute or adding a a converter as a filter's child tag.</p>

<p>By default, the search is performed by substring if a filter is bound to a string type and by exact match for any
    other type of data. The exception is the <u>&lt;o:comboBoxFilter&gt;</u> filter which searches by exact match for
    all types of data by default. The default filtering condition can be changed using the <b>condition</b> attribute,
    which can take the following values:</p>
<ul class="alternate" type="square">
    <li><i>"equals"</i></li>
    <li><i>"contains"</i> (applicable for only for <tt>String</tt> fields)</li>
    <li><i>"beginsWith"</i> (applicable for only for <tt>String</tt> fields)</li>
    <li><i>"endsWith"</i> (applicable for only for <tt>String</tt> fields)</li>
    <li><i>"less"</i></li>
    <li><i>"greater"</i></li>
    <li><i>"lessOrEqual"</i></li>
    <li><i>"greaterOrEqual"</i></li>
</ul>


<p>It is also possible to invert the condition by prepending one of these values with <i>not</i> keyword. Here are
    examples:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:inputTextFilter condition=<span class="code-quote">"less"</span> expression=<span
        class="code-quote">"#{product.price}"</span> .../&gt;
...
&lt;o:dropDownFieldFilter condition=<span class="code-quote">"not contains"</span> expression=<span class="code-quote">"#{product.features}"</span> .../&gt;
</pre>
    </div>
</div>

<p>By default, the string values are compared in a case-insensitive way and this can be changed by specifying the <b>caseSensitive</b>
    attribute with a value of <i>true</i>.</p>

<p>The current filter value specified in the filter is reflected in the filter's <b>value</b> attribute, so you can bind
    this attribute to a backing bean if you'd like some default filtering values to be present when the page is shown,
    or to be able to save the user-specified values to a backing bean for processing or saving among page visits. The
    <b>value</b> attribute should be bound to a variable of type <tt>ExpressionFilterCriterion</tt>. An instance of this
    class holds the user-specified value in its <b>arg1</b> property.</p>

<p>As mentioned above, <u>&lt;o:dropDownFieldFilter&gt;</u> and <u>&lt;o:comboBoxFilter&gt;</u> display a list of all
    values present in table records for the filter's expression. Though the automatically composed list can be replaced
    with the custom one using the <b>options</b> attribute that should return a collection of items of the same item
    type as values returned by the filter expression.</p>

<h5><a name="TreeTable2.x-CustomizingFilteringBehavior"></a>Customizing Filtering Behavior</h5>

<p>The <u>&lt;o:dropDownFieldFilter&gt;</u> tag has the autosuggestion and autocompletion features turned on by default.
    Autosuggestion means automatically opening the drop-down list when the user starts typing, and filtering the options
    list based on the input. This behavior can be customized with the <b>suggestionMode</b> attribute, which accepts one
    of the following values:</p>
<ul class="alternate" type="square">
    <li><i>"all"</i> – the entire list of options will be shown regardless of input.</li>
    <li><i>"stringStart"</i> – only the items starting with the typed text will be shown.</li>
    <li><i>"substring"</i> – only the items containing the typed text will be shown.</li>
    <li><i>"stringEnd"</i> – only the items ending with the typed text will be shown.</li>
    <li><i>"none"</i> – no autosuggestion behavior takes place, which means that drop-down will not be automatically
        opened when the user starts typing in the filter field.<br>
        The delay and minimal set of typed characters when the drop-down is autoopened can be customized with the <b>suggestionDelay</b>
        and <b>suggestionMinChars</b> attributes.<br>
        Autocompletion is another related feature that completes the partially-specified value right in the field, and
        this behavior can be turned off by assigning <i>false</i> to the <b>autoComplete</b> attribute.
    </li>
</ul>


<p>It is possible to restrict entering values in <u>&lt;o:dropdownFieldFilter&gt;</u> to a list of its options, which
    means that it won't be possible to enter a value that doesn't exist in its drop-down list, which makes the drop-down
    filter like combobox filter in functionality but with a different way of entering a value and different look. This
    can be turned on by specifying the <b>customValueAllowed</b> attribute with a value of <i>false</i>.</p>

<p>By default, the <u>&lt;o:inputTextFilter&gt;</u> and <u>&lt;o:dropDownFilter&gt;</u> filters have the autofiltering
    functionality turned on, which means that the table is automatically filtered as the user types the text in the
    field. The filtering is performed each time when the user stops typing in the field for a while. This autofiltering
    period can be changed with the <b>autoFilterDelay</b> attribute which should be specified as a milliseconds number.
    The autofiltering functionality can be turned off by specifying the <b>autoFilterDelay</b> attribute with a value of
    <i>-1</i>, which means that filtering will be performed when the user presses the Enter key or leaves the filtering
    field.</p>

<p>The <u>&lt;o:inputTextFilter&gt;</u> and <u>&lt;o:dropDownFieldFilter&gt;</u> filters can also be customized to have
    a limit on the number of typed characters with the <b>maxlength</b> attribute. By default it has a value of <tt>Integer.MIN_VALUE</tt>
    which means that there's no limit on the length of typed text.</p>

<h5><a name="TreeTable2.x-CustomizingFilter%27sAppearance"></a>Customizing Filter's Appearance</h5>

<p>The drop-down and combobox filters display the following provide the following items for specifying special filtering
    conditions in addition to the filter value items:<br>
    In addition to the unique column values, the <i>"comboBox"</i> and <i>"dropDownField"</i> filter components provide
    three predefined filter values:</p>
<ul>
    <li><i>"&lt;All&gt;</i> - displays all records, i.e. data is not filtered.</li>
    <li><i>"&lt;Empty&gt;</i> - displays only the records with empty values (only for combobox filters).</li>
    <li><i>"&lt;Non-empty&gt;</i> - displays all records with non-empty values (only for combobox filters).</li>
</ul>


<p>The text for these items can be customized with the <b>allRecordsText</b>, <b>emptyRecordsText</b>, and <b>nonEmptyRecordsText</b>
    attributes respectively, and the style for these items can be customized with the
    <b>predefinedCriterionStyle</b>/<b>predefinedCriterionClass</b> attributes.</p>

<p>When using <u>&lt;o:inputTextFilter&gt;</u> and <u>&lt;o:dropDownFieldFilter&gt;</u>, you can specify the prompt text
    with the <b>promptText</b> attribute. The prompt text is a label or short instruction placed inside the filter
    field. The specified text will be shown to the user while the field is empty and disappear once it gets input focus.
    The style of prompt text can be customized with the the <b>promptTextStyle</b> and <b>promptTextClass</b>
    attributes.</p>

<p>All of the <u>&lt;o:inputTextFilter&gt;</u>, <u>&lt;o:dropDownFieldFilter&gt;</u>, and <u>
    &lt;o:comboBoxFilter&gt;</u> tags have the following common attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>style</b>/<b>styleClass</b></td>
            <td class="confluenceTd"> A style for the filter component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rolloverStyle</b>/<b>rolloverClass</b></td>
            <td class="confluenceTd"> A style for the filter component in rollover state (except <u>&lt;o:comboBoxFilter&gt;</u>).
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>focusedStyle</b>/<b>focusedClass</b></td>
            <td class="confluenceTd"> A style for the filter component in rollover state (except <u>&lt;o:comboBoxFilter&gt;</u>).
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>tabindex</b>, <b>accesskey</b>, <b>title</b>, <b>dir</b>,<br
                    class="atl-forced-newline">
                <b>lang</b></td>
            <td class="confluenceTd"> The standard attributes for input tags.</td>
        </tr>
        </tbody>
    </table>
</div>


<p>There are also many drop-down field specific attributes in the <u>&lt;o:dropDownFieldFilter&gt;</u> tag. These are
    attributes such as <b>buttonAlignment</b>, <b>listAlignment</b>, <b>listStyle</b>, <b>listItemStyle</b>, etc. They
    have the same meaning as their counterparts in the <b>&lt;o:dropDownField&gt;</b> tag. Please see the <a
            href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DropDownField+2.x#DropDownField2.x-CustomizingAppearance">DropDownField</a> documentation
    for the description of these attributes.</p>

<h5><a name="TreeTable2.x-FilteringRelatedStyles"></a>Filtering-Related Styles</h5>

<p>You can apply a style to the sub-header row using the <b>subHeaderRowStyle</b> and <b>subHeaderRowClass</b>
    attributes. The <b>subHeaderRowSeparator</b> attribute lets you can create a style for a line that separates the
    sub-header row and the column header.</p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    You should specify the <b>subHeaderRowSeparator</b> attribute in the same way as the CSS border property
    but without the prefix <i>"border:"</i>. For example, subHeaderRowSeparator="1px dotted black".
</blockquote>

<p>Because the <cite>TreeTable</cite> component displays hierarchical data, the way it shows filtered nodes is different
    from how filtered rows are displayed in the <cite>DataTable</cite>. While the <cite>DataTable</cite> component
    displays only the rows that match filter criteria, the <cite>TreeTable</cite> component may display rows for the
    nodes that are not accepted by filter criteria. This happens when the <cite>TreeTable</cite> component needs to
    display a node at some deep level of the hierarchy which <em>is</em> accepted by filter criteria, whereas its parent
    nodes <em>are not</em>. In this case, all parent nodes of the accepted nodes are also displayed for the sake of
    keeping visible that part of the hierarchy that leads to the accepted node. By default, these "auxiliary" nodes are
    grayed out to distinguish them from filtered nodes.</p>

<p>You can customize the appearance of nodes that satisfy filter criteria by using the <b>filterAcceptedRowStyle</b> and
    <b>filterAcceptedRowClass</b> attributes. To define a style for the nodes that don't meet filter criteria but are
    needed to keep the hierarchy visible, use the <b>filterSubsidiaryRowStyle</b> and <b>filterSubsidiaryRowClass</b>
    attributes.</p>

<h4><a name="TreeTable2.x-NodeSelection"></a>Node Selection</h4>

<p>The selection feature lets the user select one or more nodes in the <cite>TreeTable</cite> component. Selection in
    the <cite>TreeTable</cite> is similar in usage to that in the <cite>DataTable</cite> component. The difference,
    however, is <em>how</em> single and multiple selection modes are configured in the <cite>TreeTable</cite> component
    (see the sections below). To learn more about the selection feature, please refer to the <a
            href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/DataTable+2.x#DataTable2.x-RowSelection">appropriate section</a> in the
    <cite>DataTable</cite> documentation.</p>

<h5><a name="TreeTable2.x-SingleSelectionMode"></a>Single Selection Mode</h5>

<p>To provide single node selection for the <cite>TreeTable</cite> component, use a child <u>&lt;o:singleNodeSelection&gt;</u>
    tag. To detect which node is currently selected or to change selection, the <u>&lt;o:singleNodeSelection&gt;</u> tag
    provides two value-binding attributes that can be bound to a backing bean:</p>
<ul class="alternate" type="square">
    <li><b>nodeData</b> - Defines the node data object for a currently selected node. A value of <i>null</i> means no
        node is currently selected. Note that if you want to change selection from the backing bean, the node data
        object provided by the <b>nodeData</b> attribute should be serializable and correctly implement the
        <tt>equals</tt> and <tt>hashCode</tt> methods.
    </li>
    <li><b>nodePath</b> - Defines the full path of a currently selected node. A value of <i>null</i> means no node is
        currently selected. This attribute should be bound to a property of the <tt>org.openfaces.component.table.TreePath</tt>
        type. Instances of the <tt>TreePath</tt> class are used to reference a node in the tree structure by its node
        value and node values of all its parent nodes.
    </li>
</ul>


<p>If both attributes are specified, but refer to different nodes, the <b>nodePath</b> attribute takes precedence.</p>

<p>You can specify whether selection can be made with the mouse or keyboard (or both) by setting the <b>mouseSupport</b>
    or <b>keyboardSupport</b> attributes of the <u>&lt;o:singleNodeSelection&gt;</u> tag. Both attributes are
    <i>"true"</i> by default.</p>

<p>If you don't what to let the user change the selection, set the <b>enabled</b> attribute of the <u>&lt;o:singleNodeSelection&gt;</u>
    tag to <i>"false"</i> (by default, it is <i>"true"</i>).</p>

<p>The following example shows configuration of single node selection with disabled keyboard support.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>&gt;
  &lt;o:singleNodeSelection
          nodeData=<span class="code-quote">"#{Messages.selectedNodeData}"</span>
          keyboardSupport=<span class="code-quote">"<span class="code-keyword">false</span>"</span>/&gt;
  &lt;o:dynamicTreeStructure
          nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span> /&gt;
  &lt;o:treeColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Subject"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>Note that when the user changes selection, a newly selected node is highlighted on the client side without any
    interaction with the server. So the properties bound to the <b>nodeData</b> and <b>nodePath</b> attributes are
    updated only when the form with the <cite>TreeTable</cite> component is submitted to the server. However, it is
    possible to execute a client action right on selection change. You can do it in two ways:</p>
<ul class="alternate" type="square">
    <li>Using the <b>onchange</b> attribute of the <u>&lt;o:singleNodeSelection&gt;</u> tag. This is a client-side event
        attribute in which you should specify JavaScript code that should be executed every time the user changes
        selection.
    </li>
    <li>Using the <b>action</b> attribute of the <u>&lt;o:singleNodeSelection&gt;</u> tag. The use of this attribute is
        similar to the <b>action</b> attribute of the <cite>HTMLCommandButton</cite> component. This attribute can
        either specify a string defining the static outcome of the selection change action, or it can be defined as a
        method-binding expression, so that you can execute any Java code on the server when the user changes selection.
        In any case, the <b>action</b> attribute causes the form submission on selection change.
    </li>
    <li>You can also turn on the Ajax mode where the Ajax request will be automatically executed when the user changes
        selection. This can be done using the <b>render</b> attribute where you can specify the list of components that
        should be reloaded with Ajax when the selection is changed. This functionality is convenient for use cases when
        you need to update some components that depend on the currently selected item. The usage of the <b>render</b>
        attribute is the same as that for the <u>&lt;o:commandButton&gt;</u> tag. Note that when the <b>render</b>
        attribute is specified, the <cite>TreeTable</cite> and all its data including selection is submitted to the
        server for processing. If the <b>action</b> attribute is specified, the appropriate server-side action will also
        be executed during the Ajax request. By default, no components outside of the <cite>TreeTable</cite> are
        submitted and thus only <cite>TreeTable</cite> parameters themselves are available on the server during the Ajax
        request, though you can include additional components into the list of submitted components using the
        <b>execute</b> attribute. See the details on using the <b>render</b> and <b>execute</b> attributes in the <a
                href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/CommandButton+2.x" title="CommandButton 2.x">CommandButton</a> documentation.
    </li>
</ul>


<p>To apply a style for a selected row, use the <b>style</b> and <b>styleClass</b> attributes of the <u>&lt;o:singleNodeSelection&gt;</u>
    tag. Note that these attributes are targeted at customizing the visual style according to the specified CSS
    declarations, but do not specify which HTML tags will be affected to achieve this. That is, these styles can
    technically be applied to different HTML tags depending on the browser or other conditions to ensure as uniform
    cross-browser appearance of the specified styles as possible. In most cases using these attributes is recommended.
</p>

<p>There is also an additional <b>rawStyleClass</b> attribute which can be used if it is important to guarantee applying
    the specified CSS class(es) to the row tags themselves. In contrast with the <b>style</b> and <b>styleClass</b>
    attributes, this attribute might result in a browser-dependent display of styles, but it can be required if some
    other CSS declarations in your web design depend on a certain class name to be applied strictly to the row tags.</p>


<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    Note that, in general, it is not recommended to create a design that depends on the way that component's
    HTML is rendered. As a solution, the dedicated component's xxxStyle/xxxClass attributes should be used
    for styling different parts of components instead.

    <p>The <cite>TreeTable</cite>'s rows in the current version are rendered with the usual HTML <tt>&lt;tr&gt;</tt>
        and <tt>&lt;td&gt;</tt> tags, and there is no intention to change it in the future currently, but it
        is possible that this will change at some point, so there's no guarantee that the
        <b>rawStyleClass</b> (and other "raw" classes) will be applied to the <tt>&lt;tr&gt;</tt> tags then.
    </p></blockquote>


<h5><a name="TreeTable2.x-MultipleSelectionMode"></a>Multiple Selection Mode</h5>

<p>To provide multiple selection for the <cite>TreeTable</cite> component, use a child <u>&lt;o:multipleNodeSelection&gt;</u>
    tag. The only difference between specifying single and multiple node selection is that the <u>&lt;o:multipleNodeSelection&gt;</u>
    tag has the <b>nodeDatas</b> and <b>nodePaths</b> attributes instead of the <b>nodeData</b> and <b>nodePath</b>
    attributes. These attributes must be specified as value-binding expressions that reference a list, set or array of
    node data objects and <tt>org.openfaces.component.table.TreePath</tt> instances, respectively. Empty lists mean an
    empty selection. Note that if you want to change selection from the backing bean, the node data objects provided by
    the <b>nodeDatas</b> attribute should be serializable and correctly implement the <tt>equals</tt> and
    <tt>hashCode</tt> methods.</p>

<p>All other features, including selection change notifications and styles, are configured in the same way as for single
    node selection.</p>

<p>The following example shows the <cite>TreeTable</cite> component in multiple node selection mode.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>&gt;
  &lt;o:multipleNodeSelection
          nodeDatas=<span class="code-quote">"#{Messages.selectedNodeDatas}"</span> /&gt;
  &lt;o:dynamicTreeStructure
          nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span> /&gt;
  &lt;o:treeColumn header=<span class="code-quote">"Subject"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h5><a name="TreeTable2.x-HierarchicalSelectionMode"></a>Hierarchical Selection Mode</h5>

<p>This selection mode is similar to the multiple selection mode described in the previous section, but it includes the
    behavior where selection of child and parent nodes is interdependent. This selection mode works in conjunction with
    the selection column and/or <cite>SelectRowCheckbox</cite> component described below. When the user clicks a
    check-box for a node which has any child nodes, then selection for all of its child nodes is set (or unset)
    automatically depending on the state of the parent check-box. And the other way, if all of the child nodes are
    selected (or unselected), then the parent node is also automatically marked as selected (or unselected). If some
    child nodes are selected and some are not then the check-box for the parent node will be in the "undefined" state,
    as can be seen in tri-state check-boxes. Such a behavior can commonly be seen in various installation programs where
    the user can make a bulk selection of features by their categories, or customize contents of certain categories
    individually.</p>

<p>This behavior works with any depth of tree structure, but it works only on the nodes which are currently loaded on
    the client (see <a href="#TreeTable2.x-ExpandingandPreloadingNodes">Expanding and Preloading Nodes</a>). For example
    if the <b>preloadedNodes</b> attribute is set to <i>all</i> then then nodes in the entire tree structure are
    included into the auto-selection behavior described above, regardless of whether there are any collapsed nodes. But
    if only a part of nodes is preloaded to the client then this behavior will not include the nodes which have not been
    loaded yet.</p>

<p>Aside for the tag name, the usage of this tag is the same as for the multiple selection described above. Here's an
    example, which includes the select row checkbox (see the <a href="#TreeTable2.x-UsingaSelectRowCheckbox">Using a
        Select Row Checkbox</a> section below for more information):</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>&gt;
  &lt;o:hierarchicalNodeSelection
          nodeDatas=<span class="code-quote">"#{Messages.selectedNodeDatas}"</span> /&gt;
  &lt;o:dynamicTreeStructure
          nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span> /&gt;
  &lt;o:treeColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
        &lt;o:selectAllCheckbox/&gt; Subject
    &lt;/f:facet&gt;
    &lt;o:selectAllCheckbox/&gt; &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<p>The <u>&lt;o:selectAllCheckbox&gt;</u> tag in the column's header is optional, but you can use it to trigger
    selection for all nodes in the tree. You can also use the selection column instead of, or in addition to, the <cite>SelectRowCheckbox</cite>
    on such tree tables with hierarchical selection.</p>

<p>The API for the <u>&lt;o:hierarchicalNodeSelection&gt;</u> tag is the same as for the <u>&lt;o:multipleNodeSeelction&gt;</u>
    tag, but there's an additional <b>trackLeafNodesOnly</b> attribute (<i>true</i> by default). By default, when data
    for a <cite>TreeTable</cite> with hierarchical selection is submitted, <b>nodeDatas</b> and <b>nodePaths</b>
    attributes receive only the list of selected leaf nodes (nodes which don't have any parent nodes). This is
    appropriate for the cases when parent nodes serve just as convenient means of group selection, but it's of course
    still possible to select parent nodes in the user interface itself. Setting this attribute to <i>false</i> will also
    include all of the selected parent nodes along with the leaf ones. Note that the parent nodes with the "undefined"
    state are not included into the list of selected nodes here.</p>

<p>Keyboard navigation for a <cite>TreeTable</cite> having a hierarchical node selection is disabled, and it's only
    possible to control this kind of selection through selection column and <cite>SelectRowCheckbox</cite> components,
    which are described below. Similar to the other selection modes, the selected rows are highlighted by default. You
    can turn this behavior off by specifying the <tt>style="background: none"</tt> attribute of <u>&lt;o:hierarchicalNodeSelection&gt;</u>
    tag.</p>

<h5><a name="TreeTable2.x-UsingaSelectionColumn"></a>Using a Selection Column</h5>

<p>The <cite>TreeTable</cite> component provides a special "selection column" that displays check boxes for multiple
    node selection or radio buttons for single node selection. The selection column is an alternative way for the user
    to change selection and see which row(s) is selected. The selection column is denoted by the <font color="#808080">
        &lt;o:selectionColumn&gt;</font> tag.</p>

<p>For multiple selection mode, you can add a child <u>&lt;o:selectAllCheckbox&gt;</u> tag to the <b>"header"</b> or <b>"footer"</b>
    facets (or both) of the table and/or any of its columns. This will display a check box which when clicked will
    select/deselect all rows. Note that this affects only the nodes that are already preloaded to the client, e.g. it
    won't select/deselect a node if its parent node has never been expanded (and it wasn't preloaded explicitly using
    the <b>preloadedNodes</b> attribute).</p>

<p>Here's an example of a selection column that works on a <cite>TreeTable</cite> with multiple node selection.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>&gt;
  &lt;o:multipleNodeSelection nodeDatas=<span class="code-quote">"#{Messages.selectedNodeDatas}"</span> /&gt;
  &lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span> /&gt;
  &lt;o:selectionColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;o:selectAllCheckbox /&gt;
    &lt;/f:facet&gt;
  &lt;/o:selectionColumn&gt;
  &lt;o:treeColumn header=<span class="code-quote">"Subject"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h5><a name="TreeTable2.x-UsingaSelectRowCheckbox"></a>Using a Select Row Checkbox</h5>

<p>When using multiple selection, it's also possible to display the row selection check-box in any place of a row using
    the <u>&lt;o:selectRowCheckbox&gt;</u> tag. Check-boxes added in this way work in the same way as check-boxes
    displayed by the selection column, and you can use these features interchangeably depending on the design
    requirements of your application. You can actually use selection column and <cite>SelectRowCheckbox</cite> component
    at the same time if needed. The <u>&lt;o:selectRowCheckbox&gt;</u> tag can be placed in any place of any TreeTable's
    column similar to any other regular components displayed in TreeTable's columns.</p>

<p>The <u>&lt;o:selectRowCheckbox&gt;</u> tag has most the attributes of <u>&lt;o:selectBooleanCheckbox&gt;</u> tag,
    which allows customizing all of the check-box'es appearance aspects, such as an ability to display custom check-box
    images in different states. Please see the <u>&lt;o:selectRowCheckbox&gt;</u> tag reference for the list of all
    supported attributes.</p>

<p>Here's a simple example of placing the <cite>SelectRowCheckbox</cite> into a tree column near the column's text. Note
    that the <cite>SelectAllCheckbox</cite> can still be used here if needed, even without using a selection column.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>&gt;
  &lt;o:multipleNodeSelection nodeDatas=<span class="code-quote">"#{Messages.selectedNodeDatas}"</span> /&gt;
  &lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{Messages.nodeChildren}"</span> /&gt;
  &lt;o:treeColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:panelGroup&gt;
        &lt;o:selectAllCheckbox /&gt; &lt;h:outputText value=<span class="code-quote">"Subject"</span>/&gt;
      &lt;/h:panelGroup&gt;
    &lt;/f:facet&gt;
    &lt;o:selectRowCheckbox/&gt; &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h4><a name="TreeTable2.x-UsingaCheckboxColumn"></a>Using a Checkbox Column</h4>

<p>The <cite>TreeTable</cite> component provides a "checkbox column", which is a special visual component that is
    rendered as a column of check boxes and whose values are not stored in the node data object. You can use it as an
    alternative of or in addition to multiple selection or when you need to implement complicated selection models.</p>

<p>To add a checkbox column to the <cite>TreeTable</cite> component, use the <u>&lt;o:checkboxColumn&gt;</u> tag. It has
    two attributes, <b>rowDatas</b> and <b>nodePaths</b> which should be defined as value-binding expressions that
    reference a list of node data objects and <tt>org.openfaces.component.table.TreePath</tt> instances, respectively.
    Please note that the <b>rowIndexes</b> attribute is only applicable for the <cite>DataTable</cite> component. These
    attributes are mutually exclusive and you will normally use just one of them, which suits application logic more
    closely. In addition, you can add a child <u>&lt;o:selectAllCheckbox&gt;</u> tag to the <b>"header"</b> or <b>"footer"</b>
    facets (or both) of the <u>&lt;o:checkboxColumn&gt;</u> (this tag can also be used in the Selection Column
    component).</p>

<p>Note that the checkbox column imposes the same <a href="#TreeTable2.x-ModelNodeObjectsRequirements">requirements</a>
    on the data source as does the selection feature: node data should be serializable and correctly implement the <tt>equals</tt>
    and <tt>hashCode</tt> methods, or the <b>nodeKey</b> attribute should be provided.</p>

<p>It is also important to note that, while the selection column is just an alternative way to manage selection, the
    checkbox column stores a list of selected nodes independently of the selection and independently of each other (when
    several checkbox columns are used in the same <cite>TreeTable</cite> component). For example, you can have selection
    and two checkbox columns that can all be bound to their own properties.</p>

<p>It is also possible to optionally disable or hide check boxes for some nodes depending on application logic. This can
    be done using the <b>disabled</b> and <b>visible</b> attributes of <u>&lt;o:checkboxColumn&gt;</u> tag respectively.
    These attributes can be specified as a simple <i>true</i>/<i>false</i> value, or as an EL expression, which uses any
    of the row variables (see the <a href="#TreeTable2.x-RequestScopeVariables">Request-Scope Variables</a> section).
</p>

<p>The following example shows the usage of the checkbox column with some of the check boxes disabled depending on row
    data objects.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"mesasage"</span>&gt;
  &lt;o:checkboxColumn rowDatas=<span class="code-quote">"#{Messages.checkedMessages}"</span> disabled=<span
            class="code-quote">"#{message.locked}"</span>&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;o:selectAllCheckbox /&gt;
    &lt;/f:facet&gt;
  &lt;/o:checkboxColumn&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h4><a name="TreeTable2.x-DynamicDataLoading"></a>Dynamic Data Loading</h4>

<p>The <cite>TreeTable</cite> component supports dynamic data loading for such features as sorting, filtering, and node
    expansion, using Ajax. The <b>useAjax</b> boolean attribute specifies whether or not to use Ajax. By default, it is
    <i>"true"</i>, which means Ajax is enabled.</p>

<p>If Ajax is not used, when the <cite>TreeTable</cite> component requires data update, the entire page is submitted and
    re-rendered completely with new data for the <cite>TreeTable</cite>. With Ajax, the page is submitted "behind the
    scenes" with only the <cite>TreeTable</cite> component being re-rendered. In case of node expansion, when Ajax is
    enabled only newly expanded nodes are loaded from the server.</p>

<h5><a name="TreeTable2.x-Specifyingthecontentofthe%22above%22and%22below%22facets"></a>Specifying the content of the
    "above" and "below" facets</h5>

<p>The <b>"above"</b> and <b>"below"</b> facets are updated during any actions involving Ajax reload of the <cite>TreeTable</cite>
    component: sorting, filtering and reloading with Ajax component. The following rules are used for placing the
    components in the <b>"above"</b> and <b>"below"</b> facets:</p>
<ul>
    <li>If a component located in the <b>"above"</b> and <b>"below"</b> facet is expected to change as a result of an
        Ajax request, it should have the <b>id</b> attribute specified in order for this component to be re-rendered
        during an Ajax request. If there are many such components inside the same facet, you should wrap them into any
        other component or HTML tag that has the <b>id</b>.
    </li>
    <li>If a certain component is changing its <b>rendered</b> attribute during an Ajax request, this component should
        be placed in some container-component (such as <u>&lt;h:panelGroup&gt;</u>) with the <b>id</b> attribute
        specified.
    </li>
</ul>


<p>Note that <cite>TreeTable</cite> component is a naming container (implements the <tt><a
        href="http://download.oracle.com/docs/cd/E17802_01/j2ee/javaee/javaserverfaces/2.0/docs/api/index.html"
        class="external-link" rel="nofollow">NamingContainer</a></tt> interface), which means that it introduces a
    separate naming scope for all of its child components and facets, and you shouldn't worry about the table's
    child/facet ids to clash with components outside of the table.</p>


<p>Here is an example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable ...&gt;
...
&lt;f:facet name=<span class="code-quote">"below"</span>&gt;
&lt;h:panelGroup id=<span class="code-quote">"panelGroup"</span>&gt;
  &lt;h:outputText value=<span class="code-quote">"#{BackingBean.value1}"</span>/&gt;
  &lt;h:outputText value=<span class="code-quote">"#{BackingBean.value2}"</span>/&gt;
&lt;/h:panelGroup&gt;
&lt;/f:facet&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h4><a name="TreeTable2.x-ExpandingandPreloadingNodes"></a>Expanding and Preloading Nodes</h4>

<p>Using of the <b>foldingEnabled</b> attribute of the <u>&lt;o:treeTable&gt;</u> tag allows you to specify whether the
    user can expand/collapse nodes in the <cite>TreeTable</cite> component. By default, it is <i>"true"</i>.</p>

<p>By default, when the <cite>TreeTable</cite> component is loaded, all its nodes are collapsed. You can change this
    behavior by setting the <b>expansionState</b> attribute. You can specify the <b>expansionState</b> attribute right
    on the JSP page or as a value-binding expression that should be bound to the property of <tt>org.openfaces.component.table.ExpansionState</tt>
    type. The <tt>org.openfaces.component.table.ExpansionState</tt> is just an interface that has different
    implementations for different expansion states. The <b>expansionState</b> attribute can take one of the following
    values:</p>
<ul>
    <li><i>"allExpanded"</i> or an instance of the <tt>org.openfaces.component.table.AllNodesExpanded</tt> class - All
        nodes are displayed in the expanded state.
    </li>
    <li><i>"allCollapsed"</i> or an instance of the <tt>org.openfaces.component.table.AllNodesCollapsed</tt> - All nodes
        are displayed in the collapsed state.
    </li>
    <li><i>"levelsExpanded:NUMBER"</i>, where NUMBER is an integer number greater than or equal to zero. It specifies
        the number of node levels, starting from the top-most one, in which the nodes are displayed in the expanded
        state, while all nodes below this level are collapsed. For example, expansionState="levelsExpanded:1" means that
        only root nodes are expanded. A value of <i>"0"</i> means that no nodes are expanded. If the
        <b>expansionState</b> attribute is specified as a value-binding expression, it should be bound to an instance of
        the <tt>org.openfaces.component.table.SeveralLevelsExpanded</tt> class. The constructor of this class receives
        one integer parameter specifying the level up to which the nodes are expanded like described above.
    </li>
</ul>


<p>In addition to these three values, which can be set both right on the JSP page and when using value binding, there's
    one more value which can be set only with value binding. Specifying the <b>expansionState</b> attribute as an
    instance of the <tt>teamev.jsf.component.treetable.DynamicNodeExpansionState</tt> class denotes all other expansion
    states of the <cite>TreeTable</cite> component which cannot be described with the above three types of values (for
    example, all nodes are collapsed except one). This class has two constructors: a no-args constructor and a
    constructor receiving an instance of <tt>org.openfaces.component.table.ExpansionState</tt> to serve as a default
    expansion state. While the previously described classes represent the "static" expansion state and it's not possible
    to specify an expansion state of individual nodes for them, <tt>DynamicNodeExpansionState</tt> has the <tt>setNodeExpanded(TreePath
        keyPath, boolean expanded)</tt> method which can be used to flexibly customize the expansion state on a per-node
    basis. If you need to expand some specific node programmatically in your application, you can use the <tt>expandNodePath(TreePath
        nodeKeyPath)</tt> method on <tt>TreeTable</tt> component's instance itself. This method invokes <tt>setNodeExpanded</tt>
    method to ensure that all of the parent nodes of the specified node are expanded. Note that both the <tt>DynamicNodeExpansionState.setNodeExpanded</tt>
    and <tt>TreeTable.expandNodePath</tt> methods receive an instance of <tt>TreePath</tt>, which consists of node key
    objects instead of node data objects. Note that node key objects are the same as node data objects if <u>&lt;o:dynamicTreeStructure&gt;</u>
    tag of this <cite>TreeTable</cite> doesn't contain the <b>nodeKey</b> attribute.</p>

<p>Although the <cite>TreeTable</cite> component can be configured to load with all nodes collapsed, you can specify
    that some of the collapsed nodes are preloaded to the client using the <b>preloadedNodes</b> attribute. This makes
    nodes expand faster. That is, when a collapsed node whose child nodes are preloaded is expanded by the user, these
    nodes will be shown immediately without any server request being sent. The <b>preloadedNodes</b> attribute can be
    specified right on the JSP page or as a value-binding expression that references the <tt>org.openfaces.component.table.PreloadedNodes</tt>
    class. Like the <tt>org.openfaces.component.table.ExpansionState</tt> class, it's just an interface that has
    different implementations. The <b>preloadedNodes</b> attribute can take one of the following values:</p>
<ul>
    <li><i>"none"</i> or an instance of the <tt>org.openfaces.component.table.NoNodesPreloaded</tt> class - No children
        of collapsed nodes will be preloaded. This is a default value.
    </li>
    <li><i>"all"</i> or an instance of the <tt>org.openfaces.component.table.AllNodesPreloaded</tt> class - All children
        of collapsed nodes at all levels will be preloaded. So the entire <cite>TreeTable</cite> component can be
        browsed without any requests to the server.
    </li>
    <li><i>"levelsPreloaded:NUMBER"</i>, where NUMBER is a positive integer number. It indicates the total number of
        node levels, starting from the top-most one, in which the nodes will be preloaded. For example,
        preloadedNodes="levelsPreloaded:2" means that only root nodes and their immediate children are preloaded. So if,
        for example, the <cite>TreeTable</cite> is loaded with all nodes collapsed, the root nodes can be expanded
        without requests to the server, and deeper levels will require a request to the server to load missing nodes. If
        the <b>preloadedNodes</b> attribute is specified as a value-binding expression, it should be bound to an
        instance of the <tt>org.openfaces.component.table.SeveralLevelsPreloaded</tt> class. The constructor of this
        class receives one integer parameter which specifies the number of preloaded node levels as described above.
    </li>
</ul>


<p>There are two ways of sending a request to the server to load missing nodes. This depends on the value of the <b>useAjax</b>
    attribute (see the section <a href="#TreeTable2.x-DynamicDataLoading">Dynamic Data Loading</a> ). By default, it is
    <i>"true"</i>, which means that only nodes that need to be loaded are requested from the server. Otherwise, the
    entire page is reloaded along with expanded nodes.</p>

<h4><a name="TreeTable2.x-KeyboardNavigation"></a>Keyboard Navigation</h4>

<p>The <cite>TreeTable</cite> component provides keyboard support for selecting and expanding/collapsing nodes. When
    single or multiple selection is enabled, a selected node can be changed with the keyboard. This feature is enabled
    by default, and, if necessary, you can disable it by setting the <b>keyboardSupport</b> boolean attribute of the <u>
        &lt;o:singleNodeSelection&gt;</u> or <u>&lt;o:multipleNodeSelection&gt;</u> tags to <i>"false"</i>.</p>

<p>If selection is provided, and therefore, there's nothing to control from the keyboard, the <cite>TreeTable</cite>
    component is not focusable. However, if selection is configured in the <cite>TreeTable</cite> component and keyboard
    support is enabled, the <cite>TreeTable</cite> automatically becomes focusable. So you can either press the Tab key
    or click anywhere inside the <cite>TreeTable</cite> component to focus it.</p>

<p>You can customize the appearance for a focused <cite>TreeTable</cite> component by using the <b>focusedStyle</b> and
    <b>focusedClass</b> attributes.</p>

<p>The following keyboard shortcuts are available for node selection and expansion:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> MS Windows/Linux</th>
            <th class="confluenceTh"> Mac OS</th>
            <th class="confluenceTh"> Action</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Up Arrow</td>
            <td class="confluenceTd"> Up Arrow</td>
            <td class="confluenceTd"> Moves selection one row up from the current one.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Down Arrow</td>
            <td class="confluenceTd"> Down Arrow</td>
            <td class="confluenceTd"> Moves selection one row down from the current one.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Home</td>
            <td class="confluenceTd"> Up-left arrow</td>
            <td class="confluenceTd"> Selects the first currently visible row.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> End</td>
            <td class="confluenceTd"> Down-right arrow</td>
            <td class="confluenceTd"> Selects the last currently visible row.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Shift+Up Arrow, Down Arrow, End, Home</td>
            <td class="confluenceTd"> Shift+Up Arrow, Down Arrow, Up-left arrow, Down-right arrow</td>
            <td class="confluenceTd"> Selects adjacent rows. Note that only contiguous row ranges can be selected with
                the keyboard.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"> Left Arrow/Minus Sign</td>
            <td class="confluenceTd"> Left Arrow</td>
            <td class="confluenceTd"> Collapses a currently selected node.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Right Arrow/Plus Sign</td>
            <td class="confluenceTd"> Right Arrow</td>
            <td class="confluenceTd"> Expands a currently selected node.</td>
        </tr>
        </tbody>
    </table>
</div>

<p>In addition, the user can select non-contiguous row ranges by pressing the Ctrl key and clicking rows with the
    mouse.</p>

<p>Just like for the standard focusable components you can specify the <b>tabindex</b> attribute for the <u>&lt;o:treeTable&gt;</u>
    tag to control the input focus order.</p>

<h4><a name="TreeTable2.x-CustomizingIndividualRowsandCells"></a>Customizing Individual Rows and Cells</h4>

<p>In addition to an ability to customize all rows in the <cite>TreeTable</cite>'s body at the same time, there is an
    ability to customize individual rows and cells based on displayed data or any other condition using the <u>&lt;o:row&gt;</u>
    and <u>&lt;o:cell&gt;</u> tags.</p>

<p>The <u>&lt;o:row&gt;</u> and <u>&lt;o:cell&gt;</u> tags are used to specify content, style or client-side events for
    specific rows and cells, respectively. In addition, you can merge several cells in a row using the <u>
        &lt;o:cell&gt;</u> tag (this feature is also known as a colspan feature).</p>

<p>To customize the individual rows, you should add the <u>&lt;o:row&gt;</u> tag as a child of the <u>&lt;o:treeTable&gt;</u>
    tag. There is a possibility to customize <a href="#TreeTable2.x-ConditionalStyles">styles</a> and <a
            href="#TreeTable2.x-SpecifyingUserEvents">client-side events</a> for the rows that meet the criterion
    specified in the <b>condition</b> attribute of the <u>&lt;o:row&gt;</u> tag. The <b>condition</b> attribute should
    be specified as an expression that uses the <a href="#TreeTable2.x-RequestScopeVariables">request-scope
        variables</a> those refer to the current row. The expression specified in the <b>condition</b> attribute should
    return a boolean value. The default value is <i>true</i>, which means that if the <b>condition</b> attribute is
    omitted then the appropriate attributes and child components of the <u>&lt;o:row&gt;</u> tag will be applied to all
    data rows.</p>

<p>The following example demonstrates making text in all root nodes green:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>
             nodeLevelVar=<span class="code-quote">"level"</span>&gt;
  &lt;o:row condition=<span class="code-quote">"#{level == 0}"</span> style=<span
            class="code-quote">"color:green;"</span>/&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>It is also possible to customize cells and their contents in the appropriate rows. This can be done by placing the
    <u>&lt;o:cell&gt;</u> tags as child tags for the <cite>Row</cite> component as described below.</p>

<p><a name="TreeTable2.x-Cells"></a><br>
    The individual cells can be customized by adding the <u>&lt;o:cell&gt;</u> tags as children of the <u>
        &lt;o:row&gt;</u> tag. There are two ways of specifying <u>&lt;o:cell&gt;</u> tags within a row, which differs
    in a way how cell customizations are applied to columns within a row. The first one is creating a list of so called
    free cells (<u>&lt;o:cell&gt;</u> tags without <b>columnIds</b> or <b>condition</b> attributes), which results in
    customizing cells one-by-one starting from the first column. The second one is explicitly binding cells to some
    specific columns within the row using the <b>columnIds</b> or <b>condition</b> attributes of <u>&lt;o:cell&gt;</u>
    tags. The first approach (with a list of free cells) is most appropriate if you'd like to override declarations for
    all cells in a row, and the second one is good if you need to customize just one or a few cells, and retain the rest
    of the row's cells intact.</p>

<p>Regardless of the way that <u>&lt;o:cell&gt;</u> tags are bound to columns within a row, each <u>&lt;o:cell&gt;</u>
    tag has the following possibilities for cell customization. The <b>style</b> and <b>styleClass</b> attributes can be
    used to customize a style for the appropriate cells (see <a href="#TreeTable2.x-ConditionalStyles">Conditional
        Styles</a> section). There are also attributes for customizing cell's client-side events (see <a
            href="#TreeTable2.x-SpecifyingUserEvents">Specifying User Events</a> section). The <u>&lt;o:cell&gt;</u>
    tags may have no content if you just need to customize cell's styles or events. But it is also possible to customize
    cell's contents that should be displayed instead of the default cell contents. This can be done by placing child
    components inside of <u>&lt;o:cell&gt;</u> tag. These components just like ordinary components inside of <u>&lt;o:column&gt;</u>
    tags can use the request-scope variables referring to the current row.</p>

<p>You can specify one or more of free cells, up to the number of columns declared in the table. Free cells are applied
    to the appropriate columns in the order that columns are declared on the page. The example below shows customizing
    the first two cells of each row that don't have children.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>
             nodeHasChildrenVar=<span class="code-quote">"nodeHasChildren"</span>&gt;
  &lt;o:row condition=<span class="code-quote">"#{nodeHasChildren == <span class="code-keyword">false</span>}"</span>&gt;
    &lt;o:cell style=<span class="code-quote">"color:gray;"</span>/&gt;
    &lt;o:cell style=<span class="code-quote">"color:silver;"</span>/&gt;
  &lt;/o:row&gt;
  ...
  &lt;o:column&gt;...&lt;/o:column&gt;
  &lt;o:column&gt;...&lt;/o:column&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>In addition, or as an alternative to specifying free cells, you can also specify any number of explicitly-bound
    cells. You can either use <b>columnIds</b> attribute, or <b>condition</b> attribute in <u>&lt;o:cell&gt;</u> tags to
    specify explicitly-bound cells. Note that unlike using free cells, using these attributes you can optionally make a
    single <u>&lt;o:cell&gt;</u> declaration to be applied to more than one column in the same row.</p>

<p>If you need to assign the <cite>Cell</cite> component to some specific column(s) you can do so by declaring the <b>columnIds</b>
    attribute of the <u>&lt;o:cell&gt;</u> tag. This attribute allows specifying identifiers of the columns in which the
    cells are to be customized. The column identifiers should be separated by a comma. You can also specify the <b>columnIds</b>
    attribute as a value-binding expression. In this case, you should bind this attribute to an array or a collection of
    <tt>java.lang.String</tt> class instances.</p>

<p>The following example demonstrates the <cite>Cell</cite> components assigned to the columns by identifiers:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>
             nodeLevelVar=<span class="code-quote">"nodeLevel"</span>&gt;
  &lt;o:row condition=<span class="code-quote">"#{nodeLevel &gt; 0}"</span>&gt;
    &lt;o:cell columnIds=<span class="code-quote">"subjectColumn, fromColumn"</span> style=<span class="code-quote">"text-align:left; color:green;"</span>/&gt;
  &lt;/o:row&gt;
  ...
  &lt;o:column id=<span class="code-quote">"subjectColumn"</span>&gt;...&lt;/o:column&gt;
  ...
  &lt;o:column id=<span class="code-quote">"fromColumn"</span>&gt;...&lt;/o:column&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>Another possibility to specify explicitly-bound cells is specifying a condition that defines columns in which the
    cells are to be customized. To do so you should use the <b>condition</b> attribute. This attribute should be
    specified as a value-binding expression that returns a boolean value based on the request-scope variables referring
    to the current cell. Returning true means that the <u>&lt;o:cell&gt;</u> tag will be applicable to a cell determined
    by the given set of request-scope variables.</p>

<p>Here is an example of assigning the cells to the columns using condition:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>
             nodeLevelVar=<span class="code-quote">"nodeLevel"</span>&gt;
  &lt;o:row condition=<span class="code-quote">"#{nodeLevel &gt; 0}"</span>&gt;
     &lt;o:cell column=<span class="code-quote">"condition:#{columnIndex == 0}"</span> style=<span class="code-quote">"text-align:left; color:green;"</span>/&gt;
  &lt;/o:row&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    Please note that the <b>columnIds</b> and <b>condition</b> attributes are mutually exclusive.
</blockquote>
<p>It is also possible to specify both free cells and explicitly-bound cells inside of the same <u>&lt;o:row&gt;</u>
    tag. Just place free cells first, and explicitly-bound ones afterwards. If several <u>&lt;o:cell&gt;</u>
    declarations will be applicable to the same displayed cell then the styles and events from all applicable cell
    declarations will be applied to the same displayed cell.</p>

<p>You can mix the <u>&lt;o:cell&gt;</u> tags with the <b>columnIds</b> or <b>condition</b> attributes and without these
    attributes specified within one row. In this case the cells without the <b>columnIds</b> or <b>condition</b>
    attributes are applied first regardless of the order of the tag declaration.</p>

<h5><a name="TreeTable2.x-SupportforMergingRowCells"></a>Support for Merging Row Cells</h5>

<p>The OpenFaces <cite>TreeTable</cite> also provides an ability to merge several cells inside of a single row. To merge
    several cells within one row, you should specify the <b>span</b> attribute of the <u>&lt;o:cell&gt;</u> tag. The <b>span</b>
    is an integer attribute that is set to <i>1</i> by default. This attribute defines a number of cells to the right of
    this cell (including this cell itself) that should be merged with this cell, so a value of <i>1</i> means that no
    cells are "attached" to this one.</p>

<p>Note that the <b>span</b> attribute is just an additional possibility of the <u>&lt;o:cell&gt;</u> tag, and it can be
    used in combination with all other customization possibilities provied by this tag.</p>

<p>Below is an example with a table consisting of three columns. The cells in the second row are merged across all three
    columns and contain the custom content text displayed using the <u>&lt;h:outputText&gt;</u> component:</p>

<p>Below is an example with a TreeTable consisting of six columns. The cells in the root nodes are merged across all six
    columns:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>
             nodeLevelVar=<span class="code-quote">"nodeLevel"</span>&gt;
  &lt;o:row condition=<span class="code-quote">"#{nodeLevel == 0}"</span>&gt;
     &lt;o:cell span=<span class="code-quote">"6"</span>/&gt;
  &lt;/o:row&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>Please note that when the cells are merged, the content, styles and events from the first of the merged cells are
    used. Content, styles and events from the other merged cells are ignored.</p>

<h4><a name="TreeTable2.x-CustomizingStyles"></a>Customizing Styles</h4>


<h5><a name="TreeTable2.x-SectionStyles"></a>Section Styles</h5>

<p>By default, the <cite>TreeTable</cite> component uses a default style. To turn it off, set the
    <b>applyDefaultStyle</b> boolean attribute of the <u>&lt;o:treeTable&gt;</u> tag to <i>"false"</i>.</p>

<p>Like the <u>&lt;o:dataTable&gt;</u> tag and HTML <u>&lt;table&gt;</u> tag, the <u>&lt;o:treeTable&gt;</u> tag
    supports the <b>align</b>, <b>bgcolor</b>, <b>dir</b>, <b>rules</b>, <b>width</b>, <b>border</b>, <b>cellspacing</b>,
    and <b>cellpadding</b> attributes. Also, the <u>&lt;o:column&gt;</u>, <u>&lt;o:selectionColumn&gt;</u> and <u>&lt;o:treeColumn&gt;</u>
    tags have the <b>width</b>, <b>align</b> and <b>valign</b> attributes that are rendered onto the <u>&lt;col&gt;</u>
    tag of the respective column.</p>

<p>The <cite>TreeTable</cite> component provides a number of style attributes for customizing its header, body, and
    footer sections.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>     Part of TreeTable      </pre></th>
            <th class="confluenceTh"> <pre>   Style attributes    </pre></th>
            <th class="confluenceTh"> <pre>   Class attributes    </pre></th>
            <th class="confluenceTh"> <pre>    Example legend    </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire component</td>
            <td class="confluenceTd"><b>style</b></td>
            <td class="confluenceTd"><b>styleClass</b></td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire component in the rollover state</td>
            <td class="confluenceTd"><b>rolloverStyle</b></td>
            <td class="confluenceTd"><b>rolloverClass</b></td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"> TreeTable header</td>
            <td class="confluenceTd"><b>headerSectionStyle</b></td>
            <td class="confluenceTd"><b>headerSectionClass</b></td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/table-1-headerSectionStyle.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> TreeTable body</td>
            <td class="confluenceTd"><b>bodySectionStyle</b></td>
            <td class="confluenceTd"><b>bodySectionClass</b></td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/table-1-bodySectionStyle.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> TreeTable footer</td>
            <td class="confluenceTd"><b>footerSectionStyle</b></td>
            <td class="confluenceTd"><b>footerSectionClass</b></td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/table-1-footerSectionStyle.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        </tbody>
    </table>
</div>

<p>Note that the text-related part of the <b>style</b> and <b>styleClass</b> attributes (font, color, text-alignment,
    etc.) will not be applied correctly to all parts of the <cite>TreeTable</cite> component. To specify text styles,
    use the <b>textStyle</b> and <b>textClass</b> attributes instead of <b>style</b> and <b>styleClass</b>.</p>

<h5><a name="TreeTable2.x-RowStyles"></a>Row Styles</h5>

<p>The <cite>TreeTable</cite> component allows you to define styles for the rows that span the header and footer of the
    component or its individual columns. All row style-related attributes of the <u>&lt;o:treeTable&gt;</u> tag are
    listed in the table below:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>        Types of rows        </pre></th>
            <th class="confluenceTh"> <pre>   Style attributes    </pre></th>
            <th class="confluenceTh"> <pre>   Class attributes    </pre></th>
            <th class="confluenceTh"> <pre>     Example legend      </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"> Table header row</td>
            <td class="confluenceTd"><b>commonHeaderRowStyle</b></td>
            <td class="confluenceTd"><b>commonHeaderRowClass</b></td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/table-2-row-1-commonHeaderRowStyle.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column header row</td>
            <td class="confluenceTd"><b>headerRowStyle</b></td>
            <td class="confluenceTd"><b>headerRowClass</b></td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/table-2-row-2-headerRowStyle.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Sub-header row</td>
            <td class="confluenceTd"><b>subHeaderRowStyle</b></td>
            <td class="confluenceTd"><b>subHeaderRowClass</b></td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/table-2-row-3-filterRowStyle.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Body rows</td>
            <td class="confluenceTd"><b>bodyRowStyle</b></td>
            <td class="confluenceTd"><b>bodyRowClass</b></td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Body odd rows (if different from the body row style)</td>
            <td class="confluenceTd"><b>bodyOddRowStyle</b></td>
            <td class="confluenceTd"><b>bodyOddRowClass</b></td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Body rows in the rollover state</td>
            <td class="confluenceTd"><b>rolloverRowStyle</b></td>
            <td class="confluenceTd"><b>rolloverRowClass</b></td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column footer row</td>
            <td class="confluenceTd"><b>footerRowStyle</b></td>
            <td class="confluenceTd"><b>footerRowClass</b></td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/table-2-row-7-footerRowStyle.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Table footer row</td>
            <td class="confluenceTd"><b>commonFooterRowStyle</b></td>
            <td class="confluenceTd"><b>commonFooterRowClass</b></td>
            <td class="confluenceTd"><span class="image-wrap" style=""><img
                    src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/table-2-row-8-commonFooterRowStyle.gif"
                    style="border: 0px solid black"></span></td>
        </tr>
        </tbody>
    </table>
</div>


<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">

    NOTE that although row style attribute declarations, and other <cite>TreeTable</cite> styling
    attributes, specify the way that appropriate parts of <cite>TreeTable</cite> component will look from
    the user's standpoint, the developers shouldn't rely on how the appropriate CSS classes are applied to
    the HTML tags generated by the <cite>TreeTable</cite> component, unless this is mentioned in
    documentation explicitly.

    <p>In particular you cannot rely on the fact that CSS classes specified with <b>bodyRowClass</b>
        attribute are applied to the <tt>&lt;tr&gt;</tt> tags of the generated HTML code, as they can for
        example be applied to the appropriate <tt>&lt;td&gt;</tt> tags, to make style declarations look as
        uniform as possible across different browsers, different rendering modes, etc.</p></blockquote>

<h5><a name="TreeTable2.x-StylesExample"></a>Styles Example</h5>

<p>The following example shows the styles applied to the sections of the <cite>TreeTable</cite> component and rows that
    span the column headers and footers:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable id=<span class="code-quote">"treeTable"</span> <span
        class="code-keyword">var</span>=<span class="code-quote">"message"</span>
             expansionState=<span class="code-quote">"#{TreeTableBean.forumTreeTableExpansionState}"</span>
             nodeLevelVar=<span class="code-quote">"level"</span> width=<span class="code-quote">"40%"</span>
             headerSectionStyle=<span class="code-quote">"font-size:13pt; color:#2e343d;"</span>
             bodySectionStyle=<span class="code-quote">"background-color:#fef9ee; color:#106574"</span>
             footerSectionStyle=<span class="code-quote">"font-size:13pt; color:#223957"</span>
             headerRowStyle=<span class="code-quote">"background-color:#e1caa2"</span>
             footerRowStyle=<span class="code-quote">"background-color:#aabede"</span>
             commonHeaderRowStyle=<span class="code-quote">"background-color:#aec2c5"</span>
             commonFooterRowStyle=<span class="code-quote">"background-color:#769ecb"</span>
             subHeaderRowStyle=<span class="code-quote">"background-color:#faefd2"</span>&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>And here is the result:</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/3-treeTableStyles_XP.gif"
        style="border: 0px solid black"></span></p>

<h5><a name="TreeTable2.x-ColumnStyles"></a>Column Styles</h5>

<p>A style can also be defined for a specific column of the <cite>TreeTable</cite> component. The style attributes
    listed below can be applied to all supported column tags:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Part of the column</th>
            <th class="confluenceTh"> Style attributes</th>
            <th class="confluenceTh"> Class attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire column</td>
            <td class="confluenceTd"><b>style</b></td>
            <td class="confluenceTd"><b>styleClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column header</td>
            <td class="confluenceTd"><b>headerStyle</b></td>
            <td class="confluenceTd"><b>headerClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column filter cell</td>
            <td class="confluenceTd"><b>filterCellStyle</b></td>
            <td class="confluenceTd"><b>filterCellClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column body</td>
            <td class="confluenceTd"><b>bodyStyle</b></td>
            <td class="confluenceTd"><b>bodyClass</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column footer</td>
            <td class="confluenceTd"><b>footerStyle</b></td>
            <td class="confluenceTd"><b>footerClass</b></td>
        </tr>
        </tbody>
    </table>
</div>

<p>The appearance of rows in the body section of the <cite>TreeTable</cite> component can be customized with the <b>bodyRowStyle</b>
    and <b>bodyRowClass</b> attributes of the <u>&lt;o:treeTable&gt;</u> tag. Additionally, you can use the <b>bodyOddRowStyle</b>
    and <b>bodyOddRowClass</b> attributes to define a style for odd rows. Creating alternate styles brings contrast
    between adjacent rows.</p>

<p>The <u>&lt;o:columns&gt;</u> tag also supports all above mentioned attributes. These attributes can be specified as
    value-binding expressions that use a column data variable specified in the <b>var</b> attribute of the <u>&lt;o:columns&gt;</u>
    tag.</p>

<p>In addition, all of the above attributes, except <b>filterCellStyle</b> and <b>filterCellClass</b> can be specified
    for the <u>&lt;o:columnGroup&gt;</u> tag. Header and footer style attributes are applied to the group's header and
    footer cells respectively, and general column style and column body styles are applied to the respective parts of
    each column inside of the group.</p>

<h5><a name="TreeTable2.x-OtherStyles"></a>Other Styles</h5>

<p>The <cite>TreeTable</cite> component supports styles related to the sorting and filtering features. They are
    described in the sections <a href="#TreeTable2.x-SortingRelatedStyles">Sorting</a> and <a
            href="#TreeTable2.x-FilteringRelatedStyles">Filtering</a>. Additional styles are provided for the cell
    containing an expansion toggle button (see the <a href="#TreeTable2.x-treeColumnToggleStyles">toggle styles</a>) and
    for the message displayed for empty data (see the section <a href="#TreeTable2.x-EmptyDataMessage">Empty Data
        Message</a>).</p>

<h5><a name="TreeTable2.x-GridlineStyles"></a>Gridline Styles</h5>

<p>You can specify styles for any type of separator lines within the <cite>TreeTable</cite> component. Each of them has
    its own attribute which should be used within the <u>&lt;o:treeTable&gt;</u> tag.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Type of separators</th>
            <th class="confluenceTh"> <pre>      Attribute      </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"> Horizontal lines between body rows</td>
            <td class="confluenceTd"><b>horizontalGridLines</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Vertical lines between columns in the body area</td>
            <td class="confluenceTd"><b>verticalGridLines</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Table header bottom line</td>
            <td class="confluenceTd"><b>commonHeaderSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Table footer upper line</td>
            <td class="confluenceTd"><b>commonFooterSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Header bottom line</td>
            <td class="confluenceTd"><b>headerHorizSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> A line that separates the column headers row and the sub-header row</td>
            <td class="confluenceTd"><b>subHeaderRowSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Footer upper line</td>
            <td class="confluenceTd"><b>footerHorizSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Vertical lines between column headers</td>
            <td class="confluenceTd"><b>headerVertSeparator</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Vertical lines between column footers</td>
            <td class="confluenceTd"><b>footerVertSeparator</b></td>
        </tr>
        </tbody>
    </table>
</div>

<p>NOTE: You should specify all separator style attributes in the same way as the CSS border property but without the
    prefix <i>"border:"</i>.</p>

<p>Note that if the <cite>TreeTable</cite> component has any gridlines or separators specified, the <b>border</b>, <b>rules</b>,
    and <b>cellSpacing</b> attributes of the <u>&lt;o:treeTable&gt;</u> tag take no effect.</p>

<p>The following example shows customized gridlines and separators in the <cite>TreeTable</cite> component:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"message"</span>
             horizontalGridLines=<span class="code-quote">"1px dotted gray"</span>
             verticalGridLines=<span class="code-quote">"1px dotted gray"</span>
             commonHeaderSeparator=<span class="code-quote">"3px solid gray"</span>
             commonFooterSeparator=<span class="code-quote">"3px solid gray"</span>
             headerHorizSeparator=<span class="code-quote">"2px solid gray"</span>
             subHeaderRowSeparator=<span class="code-quote">"1px dotted black"</span>
             footerHorizSeparator=<span class="code-quote">"2px solid gray"</span>
             headerVertSeparator=<span class="code-quote">"1px solid gray"</span>
             footerVertSeparator=<span class="code-quote">"1px solid gray"</span>&gt;
  &lt;o:singleNodeSelection/&gt;
  &lt;o:dynamicTreeStructure nodeChildren=<span class="code-quote">"#{Message.nodeChildren}"</span>/&gt;
  &lt;o:treeColumn&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Subject"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{message.subject}"</span>/&gt;
  &lt;/o:treeColumn&gt;
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>And here is the result:</p>

<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/treeTable/4-treeTableSeparators_XP.gif"
        style="border: 0px solid black"></span></p>

<h5><a name="TreeTable2.x-ColumnGroupSeparators"></a>Column Group Separators</h5>

<p>The previous section describes the way that gridlines can be customized in a table without grouped columns, though
    there are some additional customization possibilities when a table contains column groups:</p>
<ul class="alternate" type="square">
    <li>Specifying different styles for separators between ordinary columns and column groups. This can be done by
        specifying a list of comma-separated gridline styles in the <b>verticalGridLines</b>, <b>headerVertSeparator</b>
        and <b>footerVertSeparator</b> attributes, for example as follows: <i>"1px solid silver, 2px solid silver"</i>.
        This will make the first style in the list to be used for ordinary column separators, and the second style in
        the list to be used for column group separators. Actually, the list of styles is not restricted to two items –
        you can specify any number of styles in this attribute, which can be required in case of deeper column
        hierarchies when there are groups that contain other column groups. The default value for the <b>verticalGridLines</b>
        attribute is <i>"none, 1px solid #e0e0e0"</i>, which means that there are no separators between the ordinary
        columns, and there are light-grey separators between column groups.
    </li>
    <li>Customizing horizontal separators between multiple header and footer rows that are created as a result of
        displaying several levels of columns and column groups. Similarly to customizing the vertical grid lines, this
        can be done by specifying one or more gridline styles in the <b>multiHeaderSeparator</b> and <b>multiFooterSeparator</b>
        attributes. The default value for these attributes is <i>"none, 1px solid #a0a0a0"</i>, which means that there
        is no horizontal separator betwen first-level column group header and headers of its sub-columns, but if there
        is a more deep hierarchy of column groups then headers of the higher-level group headers will be separated with
        a gray line.
    </li>
</ul>


<h5><a name="TreeTable2.x-ConditionalStyles"></a>Conditional Styles</h5>

<p>While all of the styles described above are applied to appropriate areas of the <cite>TreeTable</cite> component
    regardless of the data displayed in them, there is an ability to customize a style for individual rows or cells
    based on displayed data or any other condition using <b>style</b> and <b>styleClass</b> attributes of the <u>&lt;o:row&gt;</u>
    and <u>&lt;o:cell&gt;</u> tags, respectively. Specifying conditional styles are only a part of capabilities provided
    by these tags.</p>

<p>Here's an example of applying style to some individual rows and cells.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable <span class="code-keyword">var</span>=<span class="code-quote">"item"</span> nodeLevelVar=<span
        class="code-quote">"level"</span> columnIndexVar=<span class="code-quote">"colIndex"</span> ...&gt;
  &lt;o:row condition=<span class="code-quote">"#{item.important}"</span> style=<span class="code-quote">"font-weight: bold"</span>/&gt;
  &lt;o:row&gt;
    &lt;o:cell columnIds=<span class="code-quote">"itemColor"</span> style=<span class="code-quote">"color: #{item.color}"</span>/&gt;
  &lt;o:row&gt;
  &lt;o:row condition=<span class="code-quote">"#{level==1}"</span>&gt;
    &lt;o:cell condition=<span class="code-quote">"#{colIndex==2}"</span> styleClass=<span
            class="code-quote">"cell5x2"</span>/&gt;
  &lt;o:row&gt;

  &lt;o:column id=<span class="code-quote">"itemColor"</span>&gt;...&lt;/o:column&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>
<p>Note that <u>&lt;o:cell&gt;</u> tags should be nested within the <u>&lt;o:row&gt;</u> tags. The three <u>&lt;o:row&gt;</u>
    declarations in this example introduce three rules for styling individual rows:</p>
<ul class="alternate" type="square">
    <li>the first one emphasizes items having their "important" attribute equal to true with a bold text</li>
    <li>the second declaration is applicable for all rows (there's no condition for that tag), and it specifies an
        individual color for all cells in the "itemColor" column, based on the value stored in each respective item.
    </li>
    <li>the third declaration combines specifying condition for <u>&lt;o:row&gt;</u> and <u>&lt;o:cell&gt;</u> tags,
        which results in applying the specifying CSS class to the cells that meet both conditions.
    </li>
</ul>


<p>Note that there are more scenarios of using the <u>&lt;o:row&gt;</u> and <u>&lt;o:cell&gt;</u> tags, for example it's
    possible to customize several cells within a single <u>&lt;o:row&gt;</u> declaration or customize cell content and
    events in addition to styling them. Refer to the <a href="#TreeTable2.x-CustomizingIndividualRowsandCells">Customizing
        Individual Rows and Cells</a> section for the full information.</p>

<h5><a name="TreeTable2.x-StyleHierarchy"></a>Style Hierarchy</h5>

<p>Because of the variety of ways to style different parts of the <cite>TreeTable</cite> component, some style
    definitions may overlap. To avoid a style conflict, please keep in mind that cell styles have the highest priority,
    followed by row styles, column styles, section styles, and finally <cite>TreeTable</cite> styles having the lowest
    priority.</p>

<p>Since there are several styling attributes for most of the mentioned groups (row styles, column styles, etc.), each
    group defines its own list of in-group priorities (listed from higher to lower below):</p>
<ul class="alternate" type="square">
    <li>Row styles: style for selection, rolloverRowStyle, conditional row styles, bodyOddRowStyle, bodyRowStyle</li>
    <li>Column styles: headerStyle/bodyStyle/footerStyle, style</li>
    <li>TreeTable styles: focusedStyle, rolloverStyle, style</li>
</ul>


<p>Note that these in-group priorities are only applicable when styles are specified with *Style tags. Specifying the
    in-group priorities using the *Class tags are subject to <a
            href="http://www.w3.org/TR/REC-CSS2/cascade.html#cascade" class="external-link" rel="nofollow">the standard
        CSS cascading rules</a>, which means that the order of CSS declarations is taken into account. The CSS classes
    declared later on a page take precedence over the ones declared earlier. This can be important for conflicting style
    declarations. For example let's consider a TreeTable whose bodyRowClass attribute and the styleClass attribute in
    the &lt;o:singleNodeSelection&gt; tag both have different "background-color" declarations in the respective classes.
    In order for selection to be visible in this case, the body row class declaration should go before the selection
    class declaration.</p>

<h4><a name="TreeTable2.x-SpecifyingUserEvents"></a>Specifying User Events</h4>

<p>The <cite>TreeTable</cite> component supports a set of standard client-side events. You can specify them by using the
    following attributes of the <u>&lt;o:treeTable&gt;</u> tag: <b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>,
    <b>onmouseover</b>, <b>onmousemove</b>, <b>onmouseout</b>, <b>onmouseup</b>, <b>onfocus</b>, <b>onblur</b>, <b>onkeydown</b>,
    <b>onkeyup</b>, <b>onkeypress</b>.</p>

<p>In addition, you can specify client-side events for any type of a <cite>TreeTable</cite> column or for a group of
    columns. All event-related attributes are listed below:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>  Part of column  </pre></th>
            <th class="confluenceTh"> Attributes</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Entire column</td>
            <td class="confluenceTd"><b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmousemove</b>,
                <b>onmouseout</b>, <b>onmouseup</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column header</td>
            <td class="confluenceTd"><b>headerOnclick</b>, <b>headerOndblclick</b>, <b>headerOnmousedown</b>, <b>headerOnmouseover</b>,
                <b>headerOnmousemove</b>, <b>headerOnmouseout</b>, <b>headerOnmouseup</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column body</td>
            <td class="confluenceTd"><b>bodyOnclick</b>, <b>bodyOndblclick</b>, <b>bodyOnmousedown</b>, <b>bodyOnmouseover</b>,
                <b>bodyOnmousemove</b>, <b>bodyOnmouseout</b>, <b>bodyOnmouseup</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Column footer</td>
            <td class="confluenceTd"><b>footerOnclick</b>, <b>footerOndblclick</b>, <b>footerOnmousedown</b>, <b>footerOnmouseover</b>,
                <b>footerOnmousemove</b>, <b>footerOnmouseout</b>, <b>footerOnmouseup</b></td>
        </tr>
        </tbody>
    </table>
</div>

<p>In case of column groups, the events declared for the group are applied to each column in the group, except the
    header and footer events those are applied to the group's header and footer cells respectively.</p>

<p>The <u>&lt;o:columns&gt;</u> tag also supports all above mentioned attributes. These attributes can be specified as
    value-binding expressions that use a column data variable specified in the <b>var</b> attribute of the <u>&lt;o:columns&gt;</u>
    tag.</p>

<p>The <u>&lt;o:singleNodeSelection&gt;</u> and <u>&lt;o:multipleNodeSelection&gt;</u> tags provide the <b>onchange</b>
    event. You can specify it by using the <b>onchange</b> attribute.</p>

<p>You can specify client-side events for the particular row or cell using the following attributes of the <u>&lt;o:row&gt;</u>
    and <u>&lt;o:cell&gt;</u> tags: <b>onclick</b>, <b>ondblclick</b>, <b>onmousedown</b>, <b>onmouseover</b>, <b>onmousemove</b>,
    <b>onmouseout</b>, <b>onmouseup</b>, <b>onkeydown</b>, <b>onkeyup</b>, <b>onkeypress</b>. When specify row or
    cell-specific client-side events, you can use request-scope variables of the <cite>TreeTable</cite> component (see
    the description of <b>var</b>, <b>nodePathVar</b>, <b>nodeLevelVar</b>, <b>nodeHasChildrenVar</b>,
    <b>columnIndexVar</b> and <b>columnIdVar</b> attributes in the section <a
            href="#TreeTable2.x-RequestScopeVariables">Request-Scope Variables</a>).</p>

<h4><a name="TreeTable2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>The <cite>TreeTable</cite> component has the following public client-side API methods:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>            Method            </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>clearSelection()</tt></td>
            <td class="confluenceTd"> Clears selection in a <cite>TreeTable</cite> on which this method is invoked. This
                method works with any selection mode.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>isSelectionEmpty()</tt></td>
            <td class="confluenceTd"> Returns <i>"true"</i> if the <cite>TreeTable</cite> component has any selected
                nodes. This method works for any selection mode.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getSelectedNodeCount()</tt></td>
            <td class="confluenceTd"> Returns the number of selected nodes, or <i>0</i> if no nodes are selected. This
                method works for any selection mode (single or multiple).
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getSelectedNodeKey()</tt></td>
            <td class="confluenceTd"> Returns a node key of the current selected node, or <i>null</i> if there is no
                selected node. The <cite>TreeTable</cite> must be in single selection mode.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setSelectedNodeKey(nodeKey)</tt></td>
            <td class="confluenceTd"> Selects a node with the node key specified in the <b>nodeKey</b> parameter. The
                <cite>TreeTable</cite> must be in single selection mode.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getSelectedNodeKeys()</tt></td>
            <td class="confluenceTd"> Returns an array of node key values of the current selected nodes. The <cite>TreeTable</cite>
                must be in multiple selection mode.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>setSelectedNodeKeys(nodeKeys)</tt></td>
            <td class="confluenceTd"> Selects nodes with node key values that are passed in the <b>nodeKeys</b> array.
                The <cite>TreeTable</cite> must be in multiple selection mode.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>getCurrentColumn()</tt></td>
            <td class="confluenceTd"> Returns the object identifying the column for which the column context menu is
                currently being shown (see the <a href="#TreeTable2.x-DisplayingColumnMenus">Displaying Column Menus</a>
                section). This object currently has only one field named <tt>index</tt>, which is a zero-based index of
                the column in a list of currently-rendered columns.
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


<h5><a name="TreeTable2.x-ClientSideNodeKeys"></a>Client-Side Node Keys</h5>

<p>As you can see in the section above, there are several client-side API methods which receive or return node key
    values. These are the client-side node key values that allow to uniquely identify nodes, and they are calculated for
    each node by converting the respective server-side node key values to string by invoking their <tt>toString()</tt>
    method. See the <a href="#TreeTable2.x-ModelNodeObjectsRequirements">Model Node Objects Requirements</a> section to
    see how server-side row keys should be specified. Note that if server-side node keys are not specified explicitly,
    then node data objects are assumed to be the node key objects, and their string representations as calculated the
    <tt>toString()</tt> method will serve as client-side node keys.</p>

<h4><a name="TreeTable2.x-SpecialCases"></a>Special Cases</h4>

<h5><a name="TreeTable2.x-AbsoluteorRelativePositionedContentWithQuirksMode"></a>Absolute or Relative Positioned Content
    With Quirks Mode</h5>

<p>There's an Internet Explorer issue where the elements displayed with absolute or relative position displayed in table
    rows remain visible when the rows themselves are hidden, which can manifest itself as a "garbage" remaining on the
    screen when you collapse TreeTable nodes. This problem is applicable only for pages displayed with the <a
            href="http://en.wikipedia.org/wiki/Quirks_mode" class="external-link" rel="nofollow">quirks rendering
        mode</a> (and not a strict or transitional rendering mode), and there's the following rule for solving this.</p>

<p>If your pages are designed for the quirks rendering mode and there are any elements with <tt>position: absolute</tt>
    or <tt>position: relative</tt> declarations in the TreeTable's cells, you should apply the
    <i>ieNonStaticPositionFix</i> CSS class to such elements to solve this issue. Here's a simple example.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:treeTable ...&gt;
  &lt;o:column&gt;
    &lt;h:graphicImage style=<span class="code-quote">"display: relative"</span> styleClass=<span class="code-quote">"ieNonStaticPositionFix"</span> .../&gt;
  &lt;o:column&gt;
  ...
&lt;/o:treeTable&gt;
</pre>
    </div>
</div>

<h4><a name="TreeTable2.x-Limitations"></a>Limitations</h4>

<ul class="alternate" type="square">
    <li>The <cite>TreeTable</cite> component cannot be used inside <cite>DataTable</cite>, <cite>TreeTable</cite> or any
        other JSF components that replicate their child components during rendering.
    </li>
    <li>Dynamic columns cannot have filters.</li>
    <li>OpenFaces components and components that extend UIInput and UICommand cannot be used in the <u>
        &lt;o:cell&gt;</u> tag if this cell is rendered several columns per row.
    </li>
    <li>Resources from the <u>&lt;f:loadBundle&gt;</u> tag cannot be used inside Ajax-enabled components. Though this
        can easily be solved by using the <u>&lt;o:loadBundle&gt;</u> component. See the <a
                href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/LoadBundle+2.x" title="LoadBundle 2.x">LoadBundle</a> documentation.
    </li>
    <li>Component binding of&nbsp;<cite>TreeTable</cite><cite>&nbsp;and&nbsp;</cite><cite>Column&nbsp;</cite><cite>components
        cannot be used for session-scope bean</cite></li>
</ul>
</div>