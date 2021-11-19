<div class="wiki-content" style="margin-right:10px;">
<!-- wiki content -->
<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#Index2.x-Overview">Overview</a></li>
        <li><a href="#Index2.x-SupportedEnvironments">Supported Environments</a></li>
        <ul>
            <li><a href="#Index2.x-SupportedBrowsers">Supported Browsers</a></li>
            <li><a href="#Index2.x-JDKVersions">JDK Versions</a></li>
            <li><a href="#Index2.x-JSFVersions">JSF Versions</a></li>
            <li><a href="#Index2.x-ApplicationServers">Application Servers</a></li>
            <li><a href="#Index2.x-FaceletsFrameworkSupport">Facelets Framework Support</a></li>
            <li><a href="#Index2.x-JSR168PortletsSupport">JSR-168 Portlets Support</a></li>
            <li><a href="#Index2.x-JBossRichFacesSupport">JBoss RichFaces Support</a></li>
            <li><a href="#Index2.x-JBossSeamFrameworkSupport">JBoss Seam Framework Support</a></li>
        </ul>
        <li><a href="#Index2.x-DocumentationConventions">Documentation Conventions</a></li>
        <li><a href="#Index2.x-KnownIssues">Known Issues</a></li>
        <ul>
            <li><a href="#Index2.x-Portletsrelated">Portlets-related</a></li>
            <li><a href="#Index2.x-JBossSeamrelated">JBoss Seam-related</a></li>
            <li><a href="#Index2.x-JBossRichFacesrelated">JBoss RichFaces-related</a></li>
        </ul>
    </ul>
</div>
<p>TOCEND<br>
    The OpenFaces Developer's Guide consists of the following:</p>
<ul>
    <li>Documentation Home (this document) providing the overview, supported environments and general
        characteristics of the OpenFaces components.
    </li>
    <li><a href="/display/OF/Installation+and+Configuration+2.x" title="Installation and Configuration 2.x">Installation
        and Configuration</a> providing getting-started information, installation steps, usage and
        OpenFaces-specific application context parameters.
    </li>
    <li><a href="/display/OF/Common+Concepts+2.x" title="Common Concepts 2.x">Common Concepts</a> introductory
        material, which describes the main aspects of OpenFaces design, information common for all components, and
        it gives you the general understanding of the OpenFaces library.
    </li>
    <li><a href="/display/OF/Components+Index+2.x" title="Components Index 2.x">Components Index</a> listing all the
        OpenFaces components with their short descriptions and screenshots.
    </li>
    <li>Documentation on individual OpenFaces components describing their features, configuration, and code samples
        (see the sidebar for the components list).
    </li>
    <li>Documentation on the OpenFaces <a href="/display/OF/Ajax+Framework+2.x" title="Ajax Framework 2.x">Ajax
        Framework</a> providing the information on the Ajax support features and the Ajax related configuration
        settings.
    </li>
    <li>Documentation on the OpenFaces <a href="/display/OF/Validation+Framework+2.x"
                                          title="Validation Framework 2.x">Validation Framework</a> providing the
        overview, features, configuration, detailed API description, and code samples.
    </li>
</ul>


<h4><a name="Index2.x-Overview"></a>Overview</h4>

<p>The OpenFaces library includes an extended set of JSF components for building rich Web user interfaces and a
    validation framework that shifts the traditional JSF validation logic to the client side.</p>

<p>The standard JSF UI components are not enough to create a feature-rich and responsive Web application. The
    OpenFaces library extends this set with such advanced components as <cite>DataTable</cite>,
    <cite>TreeTable</cite>, <cite>Calendar</cite>, <cite>DateChooser</cite>, <cite>Chart</cite>,
    <cite>TwoListSelection</cite>
    (and many others) and provides richer client-side functionality for them. Thanks to such features as Ajax
    support and keyboard navigation, the OpenFaces library not only simplifies development of Web applications but
    as a result, makes them highly interactive and user-friendly.</p>

<p>With the OpenFaces validation framework, you can now use standard JSF validators on the client side by assigning
    them to any input component, both from JSF and OpenFaces library. Or, by the same token, use additionally
    provided OpenFaces validators that work equally well on the client and server side. The OpenFaces validation
    framework supports a variety of usage scenarios where data should be validated, ensuring that validation rules
    are met and data types are correct already on the client, promptly notifying the user of any possible errors. In
    addition, it provides a flexible mechanism to configure the default validation errors presentation in many
    different ways.</p>

<h4><a name="Index2.x-SupportedEnvironments"></a>Supported Environments</h4>


<h5><a name="Index2.x-SupportedBrowsers"></a>Supported Browsers</h5>

<p>All the OpenFaces components support the latest versions of the following browsers:</p>
<ul>
    <li>Microsoft Internet Explorer (6.0 and later)</li>
    <li>Mozilla Firefox (3.6 and later)</li>
    <li>Opera (10.5 and later)</li>
    <li>Apple Safari (5.0 and later)</li>
    <li>Google Chrome</li>
</ul>


<p>The OpenFaces components operate well in quirks and standards-compliant browser modes. Please also note that the
    OpenFaces library requires enabled JavaScript in the client browser.</p>

<h5><a name="Index2.x-JDKVersions"></a>JDK Versions</h5>

<p>The OpenFaces components require JDK 1.5 or later on the server.</p>

<h5><a name="Index2.x-JSFVersions"></a>JSF Versions</h5>

<p>The OpenFaces library requires the JavaServer Faces implementation conforming to the specification version 1.2.
    The current version of the OpenFaces components has been tested with the following JSF implementations: Apache
    MyFaces 1.2.3 and Sun JSF Reference Implementation aka Mojarra version 1.2.12.</p>

<h5><a name="Index2.x-ApplicationServers"></a>Application Servers</h5>

<p>The current version of OpenFaces has been tested to work with the following application servers:</p>
<ul>
    <li>Apache Tomcat 6.0</li>
    <li>IBM WebSphere Application Server 6.0 -6.1</li>
    <li>Bea WebLogic Server 9.2</li>
    <li>JBoss Application Server 4.0 - 4.2</li>
    <li>GlassFish</li>
    <li>Jetty 6.1.x</li>
</ul>


<h5><a name="Index2.x-FaceletsFrameworkSupport"></a>Facelets Framework Support</h5>

<p>The OpenFaces components can be used not only with JSP, but also with the Facelets framework. Facelets is a view
    technology that can be used instead of JSP to build JSF applications. The way of defining a OpenFaces
    component's attributes for use in Facelets is the same as for JSP. All examples given in this documentation are
    applicable to both JSP and Facelets. OpenFaces components have been tested to work with Facelets version
    1.1.14.</p>

<h5><a name="Index2.x-JSR168PortletsSupport"></a>JSR-168 Portlets Support</h5>

<p>The OpenFaces library can be used to develop JSR-168 Portlets. Portlets are Web components designed to be managed
    and displayed in Web portals. The current version of the OpenFaces components has been tested to work with the
    following portal servers:</p>
<ul class="alternate" type="square">
    <li>JBoss Portal 2.4.x and 2.6.x</li>
    <li>Liferay Portal 4.2.1</li>
    <li>Jetspeed 2.0 Enterprise Portal</li>
</ul>


<h5><a name="Index2.x-JBossRichFacesSupport"></a>JBoss RichFaces Support</h5>

<p>The OpenFaces components are compatible with the RichFaces library, including its Ajax subsystem (formerly known
    as Ajax4jsf), and its components. The OpenFaces components have been tested to work with RichFaces version
    3.3.</p>

<p>Please note that you should wrap an input component with the <cite>Message</cite> component and
    <cite>Messages</cite> component into the <u>&lt;a4j:outputPanel&gt;</u> tag in order to make OpenFaces
    validation framework features work properly if you reload an input component with RichFaces.</p>

<p>When reloading the <cite>DataTable</cite> or <cite>TreeTable</cite> components with RichFaces (e.g. using <u>&lt;a4j:support&gt;</u>
    tag), the contents of the <b>"above"</b> and <b>"below"</b> facets are not reloaded. In order to reload a <cite>DataTable</cite>
    or <cite>TreeTable</cite> with their <b>"above"</b> and <b>"below"</b> facets, it should be wrapped into the <u>
        &lt;a4j:outputPanel&gt;</u> tag, and that panel should be reloaded instead.</p>

<h5><a name="Index2.x-JBossSeamFrameworkSupport"></a>JBoss Seam Framework Support</h5>

<p>The OpenFaces components are fully compatible with the JBoss Seam framework. The OpenFaces components have been
    tested to work with JBoss Seam version 2.0.</p>

<h4><a name="Index2.x-DocumentationConventions"></a>Documentation Conventions</h4>

<p>The documentation on the OpenFaces components uses the following markup conventions:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Element name</th>
            <th class="confluenceTh"> Example</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Class names</td>
            <td class="confluenceTd"><tt>java.util.Date</tt></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Attribute and property names</td>
            <td class="confluenceTd"><b>onclick</b></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Value constants</td>
            <td class="confluenceTd"><i>ajax</i></td>
        </tr>
        <tr>
            <td class="confluenceTd"> UI elements</td>
            <td class="confluenceTd"><i><u>Add All</u></i></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Component names</td>
            <td class="confluenceTd"><cite>TreeTable</cite></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Tag names</td>
            <td class="confluenceTd"><u>&lt;o:dynamicImage&gt;</u></td>
        </tr>
        </tbody>
    </table>
</div>

<p>Please also note that whenever "list" and "collection" terms are used, <tt>java.util.List</tt> and <tt>java.util.Collection</tt>
    are meant.</p>

<h4><a name="Index2.x-KnownIssues"></a>Known Issues</h4>

<p>This section contains known issues that are not specific to any particular OpenFaces component. You can also find
    component-specific known issues in the appropriate section of component's documentation.</p>

<h5><a name="Index2.x-Portletsrelated"></a>Portlets-related</h5>

<ul class="alternate" type="square">
    <li>When you use JBoss Portal and "client" state saving method, Ajax does not work properly after page reload.
    </li>
    <li>Ajax does not work on Jetspeed-2 Enterprise Portal server with Apache Portals JSF Bridge if you use the
        "server" state saving method and MyFaces 1.1.3 - 1.1.5. Using MyFaces 1.1.1 or switching to Apache MyFaces
        Portlet bridge fixes this problem.
    </li>
</ul>


<h5><a name="Index2.x-JBossSeamrelated"></a>JBoss Seam-related</h5>

<ul class="alternate" type="square">
    <li>JBoss Seam's validation presentation components (s:decorate and s:message) don't work on the client side.
    </li>
    <li>JBoss Seam's validate and validateAll components don't work on the client side.</li>
</ul>


<h5><a name="Index2.x-JBossRichFacesrelated"></a>JBoss RichFaces-related</h5>

<ul class="alternate" type="square">
    <li>RichFaces SuggestionBox cannot be used inside rows of the OpenFaces DataTable component. Note the you can
        still use the SuggestionBox component in DataTable's "header", "footer", "above", "below" facets.
    </li>
</ul>
</div>