<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#ForEach2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#ForEach2.x-KindsofIteration">Kinds of Iteration</a></li>
        <ul>
            <li><a href="#ForEach2.x-ItemIteration">Item Iteration</a></li>
            <li><a href="#ForEach2.x-ItemRangeIteration">Item Range Iteration</a></li>
            <li><a href="#ForEach2.x-PureNumberIteration">Pure Number Iteration</a></li>
            <li><a href="#ForEach2.x-KnownIssues">Known Issues</a></li>
        </ul>
    </ul>
</div>
<p>TOCEND</p>

        
<p>The <cite>ForEach</cite> component is an iterator component that renders the specified set of components
    multiple times based on its parameters. The <cite>ForEach</cite> component is similar to the JSTL <u>
        &lt;c:forEach&gt;</u> tag, though it can be used to overcome some of the shortcomings of <u>
        &lt;c:forEach&gt;</u>
    tag and to eliminate the need for an additional JSTL dependency.<br>

<a href="http://www.openfaces.org/demo/foreach/" class="external-link" rel="nofollow">Online Demo</a></p>


<h4><a name="ForEach2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li>Iterating over a collection of objects</li>
    <li>Specifying iteration index range and step</li>
    <li>Wide range of supported collection types</li>
</ul>


<h4><a name="ForEach2.x-KindsofIteration"></a>Kinds of Iteration</h4>

<p>The <cite>ForEach</cite> component is represented by the <u>&lt;o:forEach&gt;</u> tag with a set of child components
    and/or HTML markup. The content of the <u>&lt;o:forEach&gt;</u> tag will be rendered several times once for each
    iteration step according to the iteration parameters specified with <u>&lt;o:forEach&gt;</u> tag's attributes. Note
    that although <cite>ForEach</cite> is identical in API to the JSTL <u>&lt;c:forEach&gt;</u> tag, the <u>&lt;o:forEach&gt;</u>
    tag doesn't create several instances of iteration components as <u>&lt;c:forEach&gt;</u> does. Instead of this, the
    same child components are rendered several but with different parameters – once per each iteration step. Below are
    the descriptions of various kinds of iteration possible with the <cite>ForEach</cite> component.</p>

<h5><a name="ForEach2.x-ItemIteration"></a>Item Iteration</h5>

<p>The simplest and probably the most popular way of iteration is iterating over a collection of objects, the inner
    components of the <u>&lt;o:forEach&gt;</u> tag are rendered once for each object. Here's an example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:forEach items=<span class="code-quote">"#{MyBean.tasks}"</span> <span class="code-keyword">var</span>=<span
        class="code-quote">"task"</span> varStatus=<span class="code-quote">"status"</span>&gt;
  &lt;h:outputText value=<span class="code-quote">"#{status.count}. #{task.name}"</span>/&gt;
  &lt;br/&gt;
&lt;/o:forEach&gt;
</pre>
    </div>
</div>

<p>As you can see in this example, the collection of items can be specified using the <b>items</b> attribute, and this
    attribute should be declared as value binding to one of the following types:</p>
<ul class="alternate" type="square">
    <li><tt>java.util.Collection</tt> (or any of its implementations);</li>
    <li>array;</li>
    <li><tt>javax.faces.model.DataModel</tt> (or any of its implementations);</li>
    <li><tt>java.sql.ResultSet</tt>;</li>
    <li><tt>javax.servlet.jsp.jstl.sql.Result</tt>.</li>
</ul>


<p>The <cite>ForEach</cite> component will render its content once for each item, and the rendered content can use the
    current item and current iteration step parameter variables specified with the following attributes:</p>
<ul class="alternate" type="square">
    <li><b>var</b> attribute specifies the name of the variable referring to the currently rendered item, and</li>
    <li><b>varStatus</b> attribute specifies the name of the variable referring to the current iteration status object.
    </li>
</ul>


<p>The iteration status object is of type <tt>IterationStatus</tt>, and it provides the following information on the
    current iteration step:</p>
<ul class="alternate" type="square">
    <li><tt>current</tt> property refers to the current item object.</li>
    <li><tt>count</tt> is a number of the current round of iteration. The first round has a value of <i>1</i>.</li>
    <li><tt>first</tt> returns <i>true</i> if the current round of iteration is the first one, that is when the first
        item is being displayed.
    </li>
    <li><tt>last</tt> returns <i>true</i> if the current round of iteration is the last one, that is when the last item
        is being displayed.
    </li>
    <li><tt>begin</tt> defines the value of the <u>&lt;o:forEach&gt;</u> tag's <b>begin</b> attribute if specified, and
        <i>null</i> otherwise. This attribute will be described in the following two sections.
    </li>
    <li><tt>end</tt> defines the value of the <u>&lt;o:forEach&gt;</u> tag's <b>end</b> attribute if specified, and <i>null</i>
        otherwise. This attribute will be described in the following two sections.
    </li>
    <li><tt>step</tt> defines the value of the <u>&lt;o:forEach&gt;</u> tag's <b>step</b> attribute if specified, and
        <i>null</i> otherwise. This attribute attribute will be described in the following two sections.
    </li>
    <li><tt>index</tt> defines the number corresponding to the current round of iteration. When iterating over a
        collection this number corresponds to an collection index of the currently displayed item. Unlike the
        <tt>count</tt> value value of <tt>index</tt> property depends on <b>begin</b>, <b>end</b>, and <b>step</b>
        attributes of the <b>&lt;o:forEach&gt;</b> tag.
    </li>
</ul>


<p>The example above uses the <tt>count</tt> property for displaying the task number before task name.</p>

<h5><a name="ForEach2.x-ItemRangeIteration"></a>Item Range Iteration</h5>

<p>This kind of iteration is actually an extension of the ordinary item iteration feature described above. It is
    possible to specify restrict the range of displayed items, display items in the reverse order, and specify the
    iteration step so that every n-th item be rendered. Here's an example that demonstrates all of these
    possibilities:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:forEach items=<span class="code-quote">"#{MyBean.tasks}"</span> begin=<span
        class="code-quote">"#{MyBean.lastTaskIndex}"</span> end=<span class="code-quote">"0"</span> step=<span
        class="code-quote">"-1"</span> <span class="code-keyword">var</span>=<span class="code-quote">"task"</span> varStatus=<span
        class="code-quote">"status"</span>&gt;
  &lt;h:outputText value=<span class="code-quote">"#{status.count}. (#{status.index}) -- #{task.name}"</span>/&gt;
  &lt;br/&gt;
&lt;/o:forEach&gt;
</pre>
    </div>
</div>

<p>The <b>begin</b> and <b>end</b> attributes specify the zero-based indexes that specify the sub-range of the displayed
    items. These numbers are inclusive which means that both boundaries of the range are included into iteration. The
    <b>step</b> attribute specifies the index increase step between the successive iteration rounds. It's possible to
    specify the <b>begin</b> value greater than the <b>end</b> value for the reverse iteration order, but in this case
    you'll also need to specify a negative <b>step</b> value, as shown in the example above.</p>

<p>Note that the <tt>count</tt> property of the iteration status object always returns values <tt>1</tt>, <tt>2</tt>,
    <tt>3</tt>, etc... regardless of the range settings, and the <tt>index</tt> property returns the actual zero-based
    collection index for the current iteration step, so in case of three-item collection, it will take the values of
    <tt>2</tt>, <tt>1</tt>, <tt>0</tt> in the example above.</p>

<h5><a name="ForEach2.x-PureNumberIteration"></a>Pure Number Iteration</h5>

<p>It is possible not to specify the collection of items, and just specify the <b>begin</b>, <b>end</b>, and optionally
    <b>step</b> attributes for the <u>&lt;o:forEach&gt;</u> tag, which will perform the iteration similar to how it is
    described in the previous section but without using the collection items. The <tt>count</tt> and <tt>index</tt>
    iteration parameters will still have the same meaning as described in the previous section, but the value of the
    <tt>var</tt> variable (and the <tt>current</tt> property in iteration status) will return <i>null</i>. Here's a
    simple example of number-based, which creates five <tt>&lt;div&gt;</tt> tags with a 1-based number within each of
    them:</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:forEach begin=<span class="code-quote">"1"</span> end=<span class="code-quote">"5"</span> varStatus=<span
        class="code-quote">"status"</span>&gt;
  &lt;div&gt;#{status.index}&lt;/div&gt;
&lt;/o:forEach&gt;
</pre>
    </div>
</div>

<h5><a name="ForEach2.x-KnownIssues"></a>Known Issues</h5>

<ul class="alternate" type="square">
    <li>It's not possible to use input components in nested ForEach components.</li>
</ul>
