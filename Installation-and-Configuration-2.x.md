<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#InstallationandConfiguration2.x-Installation">Installation</a></li>
        <li><a href="#InstallationandConfiguration2.x-UsingwithMaven">Using with Maven</a></li>
        <ul>
            <li><a href="#InstallationandConfiguration2.x-DownloadingNightlyBuildswithMaven">Downloading Nightly Builds
                with Maven</a></li>
        </ul>
        <li><a href="#InstallationandConfiguration2.x-InstallationinJSR168PortletsEnvironment">Installation in JSR-168
            Portlets Environment</a></li>
        <li><a href="#InstallationandConfiguration2.x-ThirdPartyLibraries">Third-Party Libraries</a></li>
        <li><a href="#InstallationandConfiguration2.x-Redistribution">Redistribution</a></li>
        <li><a href="#InstallationandConfiguration2.x-UsingOpenFacesLibrary">Using OpenFaces Library</a></li>
        <li><a href="#InstallationandConfiguration2.x-ApplicationContextParameters">Application Context Parameters</a>
        </li>
        <li><a href="#InstallationandConfiguration2.x-ResourceFilterOptimization">Resource Filter Optimization</a></li>
        <li><a href="#InstallationandConfiguration2.x-RunningApplicationinWebSphereApplicationServer">Running
            Application in WebSphere Application Server</a></li>
        <ul>
            <li><a href="#InstallationandConfiguration2.x-WebSphere8.0">WebSphere 8.0</a></li>
            <li><a href="#InstallationandConfiguration2.x-WebSphere6.1">WebSphere 6.1</a></li>
            <li><a href="#InstallationandConfiguration2.x-WebSphere6.0">WebSphere 6.0</a></li>
        </ul>
        <li><a href="#InstallationandConfiguration2.x-RunningJSPApplicationsinWebLogicApplicationServer">Running JSP
            Applications in WebLogic Application Server</a></li>
        <li><a href="#InstallationandConfiguration2.x-SettingUpaLocalCopyofOpenFacesDemoApplication">Setting Up a Local
            Copy of OpenFaces Demo Application</a></li>
    </ul>
</div>
<p>TOCEND</p>

<h4><a name="InstallationandConfiguration2.x-Installation"></a>Installation</h4>

<p>Provided that you already have a JSF application, the following steps will allow you to use OpenFaces components in
    your application:</p>
<ol>
    <li>Add openfaces.jar to the application libraries.</li>
    <li>Add the following libraries found in the distribution under the <b>lib</b> folder to the application:
        <div class="table-wrap">
            <table class="confluenceTable">
                <tbody>
                <tr>
                    <th class="confluenceTh"> Library</th>
                    <th class="confluenceTh"> Distribution file name</th>
                    <th class="confluenceTh"> Notes</th>
                </tr>
                <tr>
                    <td class="confluenceTd"> JDom</td>
                    <td class="confluenceTd"> jdom.jar</td>
                    <td class="confluenceTd"> Version 1.0. You can skip adding it if it's already available for the
                        application.
                    </td>
                </tr>
                <tr>
                    <td class="confluenceTd"> CSS Parser</td>
                    <td class="confluenceTd"> cssparser.jar</td>
                    <td class="confluenceTd"> Version 0.9.5. You can skip adding it if it's already available for the
                        application.
                    </td>
                </tr>
                <tr>
                    <td class="confluenceTd"> SAC: The Simple API for CSS</td>
                    <td class="confluenceTd"> sac.jar</td>
                    <td class="confluenceTd"> Version 1.3. You can skip adding it if it's already available for the
                        application.
                    </td>
                </tr>
                <tr>
                    <td class="confluenceTd"> JCommon</td>
                    <td class="confluenceTd"> jcommon.jar</td>
                    <td class="confluenceTd"> Version 1.0.16. You can skip adding it if it's already available for the
                        application.
                    </td>
                </tr>
                <tr>
                    <td class="confluenceTd"> JFreeChart</td>
                    <td class="confluenceTd"> jfreechart.jar</td>
                    <td class="confluenceTd"> Version 1.0.13. You can skip adding it if it's already available for the
                        application.
                    </td>
                </tr>
                <tr>
                    <td class="confluenceTd"> Commons-Collections</td>
                    <td class="confluenceTd"> commons-collections.jar</td>
                    <td class="confluenceTd"> Version 3.1. You can skip adding it if it's already available for the
                        application.
                    </td>
                </tr>
                <tr>
                    <td class="confluenceTd"> Commons FileUpload</td>
                    <td class="confluenceTd"> commons-fileupload.jar</td>
                    <td class="confluenceTd"> Version 1.2.2. You can skip adding it if it's already available for the
                        application.
                    </td>
                </tr>
                <tr>
                    <td class="confluenceTd"> Commons IO</td>
                    <td class="confluenceTd"> commons-io.jar</td>
                    <td class="confluenceTd"> Version 2.1. You can skip adding it if it's already available for the
                        application.
                    </td>
                </tr>
                </tbody>
            </table>
        </div>
    </li>
    <li>Register the OpenFaces filter in your WEB-INF/web.xml file as follows:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;!-- FILTER FOR PROCESSING INTERNAL OPENFACES RESOURCES --&gt;
  &lt;filter&gt;
    &lt;filter-name&gt;ResourceFilter&lt;/filter-name&gt;
    &lt;filter-class&gt;org.openfaces.util.ResourceFilter&lt;/filter-class&gt;
  &lt;/filter&gt;

  &lt;!-- MAPPING FOR OPENFACES RESOURCE FILTER --&gt;
  &lt;filter-mapping&gt;
    &lt;filter-name&gt;ResourceFilter&lt;/filter-name&gt;
    &lt;url-pattern&gt;/*&lt;/url-pattern&gt;
  &lt;/filter-mapping&gt;
</pre>
            </div>
        </div>
        <p>For more details, see the <a href="#InstallationandConfiguration2.x-ResourceFilterOptimization">Resource
            Filter Optimization</a> section.</p></li>
    <li>(Optional) If you want to turn on automatic client-side validation for all pages, add the following lines to the
        WEB-INF/web.xml file (see <a href="/display/OF/Validation+Framework+2.x" title="Validation Framework 2.x">Validation
            Framework</a> documentation for more information):
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;context-param&gt;
    &lt;param-name&gt;org.openfaces.validation.clientValidation&lt;/param-name&gt;
    &lt;param-value&gt;onSubmit&lt;/param-value&gt;
  &lt;/context-param&gt;
</pre>
            </div>
        </div>
    </li>
    <li>(For MyFaces 1.2 only) In order for the OpenFaces session expiration feature to work properly in MyFaces 1.2,
        add the following lines to the WEB-INF/web.xml file:
        <div class="code panel" style="border-width: 1px;">
            <div class="codeContent panelContent">
<pre class="code-java">&lt;context-param&gt;
    &lt;param-name&gt;org.apache.myfaces.ERROR_HANDLING&lt;/param-name&gt;
    &lt;param-value&gt;<span class="code-keyword">false</span>&lt;/param-value&gt;
&lt;/context-param&gt;
</pre>
            </div>
        </div>
    </li>
</ol>


<h4><a name="InstallationandConfiguration2.x-UsingwithMaven"></a>Using with Maven</h4>

<p>The following repository should be added to the <tt>&lt;repositories&gt;</tt> tag in your <tt>pom.xml</tt> file to
    make OpenFaces itself and its dependencies (such as JFreeChart) to be available:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;repository&gt;
  &lt;id&gt;org.openfaces&lt;/id&gt;
  &lt;url&gt;http:<span class="code-comment">//repository.openfaces.org/repository&lt;/url&gt;
</span>&lt;/repository&gt;
</pre>
    </div>
</div>

<p>Here's a dependency for the OpenFaces library itself:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;dependency&gt;
  &lt;groupId&gt;org.openfaces&lt;/groupId&gt;
  &lt;artifactId&gt;openfaces&lt;/artifactId&gt;
  &lt;version&gt;2.0&lt;/version&gt;
  &lt;scope&gt;compile&lt;/scope&gt;
&lt;/dependency&gt;
</pre>
    </div>
</div>

<p>And here are the dependencies required for OpenFaces at runtime:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;dependency&gt;
  &lt;groupId&gt;commons-collections&lt;/groupId&gt;
  &lt;artifactId&gt;commons-collections&lt;/artifactId&gt;
  &lt;version&gt;3.1&lt;/version&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
  &lt;groupId&gt;jfree&lt;/groupId&gt;
  &lt;artifactId&gt;jcommon&lt;/artifactId&gt;
  &lt;version&gt;1.0.16&lt;/version&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
  &lt;groupId&gt;jfree&lt;/groupId&gt;
  &lt;artifactId&gt;jfreechart&lt;/artifactId&gt;
  &lt;version&gt;1.0.13&lt;/version&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
  &lt;groupId&gt;net.sourceforge.cssparser&lt;/groupId&gt;
  &lt;artifactId&gt;cssparser&lt;/artifactId&gt;
  &lt;version&gt;0.9.5&lt;/version&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
  &lt;groupId&gt;org.w3c.css&lt;/groupId&gt;
  &lt;artifactId&gt;sac&lt;/artifactId&gt;
  &lt;version&gt;1.3&lt;/version&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
  &lt;groupId&gt;commons-fileupload&lt;/groupId&gt;
  &lt;artifactId&gt;commons-fileupload&lt;/artifactId&gt;
  &lt;version&gt;1.2.2&lt;/version&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
  &lt;groupId&gt;commons-io&lt;/groupId&gt;
  &lt;artifactId&gt;commons-io&lt;/artifactId&gt;
  &lt;version&gt;2.1&lt;/version&gt;
&lt;/dependency&gt;
</pre>
    </div>
</div>

<h5><a name="InstallationandConfiguration2.x-DownloadingNightlyBuildswithMaven"></a>Downloading Nightly Builds with
    Maven</h5>

<p>You can also automatically build your Maven projects using the pre-production builds of OpenFaces which are prepared
    each night and contain the latest features and fixes. To do this, you just should change the version number of the
    appropriate <tt>&lt;dependency&gt;</tt> entry to <tt>2.x-nightly</tt>, like this:<br>
    Here's a dependency for the OpenFaces library itself:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;dependency&gt;
  &lt;groupId&gt;org.openfaces&lt;/groupId&gt;
  &lt;artifactId&gt;openfaces&lt;/artifactId&gt;
  &lt;version&gt;2.x-nightly&lt;/version&gt;
  &lt;scope&gt;compile&lt;/scope&gt;
&lt;/dependency&gt;
</pre>
    </div>
</div>

<p>You can always see what's new in nightly builds relative to the latest production build in <a
        href="https://sites.google.com/a/teamdev.com/openfaces-support/documentation/what-s-new-in-nightly-builds"
        class="external-link" rel="nofollow">this document</a>.</p>

<h4><a name="InstallationandConfiguration2.x-InstallationinJSR168PortletsEnvironment"></a>Installation in JSR-168
    Portlets Environment</h4>

<p>To use OpenFaces in Portlets environment, you should first make all necessary steps from the section <a
        href="#InstallationandConfiguration2.x-Installation">Installation</a>.</p>

<p>To ensure that default styles of the OpenFaces components are correctly applied, the following CSS reference should
    be defined in the &lt;head&gt; tag of the HTML page:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;link rel='stylesheet' type='text/css'
href='/&lt;AppName&gt;/META-INF/resources/openfaces/<span class="code-keyword">default</span>.css'/&gt;
</pre>
    </div>
</div>
<p>where &lt;AppName&gt; is a Portlet context path.<br>
    Adding this CSS reference is portal server-specific. For more details, read related server documentation.</p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif"/>
    JBoss Portal 2.4.1 comes with bundled MyFaces 1.1.1. The OpenFaces library requires MyFaces 1.1.4 in
    order for Ajax to work properly in JBoss Portal. You can fix this by replacing the myfaces-iml.jar and
    myfaces-api.jar files in the &lt;PATH_TO_JBOSS_PORTAL_SERVER&gt;\server\default\deploy\jbossweb-tomcat55.sar\jsf-libs
    folder.
</blockquote>


<p>If you use OpenFaces in JBoss Portal Server, you should specify the following portlet class in the
    WEB-INF/portelt.xml file:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;portlet-class&gt;org.openfaces.portlet.OpenFacesPortlet&lt;/portlet-class&gt;
</pre>
    </div>
</div>
<p>This portlet class should be specified for both JSF implemenetations: MyFaces and Sun reference implementation.
    Please note that <tt>org.openfaces.portlet.OpenFacesPortlet</tt> class should be used instead of <tt>org.apache.myfaces.portlet.MyFacesGenericPortlet</tt>
    or <tt>com.sun.faces.portlet.FacesPortlet</tt> class, not in addition to it. Please also note that if you use Sun
    Reference implementation, you still have to place JSF portlet bridge (jsf-portlet.jar) to your portlet.</p>

<h4><a name="InstallationandConfiguration2.x-ThirdPartyLibraries"></a>Third-Party Libraries</h4>

<p>The OpenFaces library uses software developed by the <a href="http://www.jdom.org/" class="external-link"
                                                           rel="nofollow">JDOM Project</a>, <a
        href="http://www.jfree.org/jfreechart/" class="external-link" rel="nofollow">JFreeChart library</a>, <a
        href="http://www.jfree.org/jcommon/" class="external-link" rel="nofollow">JCommon class library</a>, <a
        href="http://cssparser.sourceforge.net/" class="external-link" rel="nofollow">CSS Parser library</a>, <a
        href="http://commons.apache.org/fileupload/" class="external-link" rel="nofollow">Apache Commons FileUpload
    library</a>, <a href="http://commons.apache.org/io/" class="external-link" rel="nofollow">Apache Commons IO
    library</a> and parts of code from <a href="http://myfaces.apache.org/" class="external-link" rel="nofollow">Apache
    MyFaces Project</a>, <a href="http://jakarta.apache.org/commons/codec/" class="external-link" rel="nofollow">Apache
    Commons codec</a> and <a href="http://www.json.org/" class="external-link" rel="nofollow">JSON software</a>.</p>

<h4><a name="InstallationandConfiguration2.x-Redistribution"></a>Redistribution</h4>

<p>When distributing your application, please make sure to:</p>
<ul>
    <li>Include the following libraries to your project:
        <ul>
            <li>openfaces.jar (OpenFaces library)</li>
            <li>Third-party libraries used by the OpenFaces library: jcommon.jar, jdom.jar, jfreechart.jar, ss_css2.jar
                (for more details, see the section <a href="#InstallationandConfiguration2.x-ThirdPartyLibraries">Third-Party
                    Libraries</a>)
            </li>
        </ul>
    </li>
    <li>Include a copy of the LGPL license.</li>
    <li>Include a copy of the Apache License.</li>
</ul>


<p>IGNORESTART</p>

<p>When distributing your application, please make sure to:</p>
<ul>
    <li>Include the following libraries to your project:
        <ul>
            <li>openfaces.jar (OpenFaces library)</li>
            <li>Third-party libraries used by the OpenFaces library: jcommon.jar, jdom.jar, jfreechart.jar, ss_css2.jar
                (for more details, see the section <a href="#InstallationandConfiguration2.x-ThirdPartyLibraries">Third-Party
                    Libraries</a>)
            </li>
        </ul>
    </li>
    <li>Include a copy of the LGPL license.</li>
    <li>Include a copy of the Apache License.</li>
</ul>


<ul>
    <li>Include the following notice in your documentation:</li>
</ul>


<hr>
<p>[Name of your software] uses the following third-party libraries:</p>
<ul>
    <li>Software developed by the <a href="http://www.jdom.org/" class="external-link" rel="nofollow">JDOM Project</a>
    </li>
    <li><a href="http://www.jfree.org/jfreechart/" class="external-link" rel="nofollow">JFreeChart library</a> that is
        covered by the LGPL.
    </li>
    <li>The <a href="http://www.jfree.org/jcommon/" class="external-link" rel="nofollow">JCommon class library</a> that
        is covered by the LGPL.
    </li>
    <li>The <a href="http://cssparser.sourceforge.net/" class="external-link" rel="nofollow">CSS Parser library</a> that
        is covered by the LGPL.
    </li>
    <li>Parts of code from <a href="http://myfaces.apache.org/" class="external-link" rel="nofollow">Apache MyFaces
        Project</a> that is licensed under Apache License, Version 2.0.
    </li>
    <li>Parts of code from <a href="http://www.json.org/" class="external-link" rel="nofollow">JSON software</a>.</li>
    <li>Parts of code from <a href="http://jakarta.apache.org/commons/codec/" class="external-link" rel="nofollow">Apache
        Commons codec</a> that is licensed under Apache License, Version 2.0
    </li>
</ul>


<hr>
<p>IGNOREEND</p>

<h4><a name="InstallationandConfiguration2.x-UsingOpenFacesLibrary"></a>Using OpenFaces Library</h4>

<p>To use components of the OpenFaces library, you should declare "http://openfaces.org/" namespace with "o" prefix. To
    do it, add the following piece of code to the JSP application:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;%@taglib uri=<span class="code-quote">"http:<span
        class="code-comment">//openfaces.org/"</span> prefix=<span class="code-quote">"o"</span> %&gt;</span>
</pre>
    </div>
</div>
<p>Or add the following parameter to the <cite>&lt;HTML&gt;</cite> tag to the Facelets application:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">xmlns:o=<span class="code-quote">"http:<span class="code-comment">//openfaces.org/"</span></span>
</pre>
    </div>
</div>

<h4><a name="InstallationandConfiguration2.x-ApplicationContextParameters"></a>Application Context Parameters</h4>

<p>All application context parameters are summarized in the following table:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"><pre>                Parameter                </pre></th>
            <th class="confluenceTh"><pre>               Description               </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>org.openfaces.ajax.sessionExpiration</b></td>
            <td class="confluenceTd"> The application-wide setting that specifies the way session expiration is handled.
                Property has two possible values <i>"default"</i> (default value) and <i>"silent"</i>. For more details
                see <a href="/display/OF/Ajax+Framework+2.x" title="Ajax Framework 2.x">Ajax Framework</a>
                documentation.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>org.openfaces.validation.clientValidation</b></td>
            <td class="confluenceTd"> The application-wide settings of the OpenFaces validation framework. For more
                details see <a href="/display/OF/Validation+Framework+2.x#ValidationFramework2.x-ApplicationSettings">Validation
                    Framework</a> documentation.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>torg.openfaces.validation.disabled</b></td>
            <td class="confluenceTd"> The flag that indicates whether or not the OpenFaces validation for all
                application is disabled. Default is <i>"false"</i>. If <b>org.openfaces.validation.disabled</b> property
                is set to <i>"true"</i> all OpenFaces validation features are turned off. This property can be used for
                debugging purposes.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>org.openfaces.validation.useDefaultClientPresentation</b></td>
            <td class="confluenceTd"> The flag that indicates whether or not validatable components use the default
                presentation if no validation or conversion error presentation is set for these components. This
                property is relevant when client-side validation is turned on for the application. For more details see
                <a href="/display/OF/Validation+Framework+2.x#ValidationFramework2.x-ApplicationSettings">Validation
                    Framework</a> documentation.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>org.openfaces.validation.useDefaultServerPresentation</b></td>
            <td class="confluenceTd"> The flag that indicates whether or not validatable components use the default
                presentation if no validation or conversion error presentation is set for these components. This
                property is relevant when client-side validation is turned off for the application. For more details see
                <a href="/display/OF/Validation+Framework+2.x#ValidationFramework2.x-ApplicationSettings">Validation
                    Framework</a> documentation.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>org.openfaces.validation.defaultPresentationClass</b></td>
            <td class="confluenceTd"> The full class name of the component that will be used as a default validation
                presentation component. The component should extend the UIMessage class. If this parameter is omitted,
                the <cite>FloatingIconMessage</cite> component is used as a default validation presentation component.
                Parameters for the validation presentation component are specified as application-scope context
                parameters in the web.xml file, with the name that contains preceding validation presentation
                component's class name without package specification, following dot "." and component's attribute name.
                For more details see <a
                        href="/display/OF/Validation+Framework+2.x#ValidationFramework2.x-ApplicationSettings">Validation
                    Framework</a> documentation.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>org.openfaces.ajaxMessageHTML</b></td>
            <td class="confluenceTd"> Specifies the message that appears when any Ajax request is in progress. This
                parameter should be specified as portion of HTML that will be shown in the upper-right corner upon an
                Ajax request. For more details see <a href="/display/OF/Ajax+Framework+2.x" title="Ajax Framework 2.x">Ajax
                    Framework</a> section in the OpenFaces Developers Guide.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>org.openfaces.autoSaveFocus</b></td>
            <td class="confluenceTd"> The flag that indicates whether or not focus is saved between form submissions for
                all application pages. For more details see <a href="/display/OF/Focus+2.x" title="Focus 2.x">Focus
                    Component</a> documentation.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>org.openfaces.autoSaveScrollPos</b></td>
            <td class="confluenceTd"> The flag that indicates whether or not the scroll position is tracked for all
                application pages. For more details see <a href="/display/OF/ScrollPosition+2.x"
                                                           title="ScrollPosition 2.x">Scroll Position Component</a>
                documentation.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="InstallationandConfiguration2.x-ResourceFilterOptimization"></a>Resource Filter Optimization</h4>

<p>To improve performance, you can reduce the scope of requests that are handled by OpenFaces Resource Filter. For
    example, you can use the following ResourceFilter mappings in your web.xml:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;!-- MAPPING FOR OPENFACES COMPONENTS FILTER --&gt;
  &lt;filter-mapping&gt;
    &lt;filter-name&gt;ResourceFilter&lt;/filter-name&gt;
    &lt;servlet-name&gt;Faces Servlet&lt;/servlet-name&gt;
    &lt;dispatcher&gt;REQUEST&lt;/dispatcher&gt;
    &lt;dispatcher&gt;FORWARD&lt;/dispatcher&gt;
  &lt;/filter-mapping&gt;

  &lt;filter-mapping&gt;
    &lt;filter-name&gt;ResourceFilter&lt;/filter-name&gt;
    &lt;url-pattern&gt;/openFacesResources/*&lt;/url-pattern&gt;
    &lt;dispatcher&gt;REQUEST&lt;/dispatcher&gt;
    &lt;dispatcher&gt;FORWARD&lt;/dispatcher&gt;
  &lt;/filter-mapping&gt;
</pre>
    </div>
</div>

<h4><a name="InstallationandConfiguration2.x-RunningApplicationinWebSphereApplicationServer"></a>Running Application in
    WebSphere Application Server</h4>

<h5><a name="InstallationandConfiguration2.x-WebSphere8.0"></a>WebSphere 8.0</h5>

<p>WebSphere v8.0 automatically includes one of its built in versions of JSF into the class path of your application.
    The version included by default is MyFaces 2.0. In order for your JSF 1.2 based application to work on WebSphere 8,
    you have to change the default JSF implementation to Sun reference implementation version 1.2 (aka Mojarra) in the
    WebSphere settings.</p>

<p>You can do this in the WebSphere administration panel. In the "JSP and JSF options" page (Applications -&gt;
    Application Types -&gt; WebSphere enterprise applications -&gt; &lt;your application&gt; -&gt; JSP and JSF options)
    please change <b>JSF implementation</b> option to <i>"SunRI1.2"</i>.</p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif"/>
    IMPORTANT: Make sure to restart the WebSphere application server after you have changed this setting,
    for the changes to take effect.
</blockquote>


<h5><a name="InstallationandConfiguration2.x-WebSphere6.1"></a>WebSphere 6.1</h5>

<p>To run the application with OpenFaces in WebSphere 6.1, update WebSphere to version 6.1.0.7. Also, make sure that the
    <tt>com.ibm.ws.webcontainer.invokefilterscompatibility</tt> property is set to <i>"true"</i>. You can do this in the
    Custom Properties form (Application Servers -&gt; &lt;server&gt; -&gt; Web Container Settings -&gt; Web Container -&gt;
    Custom Properties). Once set, you should not change this custom property even if you upgrade the WebSphere
    Application Server.</p>

<p>Then, follow these steps to run your OpenFaces application:</p>
<ol>
    <li>Move ss_css2.jar from the WAR file to WebSphere libraries folder (only for MyFaces JSF implementation).</li>
    <li>Deploy the application to WebSphere.</li>
    <li>Specify a class loader for the application and module as "Application class loader first".</li>
    <li>Start the application.</li>
</ol>


<h5><a name="InstallationandConfiguration2.x-WebSphere6.0"></a>WebSphere 6.0</h5>

<p>To run the application with OpenFaces in WebSphere 6.0, update WebSphere to version 6.0.2.17. Then, follow these
    steps:</p>
<ol>
    <li>Move ss_css2.jar from the WAR file to WebSphere libraries folder (only for MyFaces JSF implementation).</li>
    <li>Deploy the application to WebSphere.</li>
    <li>Specify a class loader for the application and module as "Parent last".</li>
    <li>Specify a class loader for the server as "Parent last" (only for MyFaces JSF implementation).</li>
    <li>Start the application.</li>
</ol>


<h4><a name="InstallationandConfiguration2.x-RunningJSPApplicationsinWebLogicApplicationServer"></a>Running JSP
    Applications in WebLogic Application Server</h4>

<p>JSP applications running on WebLogic require a special version of OpenFaces jar to be used, so you should use the
    <tt>openfaces-weblogic-jsp.jar</tt> file, that can be found in the distribution package, instead of <tt>openfaces.jar</tt>,
    when adding OpenFaces to your application. These two files are identical except a minor change in
    META-INF/openfaces.tld file that is required because of WebLogic's specifics of handling namespace URLs.</p>

<h4><a name="InstallationandConfiguration2.x-SettingUpaLocalCopyofOpenFacesDemoApplication"></a>Setting Up a Local Copy
    of OpenFaces Demo Application</h4>

<p>The binary and source distribution of OpenFaces demo application can be found in the <a
        href="http://www.openfaces.org/downloads/" class="external-link" rel="nofollow">OpenFaces downloads page</a>.
    There are two versions of the demo, both having the same functionality but based on different view technologies: the
    Facelets-based, and the JSP-based one. The demo package is bundled with JSF RI 1.2 (aka Mojarra 1.2). OpenFaces demo
    can run on Tomcat 6.0 application server without any changes. Running on other servers might require a different set
    of libraries and appropriate changes in web.xml (this mostly concerns the cases when other JSF implementation is
    bundled with a particular server).</p>

<p>To run OpenFaces demo on the local machine, follow these steps:</p>
<ol>
    <li>Unzip <tt>OpenFaces-&lt;version&gt;</tt><tt>
        <del>demo-facelets.zip</del>
    </tt> or <tt>OpenFaces&lt;version&gt;-demo-jsp.zip</tt> for a Facelets or JSP version of the demo respectively.
    </li>
    <li>Copy <tt>openfaces-demo-facelets.war</tt> (or <tt>openfaces-demo-jsp.war</tt> for a JSP version) to the <tt>webapps</tt>
        folder of the Tomcat 6.0.x server.
    </li>
    <li>Run the Tomcat server.</li>
    <li>In your browser, open <tt><a href="http://ServerName:PortNumber/openfaces-demo-facelets/" class="external-link"
                                     rel="nofollow">http://ServerName:PortNumber/openfaces-demo-facelets/</a></tt> (or
        <tt>...openfaces-demo-jsp</tt> for a JSP version of the demo).
    </li>
</ol>
</div>