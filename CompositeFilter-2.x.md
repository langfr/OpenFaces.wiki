<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#CompositeFilter2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#CompositeFilter2.x-BasicConfiguration">Basic Configuration</a></li>
        <ul>
            <li><a href="#CompositeFilter2.x-CustomizingFilterType">Customizing Filter Type</a></li>
            <li><a href="#CompositeFilter2.x-CustomizingEditors">Customizing Editors</a></li>
        </ul>
        <li><a href="#CompositeFilter2.x-ProcessingFilterCriteria">Processing Filter Criteria</a></li>
        <li><a href="#CompositeFilter2.x-AttachingtoDataTable%2FTreeTableComponents">Attaching to DataTable/TreeTable
            Components</a></li>
        <li><a href="#CompositeFilter2.x-i18nSupport">i18n Support</a></li>
        <li><a href="#CompositeFilter2.x-ClientSideAPI">Client-Side API</a></li>
    </ul>
</div>
<p>TOCEND</p>

<p>The <b><cite>CompositeFilter</cite></b> component allows user to build complex filter criteria with
    various filter conditions. It provides its own criteria API that can be easily adapted for different
    use-cases. There are two ready-to-use solutions for in memory filtering over collections and building
    Hibernate criteria. Also, <b><cite>CompositeFilter</cite></b> can be integrated with
    <b><cite>DataTable</cite></b> and <b><cite>TreeTable</cite></b> components and serve as an external
    filter in addition to column filtering options.</p>
<p><span class="image-wrap" style=""><img
        src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/compositefilter.png"
        style="border: 0px solid black"></span><br>
    <a href="http://www.openfaces.org/demo/compositefilter/CompositeFilter.jsf">Online
        Demo</a></p>

<h4><a name="CompositeFilter2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#CompositeFilter2.x-CustomizingFilterType">Type-specific editors</a></li>
    <li><a href="#CompositeFilter2.x-ProcessingFilterCriteria">In-memory collections filtering</a></li>
    <li><a href="#CompositeFilter2.x-ProcessingFilterCriteria">Hibernate Criteria builder</a></li>
    <li><a href="#CompositeFilter2.x-AttachingtoDataTable%2FTreeTableComponents">DataTable and TreeTable integration</a>
    </li>
    <li><a href="#CompositeFilter2.x-i18nSupport">i18n support</a></li>
</ul>


<h4><a name="CompositeFilter2.x-BasicConfiguration"></a>Basic Configuration</h4>
<p>The <b><cite>CompositeFilter</cite></b> component can be defined using the <u>&lt;o:compositeFilter&gt;</u> tag with
    a set of <u>&lt;o:filterProperty&gt;</u> tags inside. Each <u>&lt;o:filterProperty&gt;</u> tag defines one property
    that will be available to the user when building filter criteria. Here's a simple example:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:compositeFilter id=<span class="code-quote">"filter"</span> value=<span class="code-quote">"#{CompositeFilterBean.criteria}"</span>&gt;
    &lt;o:filterProperty value=<span class="code-quote">"Artist"</span> name=<span class="code-quote">"artist"</span>/&gt;
    &lt;o:filterProperty value=<span class="code-quote">"Album"</span> name=<span class="code-quote">"album"</span>/&gt;
    &lt;o:filterProperty value=<span class="code-quote">"Kind"</span> name=<span class="code-quote">"kind"</span>/&gt;
&lt;/o:compositeFilter&gt;
</pre>
    </div>
</div>
<p>The <b>value</b> attribute of <u>&lt;o:filterProperty&gt;</u> defines property title as it will be represented in
    property selector. The <b>name</b> attribute is used to specify property name and corresponds to name of the field
    in the data class or column name in the database.</p>

<h5><a name="CompositeFilter2.x-CustomizingFilterType"></a>Customizing Filter Type</h5>

<p>The <b><cite>CompositeFilter</cite></b> component supports different types of filter properties. The <b>type</b>
    attribute of <u>&lt;o:filterProperty&gt;</u> tag defines which of the predefined filter types should be used. It can
    take the following values: <i>"text"</i>, <i>"number"</i>, <i>"select"</i>, and <i>"date"</i>. The default value is
    <i>"text"</i>. The type determines a set of operations for the property and the kind of parameter editor.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Filter Type</th>
            <th class="confluenceTh"> Operations</th>
            <th class="confluenceTh"> Editor</th>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"text"</i></td>
            <td class="confluenceTd"><tt>equals</tt>, <tt>contains</tt>, <tt>beginsWith</tt>, <tt>endsWith</tt></td>
            <td class="confluenceTd"><b><cite>HtmlInputText</cite></b></td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"number"</i></td>
            <td class="confluenceTd"><tt>equals</tt>, <tt>lessOrEqual</tt>, <tt>greaterOrEqual</tt>, <tt>less</tt>, <tt>greater</tt>,
                <tt>between</tt></td>
            <td class="confluenceTd"><b><cite>Spinner</cite></b></td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"select"</i></td>
            <td class="confluenceTd"><tt>equals</tt></td>
            <td class="confluenceTd"><b><cite>DropDownField</cite></b></td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>"date"</i></td>
            <td class="confluenceTd"><tt>equals</tt>, <tt>lessOrEqual</tt>, <tt>greaterOrEqual</tt>, <tt>less</tt>, <tt>greater</tt>,
                <tt>between</tt></td>
            <td class="confluenceTd"><b><cite>DateChooser</cite></b></td>
        </tr>
        </tbody>
    </table>
</div>


<h5><a name="CompositeFilter2.x-CustomizingEditors"></a>Customizing Editors</h5>

<p>The <u>&lt;o:filterProperty&gt;</u> tag provides additional attributes for editor customizations:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Filter Type</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>converter</b></td>
            <td class="confluenceTd">all filter types</td>
            <td class="confluenceTd"> The converter instance to be registered for this component</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dataProvider</b></td>
            <td class="confluenceTd">text, select</td>
            <td class="confluenceTd"> List of possible values list that will be displayed in drop down</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>maxValue</b></td>
            <td class="confluenceTd">number</td>
            <td class="confluenceTd"> Maximum value for <b><cite>Spinner</cite></b> editor</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>minValue</b></td>
            <td class="confluenceTd">number</td>
            <td class="confluenceTd"> Minimum value for <b><cite>Spinner</cite></b> editor</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>step</b></td>
            <td class="confluenceTd">number</td>
            <td class="confluenceTd"> The amount by which the value is increased/decreased</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>timeZone</b></td>
            <td class="confluenceTd">date</td>
            <td class="confluenceTd"> Time zone in which to interpret the time information in the date</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>pattern</b></td>
            <td class="confluenceTd">date</td>
            <td class="confluenceTd"> Date pattern similar to that in the <tt>java.text.SimpleDateFormat</tt> class</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>caseSensitive</b></td>
            <td class="confluenceTd">text</td>
            <td class="confluenceTd"> Whether search is case sensitive</td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="CompositeFilter2.x-ProcessingFilterCriteria"></a>Processing Filter Criteria</h4>

<p><tt>FilterCriterion</tt> class is designed to represent a model for the <b><cite>CompositeFilter</cite></b>
    component. The <b>value</b> attribute of the <u>&lt;o:compositeFilter&gt;</u> tag is used to the specify initial set
    of filter criteria and a value holder for the result of user's input. The <b><cite>CompositeFilter</cite></b>
    provides the following utility classes – <tt>PredicateBuilder</tt> for in memory filtering over collections and <tt>HibernateCriterionBuilder</tt>
    for building Hibernate criteria. The example below demostrates two ways of filtering using <tt>FilterCriterion</tt>.
</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:compositeFilter id=<span class="code-quote">"cf"</span> value=<span class="code-quote">"#{CompositeFilterBean.criteria}"</span> &gt;
  &lt;o:filterProperty name=<span class="code-quote">"firstName"</span> value=<span
            class="code-quote">"First Name"</span> type=<span class="code-quote">"text"</span>/&gt;
  &lt;o:filterProperty value=<span class="code-quote">"age"</span> type=<span class="code-quote">"number"</span>/&gt;
  &lt;o:filterProperty name=<span class="code-quote">"dateOfBirth"</span> value=<span
            class="code-quote">"Date Of Birth"</span> type=<span class="code-quote">"date"</span>
                    pattern=<span class="code-quote">"dd-MM-yyyy"</span> timeZone=<span class="code-quote">"GMT"</span>/&gt;
  &lt;o:filterProperty name=<span class="code-quote">"placeOfBirth.country"</span> value=<span class="code-quote">"Country"</span> type=<span
            class="code-quote">"select"</span>
                    dataProvider=<span class="code-quote">"#{CompositeFilterBean.countries}"</span>
                    converter=<span class="code-quote">"#{CompositeFilterBean.countryConverter}"</span>/&gt;
&lt;/o:compositeFilter&gt;

</pre>
    </div>
</div>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">import</span> org.apache.commons.collections.CollectionUtils;
<span class="code-keyword">import</span> org.apache.commons.collections.Predicate;
<span class="code-keyword">import</span> org.hibernate.criterion.Criterion;
...
<span class="code-keyword">public</span> class CompositeFilterBean {

   <span class="code-keyword">private</span> List&lt;User&gt; customers;
   <span class="code-keyword">private</span> List&lt;User&gt; filteredCustomers;
   <span class="code-keyword">private</span> List&lt;User&gt; employees;
   <span class="code-keyword">private</span> CompositeFilterCriterion criteria;

   ...

   <span class="code-keyword">public</span> void setCriteria(CompositeFilterCriterion criteria) {
        <span class="code-keyword">this</span>.criteria = criteria;

        Predicate predicate = PredicateBuilder.build(criteria);
        filteredCustomers = <span class="code-keyword">new</span> ArrayList&lt;User&gt;(customers);
        CollectionUtils.filter(filteredCustomers, predicate);

	Criterion criterion = HibernateCriterionBuilder.build(criteria);
        employees = userService.findByCriterion(criterion);
   }

   ...
}
</pre>
    </div>
</div>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> class UserService <span
        class="code-keyword">extends</span> HibernateDaoSupport{

   <span class="code-keyword">public</span> Collection&lt;User&gt; findByCriterion(Criterion criterion) {
        Criteria criteria = getSession().createCriteria(User.class);
        criteria.add(criterion);
        <span class="code-keyword">return</span> (List&lt;User&gt;) criteria.list();
   }
}
</pre>
    </div>
</div>

<h4><a name="CompositeFilter2.x-AttachingtoDataTable%2FTreeTableComponents"></a>Attaching to DataTable/TreeTable
    Components</h4>

<p>The <b><cite>CompositeFilter</cite></b> component can be attached to the <b><cite>DataTable</cite></b> or <b><cite>TreeTable</cite></b>
    component using the <b>for</b> attribute of <u>&lt;o:compositeFilter&gt;</u> tag. This means that the data in the
    <b><cite>DataTable</cite></b> (or <b><cite>TreeTable</cite></b>) will be automatically filtered with criteria
    defined by user using the <b><cite>CompositeFilter</cite></b>. Furthermore the <b><cite>CompositeFilter</cite></b>
    will automatically detect table columns and provide them to a user as a basis for filters construction, which
    removes the need to specify the <u>&lt;o:filterProperty&gt;</u> tags when <b><cite>CompositeFilter</cite></b> is
    bound to a <b><cite>DataTable</cite></b> or <b><cite>TreeTable</cite></b>. This autodetection mode can be turned off
    by by assigning <i>false</i> to the <b>autoDetect</b> attribute (the default value is <i>true</i>), which makes it
    possible to customize the list of fields available for filtering or their parameters.</p>

<p>It's possible to attach <b><cite>CompositeFilter</cite></b> to a
    <b><cite>DataTable</cite></b>/<b><cite>TreeTable</cite></b> component even if that component already has other
    filters attached.</p>

<p>The example below shows two composite filter components attached to the same <b><cite>DataTable</cite></b> in both
    modes (with auto detection mode on and off). Both components will have the same appearance and behavior, and the
    same set of properties with the same types.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:compositeFilter id=<span class="code-quote">"filter1"</span> <span
        class="code-keyword">for</span>=<span class="code-quote">"banks"</span>/&gt;

&lt;o:compositeFilter id=<span class="code-quote">"filter2"</span> <span class="code-keyword">for</span>=<span
            class="code-quote">"banks"</span> autoDetect=<span class="code-quote">"<span
            class="code-keyword">false</span>"</span>&gt;
  &lt;o:filterProperty name=<span class="code-quote">"institutionName"</span> value=<span class="code-quote">"Institution Name"</span> type=<span
            class="code-quote">"text"</span>/&gt;
  &lt;o:filterProperty name=<span class="code-quote">"state"</span> value=<span
            class="code-quote">"State"</span> type=<span class="code-quote">"select"</span>
                    dataProvider=<span class="code-quote">"#{StateList.values}"</span> converter=<span
            class="code-quote">"#{StatesList.converter}"</span>/&gt;
  &lt;o:filterProperty name=<span class="code-quote">"foundationDate"</span> value=<span
            class="code-quote">"Founded"</span> type=<span class="code-quote">"date"</span>&gt;
     &lt;f:convertDateTime pattern=<span class="code-quote">"MM/yyyy"</span>/&gt;
  &lt;/o:filterProperty&gt;
&lt;/o:compositeFilter&gt;

&lt;o:dataTable id=<span class="code-quote">"banks"</span> <span class="code-keyword">var</span>=<span
            class="code-quote">"bank"</span> value=<span class="code-quote">"#{BanksList.banks}"</span>&gt;
  &lt;o:column id=<span class="code-quote">"institutionName"</span>&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Institution Name"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{bank.institutionName}"</span>/&gt;
  &lt;/o:column&gt;
  &lt;o:column id=<span class="code-quote">"state"</span> header=<span class="code-quote">"State"</span>&gt;
    &lt;h:outputText value=<span class="code-quote">"#{bank.state}"</span> converter=<span class="code-quote">"#{StatesList.converter}"</span>/&gt;
  &lt;/o:column&gt;
  &lt;o:column id=<span class="code-quote">"foundationDate"</span>&gt;
    &lt;f:facet name=<span class="code-quote">"header"</span>&gt;
      &lt;h:outputText value=<span class="code-quote">"Founded"</span>/&gt;
    &lt;/f:facet&gt;
    &lt;h:outputText value=<span class="code-quote">"#{bank.foundationDate}"</span>&gt;
      &lt;f:convertDateTime pattern=<span class="code-quote">"MM/yyyy"</span>/&gt;
    &lt;/h:outputText&gt;
  &lt;/o:column&gt;
&lt;/o:dataTable&gt;
</pre>
    </div>
</div>

<p>When the <b><cite>CompositeFilter</cite></b> component is bound to a <b><cite>DataTable</cite></b> (or <b><cite>TreeTable</cite></b>)
    component, it displays the "Apply" button, which allows filtering the attached <b><cite>DataTable</cite></b> (or <b><cite>TreeTable</cite></b>).
    The text and appearance of this button can be customized by using the <b>"applyButton"</b> facet. You can place any
    <b><cite>UICommand</cite></b> component in this facet, for example <u>&lt;h:commandButton&gt;</u> or <u>&lt;h:commandLink&gt;</u>
    and configure their attributes according to your needs.</p>

<h4><a name="CompositeFilter2.x-i18nSupport"></a>i18n Support</h4>
<p><b><cite>CompositeFilter</cite></b> provides ability to easily localize operation labels by specifying <b>labels</b>
    attribute <u>&lt;o:compositeFilter&gt;</u> tag and providing proper message bundle. The resource bundle should
    contain messages for each operation and have the following form:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">org.openfaces.filter.condition.equals=Equals
org.openfaces.filter.condition.contains=Contains
org.openfaces.filter.condition.beginsWith=Begins with
org.openfaces.filter.condition.endsWith=Ends with
org.openfaces.filter.condition.lessOrEqual=&lt;=
org.openfaces.filter.condition.greaterOrEqual=&gt;=
org.openfaces.filter.condition.greater=&gt;
org.openfaces.filter.condition.less=&lt;
org.openfaces.filter.condition.between=Between
</pre>
    </div>
</div>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:loadBundle basename=<span class="code-quote">"com.mycompany.testapp.filter.MessageResources"</span> <span
        class="code-keyword">var</span>=<span class="code-quote">"messages"</span>/&gt;

&lt;o:compositeFilter id=<span class="code-quote">"compositeFilter"</span> value=<span class="code-quote">"#{CompositeFilterBean.criteria}"</span> labels=<span
            class="code-quote">"#{messages}"</span>&gt;
    &lt;o:filterProperty name=<span class="code-quote">"title"</span> value=<span class="code-quote">"Book Title"</span> type=<span
            class="code-quote">"text"</span>/&gt;
    &lt;o:filterProperty name=<span class="code-quote">"published"</span> value=<span class="code-quote">"Date"</span> type=<span
            class="code-quote">"date"</span> pattern=<span class="code-quote">"yyyy"</span>/&gt;
&lt;/o:compositeFilter&gt;
</pre>
    </div>
</div>

<h4><a name="CompositeFilter2.x-ClientSideAPI"></a>Client-Side API</h4>

<p>All client-side API methods for the <b><cite>CompositeFilter</cite></b> component are listed below:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh">Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>add()</tt></td>
            <td class="confluenceTd"> Adds new filter row for <b><cite>CompositeFilter</cite></b> component on which
                this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>remove(index)</tt></td>
            <td class="confluenceTd"> Removes filter row with specified index from <b><cite>CompositeFilter</cite></b>
                component on which this method is invoked.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>clear()</tt></td>
            <td class="confluenceTd"> Removes all filter rows from <b><cite>CompositeFilter</cite></b> component on
                which this method is invoked.
            </td>
        </tr>
        </tbody>
    </table>
</div>