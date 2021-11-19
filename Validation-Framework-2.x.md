<p>TOCSTART</p>

<div>
    <ul>
        <li><a href="#ValidationFramework2.x-Introduction">Introduction</a></li>
        <li><a href="#ValidationFramework2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#ValidationFramework2.x-Benefits">Benefits</a></li>
        <li><a href="#ValidationFramework2.x-GettingStartedwithClientSideValidation">Getting Started with Client-Side
            Validation</a></li>
        <li><a href="#ValidationFramework2.x-HowtheValidationFrameworkWorks">How the Validation Framework Works</a></li>
        <li><a href="#ValidationFramework2.x-ConfiguringComponentsforClientSideValidation">Configuring Components for
            Client-Side Validation</a></li>
        <ul>
            <li><a href="#ValidationFramework2.x-Applicationwide">Application-wide</a></li>
            <li><a href="#ValidationFramework2.x-Formwide">Form-wide</a></li>
            <li><a href="#ValidationFramework2.x-Percomponent">Per-component</a></li>
        </ul>
        <li><a href="#ValidationFramework2.x-SupportedValidatorsandConverters">Supported Validators and Converters</a>
        </li>
        <li><a href="#ValidationFramework2.x-ConfiguringValidationErrorPresentation">Configuring Validation Error
            Presentation</a></li>
        <ul>
            <li><a href="#ValidationFramework2.x-CustomizingValidationMessages">Customizing Validation Messages</a></li>
        </ul>
        <li><a href="#ValidationFramework2.x-ValidationTriggering">Validation Triggering</a></li>
        <li><a href="#ValidationFramework2.x-ValidatedComponentsSet">Validated Components Set</a></li>
        <li><a href="#ValidationFramework2.x-OpenFacesValidationFrameworkAPI">OpenFaces Validation Framework API</a>
        </li>
        <ul>
            <li><a href="#ValidationFramework2.x-ApplicationSettings">Application Settings</a></li>
            <li><a href="#ValidationFramework2.x-ClientValidationSupportComponent">ClientValidationSupport Component</a>
            </li>
            <li><a href="#ValidationFramework2.x-ComponentAttributes">Component Attributes</a></li>
            <li><a href="#ValidationFramework2.x-ValidationErrorMessageComponent">Validation Error Message Component</a>
            </li>
            <ul>
                <li><a href="#ValidationFramework2.x-FloatingIconMessage">FloatingIconMessage</a></li>
            </ul>
            <li><a href="#ValidationFramework2.x-ClientSideComponentValue">Client-Side Component Value</a></li>
            <li><a href="#ValidationFramework2.x-ClientSideAPI">Client-Side API</a></li>
            <ul>
                <li><a href="#ValidationFramework2.x-validate">validate</a></li>
                <li><a href="#ValidationFramework2.x-validateById">validateById</a></li>
                <li><a href="#ValidationFramework2.x-validateForm">validateForm</a></li>
                <li><a href="#ValidationFramework2.x-validateFormById">validateFormById</a></li>
                <li><a href="#ValidationFramework2.x-validateEnclosingForm">validateEnclosingForm</a></li>
                <li><a href="#ValidationFramework2.x-submitWithoutValidation">submitWithoutValidation</a></li>
                <li><a href="#ValidationFramework2.x-resetFormValidation">resetFormValidation</a></li>
                <li><a href="#ValidationFramework2.x-resetFormValidationById">resetFormValidationById</a></li>
                <li><a href="#ValidationFramework2.x-resetEnclosingFormValidation">resetEnclosingFormValidation</a></li>
            </ul>
            <li><a href="#ValidationFramework2.x-OpenFacesValidators">OpenFaces Validators</a></li>
            <ul>
                <li><a href="#ValidationFramework2.x-org.openfaces.Custom">org.openfaces.Custom</a></li>
                <li>
                    <a href="#ValidationFramework2.x-org.openfaces.RegularExpression">org.openfaces.RegularExpression</a>
                </li>
                <li><a href="#ValidationFramework2.x-org.openfaces.EMail">org.openfaces.EMail</a></li>
                <li><a href="#ValidationFramework2.x-org.openfaces.URL">org.openfaces.URL</a></li>
                <li><a href="#ValidationFramework2.x-org.openfaces.Equal">org.openfaces.Equal</a></li>
                <li><a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a>
                </li>
                <li><a href="#ValidationFramework2.x-MessageParam">MessageParam</a></li>
            </ul>
            <li><a href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a></li>
        </ul>
        <li><a href="#ValidationFramework2.x-AnnotationbasedValidation">Annotation-based Validation</a></li>
        <ul>
            <li><a href="#ValidationFramework2.x-ServersideAnnotationbasedValidation">Server-side Annotation-based
                Validation</a></li>
            <li><a href="#ValidationFramework2.x-ClientsideAnnotationbasedValidation">Client-side Annotation-based
                Validation</a></li>
            <li><a href="#ValidationFramework2.x-ValidateAllComponent">ValidateAll Component</a></li>
        </ul>
    </ul>
</div>
<p>TOCEND</p>
<p><br>
    <a href="http://openfaces.org/demo/validators/" class="external-link" rel="nofollow">Online Demo</a></p>

<h4><a name="ValidationFramework2.x-Introduction"></a>Introduction</h4>


<p>The OpenFaces validation framework is designed to compensate for lack of explicit and full support for client-side
    validation in JSF. In essence, it shifts the server-side validation logic of standard JSF validators to the client
    side.

<h4><a name="ValidationFramework2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#ValidationFramework2.x-ConfiguringComponentsforClientSideValidation">Client-side support for standard
        JSF validators and converters</a></li>
    <li><a href="#ValidationFramework2.x-Applicationwide">One single step to enable client-side validation in the whole
        application</a></li>
    <li><a href="#ValidationFramework2.x-ConfiguringValidationErrorPresentation">Configurable validation error
        presentation</a></li>
    <li><a href="#ValidationFramework2.x-ValidationTriggering">Flexible validation triggering</a></li>
    <li><a href="#ValidationFramework2.x-CustomizingValidationMessages">Flexible customization of validation
        messages</a></li>
    <li><a href="#ValidationFramework2.x-OpenFacesValidators">Set of additional validators (both client and server
        side)</a></li>
    <li><a href="#ValidationFramework2.x-ConfiguringValidationErrorPresentation">Default presentation for the
        server-side validation errors</a></li>
    <li><a href="#ValidationFramework2.x-org.openfaces.Custom">Support for custom validation logic</a></li>
    <li><a href="#ValidationFramework2.x-AnnotationbasedValidation">Annotation-based validation</a></li>
</ul>


<h4><a name="ValidationFramework2.x-Benefits"></a>Benefits</h4>

<p>In the standard JSF validation routine, user-entered data is validated on the server side by the validators and
    converters assigned to an input field. If either fails, the page is re-rendered back to the client to display
    validation errors to the user. The OpenFaces validation framework allows you to validate data on the client side
    before a page with invalid data is submitted, thus, minimizing server round-trips and enhancing user experience.
    With almost zero configuration, you can shift the standard JSF validation to the client side, preserving both logic
    and visual presentation of validation errors.</p>

<p>The OpenFaces validation framework allows you to customize presentation of validation errors. Instead of using simple
    labels as standard HTMLMessage(s) do, with OpenFaces, you can change a CSS of the input component with an invalid
    value or show a special "error" icon over the component.</p>

<p>There is no need to track all the validation checks and ensure there is an appropriate component to display the
    error. The OpenFaces validation framework&nbsp;provides default validation presentation for both client-side and
    server-side validation. If validation fails, you can be sure this will be displayed on the page.</p>

<p>To cover various validation scenarios, the OpenFaces validation framework allows you to choose which components to
    validate and when to validate them.</p>

<p>IGNORESTART<br>
    You can enable client-side validation in your existing Web application in one simple step, and it will be
    automatically generated for the existing server-side validation.</p>

<p>The OpenFaces framework enables you to configure validation process and error presentation in greater detail. <font
        color="red">For instance, ...</font>Besides, the validation process can be independently controlled for each
    single form within a page. </p>

<p>If standard JSF validation messages are not enough, you can use a special component supplied with the OpenFaces
    validation framework. By using it, you can visually highlight a component with an invalid value by modifying the
    component's CSS class or adding a floating icon with a mark next to it.</p>

<p>Also, the validation framework provides a way to trigger validation for any input data by using a predefined
    JavaScript function not only before the form submission but in any other suitable situation (for instance, on firing
    the <b>onchange</b> event).</p>

<p>JSF validators provide many common validation checks, but still not all that are typically needed in Web applications
    (like URL, email-address, double password or pattern-based input). The OpenFaces validation framework fills up this
    gap by introducing a set of additional validators and converters. What's more, you can easily assign client-side
    validators to any input components (both standard JSF and
    OpenFaces) in existing or newly developed forms.<br>
    IGNOREEND</p>

<h4><a name="ValidationFramework2.x-GettingStartedwithClientSideValidation"></a>Getting Started with Client-Side
    Validation</h4>

<p></p>

<p>An existing JSF application can be configured to perform all input data validation on the client side in these simple
    steps:</p>

<p>1. Attach the OpenFaces library to your project by following the instructions in the <a
        href="https://github.com/TeamDev-Ltd/OpenFaces/wiki/Installation+and+Configuration+2.x#InstallationandConfiguration2.x-Installation">Installation</a>
    section.</p>

<p>2. Set the application-scope context parameter <b>org.openfaces.validation.clientValidation</b> to <i>"onSubmit"</i>
    in web.xml. This instructs the OpenFaces validation framework to use client-side validation for the whole
    application.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;web-app&gt;
...
&lt;context-param&gt;
    &lt;param-name&gt;org.openfaces.validation.clientValidation&lt;/param-name&gt;
    &lt;param-value&gt;onSubmit&lt;/param-value&gt;
&lt;/context-param&gt;
...
&lt;/web-app&gt;
</pre>
    </div>
</div>
<p>As a result, client-side validation will be triggered before any form submission. In case of a&nbsp;validation error,
    a corresponding message will be displayed just like it is for server-side validation, but without any round-trips to
    the server.</p>

<p>Furthermore, you can configure client-side validation in a fine-grained way on a <a
        href="#ValidationFramework2.x-Formwide">form</a> and <a
        href="#ValidationFramework2.x-Percomponent">component</a> level, use <a
        href="#ValidationFramework2.x-FloatingIconMessage">alternative ways&nbsp;of&nbsp;error presentation</a> for
    failed validation, add <a href="#ValidationFramework2.x-OpenFacesValidators">OpenFaces validators</a>, and customize
    <a href="#ValidationFramework2.x-CustomizingValidationMessages">validation messages</a>.</p>

<h4><a name="ValidationFramework2.x-HowtheValidationFrameworkWorks"></a>How the Validation Framework Works</h4>

<p>When client-side validation is turned on for a specific set of components, the components become ready to be
    validated on the client side. The validation process can be initiated in two ways: "automatic" - when all the
    components are validated before page submission, and "on demand" - when validation is invoked manually by the
    developer, from JavaScript code.</p>

<p>The set of components to be validated, the logic for automatic validation triggering, and error messages can be
    additionally configured to suit the logic of the most sophisticated pages.</p>

<p>The basics of the OpenFaces validation framework can be summarized as follows:</p>
<ul class="alternate" type="square">
    <li>A client-side validator is added for each validator and converter from the <a
            href="#ValidationFramework2.x-SupportedValidatorsandConverters">supported set</a>. The set of affected
        components is determined based on the <a href="#ValidationFramework2.x-Applicationwide">application-wide</a>, <a
                href="#ValidationFramework2.x-Formwide">form-wide</a> and <a
                href="#ValidationFramework2.x-Percomponent">per-component</a> configuration.

        <blockquote>
            <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
            Configuration settings are applied hierarchically. That is, the component-level validation
            configuration takes precedence over form-wide settings, while form-wide configuration prevails
            over application-wide settings.
        </blockquote>


    </li>
    <li>The OpenFaces validation framework automatically changes rendering of the standard HTML <cite>Message</cite> and
        <cite>Messages</cite> components so that they are able to display messages of client-side validation. You can
        also configure OpenFaces-specific validation presentation to show validation errors to the user. If no component
        to display validation errors is found, the default validation error presentation (<a
                href="#ValidationFramework2.x-FloatingIconMessage">FloatingIconMessage</a>) is automatically used.
    </li>
    <li>Depending on the settings of the <a href="#ValidationFramework2.x-Applicationwide">application-wide</a>, <a
            href="#ValidationFramework2.x-Formwide">form-wide</a> and <a href="#ValidationFramework2.x-Percomponent">per-component</a>
        configuration, client-side validation can be automatically triggered before every page submission
        (<i>"onSubmit"</i> value). It can also be configured (<i>"onDemand"</i> value) so that it becomes the
        responsibility of a developer to trigger validation from JavaScript by using the&nbsp;<a
                href="#ValidationFramework2.x-ClientSideAPI">Client-Side API</a>. Individual components can be <a
                href="#ValidationFramework2.x-ComponentAttributes">excluded</a> from automatic on-submit validation.

        <blockquote>
            <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
            The logic of a client-side validator is equivalent to the corresponding server-side validator or
            converter. That is, if validation is passed for a given component on the client side, the
            validation and conversion will pass on the server side for this component, too.
        </blockquote>

    </li>
    <li>If a validator fails during component validation, a corresponding message is displayed by the available
        validation presentation component. The page is submitted only if all the validators pass successfully;
        otherwise, the page submission is blocked.
    </li>
</ul>


<h4><a name="ValidationFramework2.x-ConfiguringComponentsforClientSideValidation"></a>Configuring Components for
    Client-Side Validation</h4>

<p>There are three levels&nbsp;on which server-to-client validator porting can be configured: application-wide,
    form-wide, and per-component. Note that lower-level configuration settings take precedence. If validation is not
    configured on some level, it defaults to the higher-level configuration. </p>

<h5><a name="ValidationFramework2.x-Applicationwide"></a>Application-wide</h5>

<p>Configured by the <b>org.openfaces.validation.clientValidation</b> application-scope context parameter in web.xml.
    For more information, see the section <a href="#ValidationFramework2.x-ApplicationSettings">Application
        Settings </a>. </p>

<p>These settings affect all the components on all pages within the application. You may want to fine-tune validation
    settings for specific pages by using <a href="#ValidationFramework2.x-Formwide">form-wide</a> and <a
            href="#ValidationFramework2.x-Percomponent">per-component</a> settings.</p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    It is possible to submit a form without validation (see the section <a
        href="#ValidationFramework2.x-ClientSideAPI">Client-Side API</a>) and exclude a&nbsp;particular
    component from the validation lifecycle (see the section <a
            href="#ValidationFramework2.x-ComponentAttributes">Component Attributes</a>)
</blockquote>


<h5><a name="ValidationFramework2.x-Formwide"></a>Form-wide</h5>

<p>Configured by adding the <cite>ClientValidationSupport</cite> component to the form. For more information, see the
    section <a href="#ValidationFramework2.x-ClientValidationSupportComponent">ClientValidationSupport
        Component</a>.</p>

<p>Affected are the components within the form to which the <cite>ClientValidationSupport</cite> component is added.
    This allows you to specify form-specific client-side validation configuration.</p>

<h5><a name="ValidationFramework2.x-Percomponent"></a>Per-component</h5>

<p>Configured by specifying the component attributes. See the section <a
        href="#ValidationFramework2.x-ComponentAttributes">Component Attributes</a>.</p>

<p>Only the component is affected. Can be used to exclude the component from validation.</p>

<h4><a name="ValidationFramework2.x-SupportedValidatorsandConverters"></a>Supported Validators and Converters</h4>

<p>On the client side, the OpenFaces validation framework supports all the <a
        href="#ValidationFramework2.x-OpenFacesValidators">OpenFaces Validators</a> as well as the following standard
    JSF validators:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Name</th>
            <th class="confluenceTh"> Tag</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Required value</td>
            <td class="confluenceTd"> No special tag, the <font color="#ffa500">required</font> attribute equals to <i>"true"</i>
                for an input component.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"> Double Range Validator</td>
            <td class="confluenceTd"><u>&lt;f:validateDoubleRange&gt;</u></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Long Range Validator</td>
            <td class="confluenceTd"><u>&lt;f:validateLongRange&gt;</u></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Length Validator</td>
            <td class="confluenceTd"><u>&lt;f:validateLength&gt;</u></td>
        </tr>
        </tbody>
    </table>
</div>

<p>The following standard JSF converters are supported:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Name</th>
            <th class="confluenceTh"> Tag</th>
        </tr>
        <tr>
            <td class="confluenceTd"> Integer Converter</td>
            <td class="confluenceTd"></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Double Converter</td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Byte Converter</td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Short Converter</td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"> Float Converter</td>
            <td class="confluenceTd">&nbsp;</td>
        </tr>
        <tr>
            <td class="confluenceTd"> DateTime Converter</td>
            <td class="confluenceTd"><u>&lt;f:convertDateTime&gt;</u></td>
        </tr>
        <tr>
            <td class="confluenceTd"> Number Converter</td>
            <td class="confluenceTd"><u>&lt;f:convertNumber&gt;</u></td>
        </tr>
        </tbody>
    </table>
</div>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    In the current version, the <cite>ConvertDateTime</cite> component can validate dates on the client side
    only in the English locale format.
</blockquote>


<p><br class="atl-forced-newline">
    We are continuously extending the set of supported validators. Please <a href="http://www.openfaces.org/support/"
                                                                             class="external-link" rel="nofollow">let us
        know</a> if you feel that other validators or converters should be supported by the OpenFaces validation
    framework.</p>

<h4><a name="ValidationFramework2.x-ConfiguringValidationErrorPresentation"></a>Configuring Validation Error
    Presentation</h4>

<p>The OpenFaces validation framework provides an alternative way to present validation messages to the user: by using&nbsp;the
    <cite>FloatingIconMessage</cite> component.&nbsp;It displays an image over an invalid
    component and applies a CSS style to it. See <a
            href="#ValidationFramework2.x-FloatingIconMessage">FloatingIconMessage</a> for details. This kind of error
    messaging does not affect the page layout and, therefore, can be used as default validation error presentation. That
    is, when no standard HTML messages are found to display a client validation message, the
    <cite>FloatingIconMessage</cite> is automatically added to the component.</p>

<p>If there are no components to present validation messages to the user, all validation messages are displayed with the
    <cite>FloatingIconMessage</cite> component. This feature is turned on even if there is no client-side validation.
    You can specify whether to use default validation presentation or not by using the <b>org.openfaces.validation.useDefaultServerPresentation</b>
    and <b>org.openfaces.validation.useDefaultClientPresentation</b> application context parameters. These parameters
    should be specified in web.xml and by default are set to <i>"true"</i> (for more details, see the <a
            href="#ValidationFramework2.x-ApplicationSettings">Application Settings</a> section). These parameters also
    can be used for a certain form. To define whether or not to use default validation presentation for the form, you
    should specify the <b>useDefaultServerValidationPresentation</b> and <b>useDefaultClientValidationPresentation</b>
    attributes for the <cite>ClientValidationSupport</cite> component (for more details, see the <a
            href="#ValidationFramework2.x-ClientValidationSupportComponent">ClientValidationSupport Component</a>
    section).</p>

<p>By default, validation messages in the entire application are displayed with the <cite>FloatingIconMessage</cite>
    component. You can specify a different component for default validation presentation with the <b>org.openfaces.validation.defaultPresentationClass</b>
    application context parameter. In this parameter, you should define a fully-qualified class name of the component
    that will be used for default validation presentation and that extends the UIMessage class. For more details, see
    the <a href="#ValidationFramework2.x-ApplicationSettings">Application Settings</a> section.</p>

<p>You can also specify a component for default validation presentation for a particular form. In this case, you should
    define the component which is used for default presentation as a child tag for the
    <cite>ClientValidationSupport</cite> component (for more details, see the <a
            href="#ValidationFramework2.x-ClientValidationSupportComponent">ClientValidationSupport Component</a>
    section).</p>

<h5><a name="ValidationFramework2.x-CustomizingValidationMessages"></a>Customizing Validation Messages</h5>

<p>Validation messages used by client-side validators and converters are the same as for the corresponding server-side
    validators. The messages used by OpenFaces validators can be configured either by message resource bundles <font
            color="red">by creating them/switching them/adding them to where?</font>, just like for standard JSF
    validators or as attributes of the validator tags. See the section <a
            href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for more
    details.</p>

<p>For the OpenFaces validators, you can define the summary and detail messages in place, as the corresponding validator
    attributes. For example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;o:validateCustom clientFunction=<span class="code-quote">"<span
        class="code-keyword">return</span> value.length&gt;0;"</span>
                   detail=<span class="code-quote">"field with id = \{0\} is required"</span>
                   summary=<span class="code-quote">"validation error"</span> /&gt;
</pre>
    </div>
</div>
<p>Default validator messages of the OpenFaces validators are listed below:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>      Validator ID      </pre></th>
            <th class="confluenceTh"> Default messages</th>
        </tr>
        <tr>
            <td class="confluenceTd"><cite>org.openfaces.Custom</cite></td>
            <td class="confluenceTd"> summary = Validation Error; detail = validation error in input '' {0}''</td>
        </tr>
        <tr>
            <td class="confluenceTd"><cite>org.openfaces.RegularExpression</cite></td>
            <td class="confluenceTd"> summary = Regex Validator Error; detail = '' {0}'': does not match regex</td>
        </tr>
        <tr>
            <td class="confluenceTd"><cite>org.openfaces.EMail</cite></td>
            <td class="confluenceTd"> summary = E-mail Validator Error; detail = '' {0}'': not a valid e-mail</td>
        </tr>
        <tr>
            <td class="confluenceTd"><cite>org.openfaces.URL</cite></td>
            <td class="confluenceTd"> summary = URL Validator Error; detail = '' {0}'': not a valid URL</td>
        </tr>
        <tr>
            <td class="confluenceTd"><cite>org.openfaces.Equal</cite></td>
            <td class="confluenceTd"> summary = Equal Validator Error; detail = '' {0}'' must be equal to the '' {1}''
                (where {1} is the client id of the second input
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="ValidationFramework2.x-ValidationTriggering"></a>Validation Triggering</h4>

<p>When client-side validation is triggered for a specific set of components, all validators attached to these
    components are evaluated. If any validator fails, the failed validation results are shown using the available <a
            href="#ValidationFramework2.x-ConfiguringValidationErrorPresentation">messages component</a>.</p>

<p>Client-side validation can be triggered in one of the following ways:</p>
<ul>
    <li>Automatic (the <b>clientValidation</b> attribute is set to <i>"onSubmit"</i>) - Validation is triggered before
        any form submission. All the components on the form that have client-side validators are validated. If
        validation fails, the form is not submitted. You can submit a form without triggering the client-side validation
        by using the <tt>O$.submitWithoutValidation()</tt> function (see the section <a
                href="#ValidationFramework2.x-ClientSideAPI">Client-Side API</a> for more details). You can also exclude
        a particular component from automatic validation by setting the <b>clientValidation</b> attribute to <i>"onDemand"</i>.
    </li>
    <li>Manual (the <b>clientValidation</b> attribute is set to <i>"onDemand"</i>) - Validation is triggered from
        JavaScript code by using the validation <a href="#ValidationFramework2.x-ClientSideAPI">Client-Side API</a>.
        This way you can validate individual components or all the components on a form. You can use manual validation
        triggering whenever you want, no matter what other configuration is, provided that client-side validators are
        assigned to the components.
    </li>
</ul>


<h4><a name="ValidationFramework2.x-ValidatedComponentsSet"></a>Validated Components Set</h4>

<p>The client-side validators are assigned to a component, if all of the following conditions are true:</p>
<ul class="alternate" type="square">
    <li>Client-side validation is turned on for the component at the <a href="#ValidationFramework2.x-Percomponent">Per-component</a>,
        <a href="#ValidationFramework2.x-Formwide">Form-wide</a> or <a href="#ValidationFramework2.x-Applicationwide">Application-wide</a>
        levels and is not turned off at lower levels.
    </li>
    <li>The component is laid out on a form.</li>
    <li>The component implements the <tt>javax.faces.component.EditableValueHolder</tt> interface.</li>
    <li>The component's <b>rendered</b> attribute equals <i>"true"</i> in the render response phase (so it <font
            color="red">?</font> is actually rendered).
    </li>
</ul>


<p>See the section <a href="#ValidationFramework2.x-ClientSideComponentValue">Client-Side Component Value</a> for the
    description of how the validated value is retrieved for the component.</p>

<h4><a name="ValidationFramework2.x-OpenFacesValidationFrameworkAPI"></a>OpenFaces Validation Framework API</h4>


<h5><a name="ValidationFramework2.x-ApplicationSettings"></a>Application Settings</h5>

<p><a name="ValidationFramework2.x-org.openfaces.validation.clientValidation"></a><br>
    The <b>org.openfaces.validation.clientValidation</b> application-scope context parameter in web.xml file specifies
    the application-wide settings of the OpenFaces validation framework.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>   Values   </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><i>off</i></td>
            <td class="confluenceTd"> Client-side validation is turned off for the application. This is the default
                value.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>onDemand</i></td>
            <td class="confluenceTd"> Client-side validation is turned on for all the components within the application,
                but it is not triggered automatically. <a href="#ValidationFramework2.x-ClientSideAPI">Client-Side
                    API</a> should be used to trigger validation.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>onSubmit</i></td>
            <td class="confluenceTd"> Client-side validation is turned on for all the components within the application,
                and it is triggered automatically before each form submission.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p>The application-wide settings can be overridden on the <a
        href="#ValidationFramework2.x-ClientValidationSupportComponent">form-wide</a> and <a
        href="#ValidationFramework2.x-ComponentAttributes">per-component</a> levels.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;web-app&gt;
...
&lt;context-param&gt;
    &lt;param-name&gt;org.openfaces.validation.clientValidation&lt;/param-name&gt;
    &lt;param-value&gt;onSubmit&lt;/param-value&gt;
&lt;/context-param&gt;
...
&lt;/web-app&gt;
</pre>
    </div>
</div>
<p><a name="ValidationFramework2.x-useDefaultClientValidationPresentation"></a><br>
    The <b>org.openfaces.validation.useDefaultClientPresentation</b> application-scope context parameter in web.xml file
    specifies whether validatable components use the default presentation if no validation or conversion error
    presentation is set for these components. This property is relevant when client-side validation is turned on for the
    application.</p>

<p>Type: boolean</p>

<p>Values:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>  Values  </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><i>true</i></td>
            <td class="confluenceTd"> Default client-side validation presentation is turned on for all the components
                that don't have their own presentations (like <u>&lt;h:message&gt;</u>). <br class="atl-forced-newline">
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>false</i></td>
            <td class="confluenceTd"> Default client-side validation presentation is turned off for all the components
                that don't have their own presentations. Yet, if client-side validation is turned on, the components
                will be validated without any presentation. <br class="atl-forced-newline"></td>
        </tr>
        </tbody>
    </table>
</div>

<p>Default value: <i>"true"</i></p>

<p>The application-wide settings can be overridden at the <a
        href="#ValidationFramework2.x-ClientValidationSupportComponent">form-wide</a> and <a
        href="#ValidationFramework2.x-ComponentAttributes">per-component</a> levels.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;context-param&gt;
    &lt;param-name&gt;org.openfaces.validation.useDefaultClientPresentation&lt;/param-name&gt;
    &lt;param-value&gt;<span class="code-keyword">true</span>&lt;/param-value&gt;
&lt;/context-param&gt;
</pre>
    </div>
</div>
<p><a name="ValidationFramework2.x-useDefaultServerValidationPresentation"></a><br>
    The <b>org.openfaces.validation.useDefaultServerPresentation</b> application-scope context parameter in web.xml file
    specifies whether validatable components use the default presentation if no validation or conversion error
    presentation is set for these components or not. This property is relevant when client-side validation is turned off
    for the application.</p>

<p>Type: boolean</p>

<p>Values:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>   Values   </pre></th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><i>true</i></td>
            <td class="confluenceTd"> Default server-side validation presentation is turned on for all the components
                that do not have their own presentations (like <u>&lt;h:message&gt;</u>). <br
                        class="atl-forced-newline"></td>
        </tr>
        <tr>
            <td class="confluenceTd"><i>false</i></td>
            <td class="confluenceTd"> No default server-side validation presentation is provided, like it would without
                OpenFaces.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p>Default value: <i>"true"</i></p>

<p>The application-wide settings can be overridden at the <a
        href="#ValidationFramework2.x-ClientValidationSupportComponent">form</a> and <a
        href="#ValidationFramework2.x-ComponentAttributes">component</a> levels.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;context-param&gt;
    &lt;param-name&gt;org.openfaces.validation.useDefaultServerPresentation&lt;/param-name&gt;
    &lt;param-value&gt;<span class="code-keyword">true</span>&lt;/param-value&gt;
&lt;/context-param&gt;
</pre>
    </div>
</div>
<p><a name="ValidationFramework2.x-defaultValidationPresentationClass"></a><br>
    The <b>org.openfaces.validation.defaultPresentationClass</b> application-scope context parameter in web.xml file
    specifies a fully-qualified class name of the component that will be used for the default validation presentation
    component. The component should extend the <tt>UIMessage</tt> class. If this parameter is omitted, the <a
            href="#ValidationFramework2.x-FloatingIconMessage">FloatingIconMessage</a> is used as a default validation
    presentation component.<br>
    Parameters for the validation presentation component are specified as application-scope context parameters in the
    web.xml file with the name in the form: &lt;component class name without package&gt;.&lt;attribute name&gt;. For
    example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;!-- DEFAULT VALIDATION PRESENTATION CLASS PARAMETER --&gt;
&lt;context-param&gt;
    &lt;param-name&gt;org.openfaces.validation.defaultPresentationClass&lt;/param-name&gt;
    &lt;param-value&gt;org.openfaces.component.validation.FloatingIconMessage&lt;/param-value&gt;
&lt;/context-param&gt;

&lt;!-- DEFAULT VALIDATION PRESENTATION COMPONENT ATTRIBUTES CONFIGURATION --&gt;
&lt;context-param&gt;
    &lt;param-name&gt;FloatingIconMessage.style&lt;/param-name&gt;
    &lt;param-value&gt;background: red;&lt;/param-value&gt;
&lt;/context-param&gt;
</pre>
    </div>
</div>
<p><a name="ValidationFramework2.x-ClientValidationSupport"></a></p>

<h5><a name="ValidationFramework2.x-ClientValidationSupportComponent"></a>ClientValidationSupport Component</h5>

<p>The <cite>ClientValidationSupport</cite> component provides configuration of client-side validation for the enclosing
    form.</p>

<p>Tag: <u>&lt;o:clientValidationSupport&gt;</u></p>

<p>Example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id="form1&gt;
...
    &lt;o:clientValidationSupport
            clientValidation=<span class="code-quote">"onSubmit"</span>
            useDefaultClientValidationPresentation=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span>
            useDefaultServerValidationPresentation=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span>&gt;
        &lt;o:floatingIconMessage showDetail=<span class="code-quote">"<span class="code-keyword">true</span>"</span> showSummary=<span
            class="code-quote">"<span class="code-keyword">true</span>"</span> style=<span class="code-quote">"background: red;"</span>/&gt;
    &lt;/o:clientValidationSupport&gt;
...
&lt;/form&gt;
</pre>
    </div>
</div>
<p>The <cite>ClientValidationSupport</cite> component can contain the default validation presentation component as a
    child defined inside. In this case, the defined presentation component will override the application's <a
            href="#ValidationFramework2.x-defaultValidationPresentationClass">defaultValidationPresentationClass</a>
    component and will be used for the enclosing form to display validation or conversion errors.<br>
    Restrictions: It should be placed between the <u>&lt;form&gt;</u> and <u>&lt;/form&gt;</u> tags.</p>

<p>Attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>     Attribute name     </pre></th>
            <th class="confluenceTh"> <pre>  Type  </pre></th>
            <th class="confluenceTh"> <pre>EL support</pre></th>
            <th class="confluenceTh"> <pre>        Default value        </pre></th>
            <th class="confluenceTh"><pre>                  Description                   </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>clientValidation</b></td>
            <td class="confluenceTd"> ClientValidationEnum</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"> see the <a
                    href="#ValidationFramework2.x-org.openfaces.validation.clientValidation">corresponding</a>
                application property
            </td>
            <td class="confluenceTd"><i>"off"</i> means client-side validation is turned off for the
                components within a
                form. <br class="atl-forced-newline"> <i>"onDemand"</i> means client-side validation is turned on for
                the enclosing form, but it will not be automatically triggered. <a
                        href="#ValidationFramework2.x-ClientSideAPI">Client-Side API</a> should be used to trigger
                client-side validation. <br class="atl-forced-newline"> <i>"onSubmit"</i> means client-side validation
                is turned on for the enclosing form and it is automatically triggered on any form submission.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>useDefaultClientValidationPresentation</b></td>
            <td class="confluenceTd"> Boolean</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"> see the <a href="#ValidationFramework2.x-useDefaultClientValidationPresentation">corresponding</a>
                application property
            </td>
            <td class="confluenceTd"><i>"true"</i> means that in case no validation presentation component
                is found to
                display results of the client validation, the default validation presentation component is automatically
                added to each component with a client-side validator. <br class="atl-forced-newline"> <i>"false"</i>
                means that no presentation will be provided for components without any validation presentation
                components defined. Yet, client-side validation will trigger for these components.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>useDefaultServerValidationPresentation</b></td>
            <td class="confluenceTd"> Boolean</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"> see the <a href="#ValidationFramework2.x-useDefaultServerValidationPresentation">corresponding</a>
                application property
            </td>
            <td class="confluenceTd"><i>"true"</i> means that in case no validation presentation component
                is found to
                display results of the server-side validation, the default validation presentation component is
                automatically added to each component with a server-side validator. <br class="atl-forced-newline"> <i>"false"</i>
                means that no presentation will be provided for components without any validation presentation
                components defined. Yet, server-side validation will trigger for these components.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h5><a name="ValidationFramework2.x-ComponentAttributes"></a>Component Attributes</h5>

<p>To manually enable client-side validation
    for an individual component, you can use the <b>clientValidation</b> attribute by adding it to the component with
    the standard <u>&lt;f:attribute&gt;</u> nested tag. This attribute is of <tt>org.openfaces.renderkit.validation.validator.ClientValidationEnum</tt>
    type and accepts the following values:</p>
<ul>
    <li><i>"off"</i> - The component is excluded from the validation process, no matter how the validation is configured
        at the <a href="#ValidationFramework2.x-ApplicationSettings">application-wide</a> and <a
                href="#ValidationFramework2.x-ClientValidationSupportComponent">form-wide</a> levels.
    </li>
    <li><i>"onDemand"</i> - Client-side validation is turned on for the component, but the component is excluded from
        the validation on automatic validation triggering before the form submission. <a
                href="#ValidationFramework2.x-ClientSideAPI">Client-Side API</a> should be used to trigger validation
        explicitly for the component.
    </li>
    <li><i>"onSubmit"</i> - Client-side validation is turned on for the component and it is validated automatically
        before the form submission.
    </li>
</ul>


<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"testInput"</span> required=<span class="code-quote">"<span
        class="code-keyword">true</span>"</span> value=<span class="code-quote">"#{Bean.value}"</span>&gt;
    &lt;f:attribute name=<span class="code-quote">"clientValidation"</span> value=<span
            class="code-quote">"onDemand"</span>/&gt;
 &lt;/h:inputText&gt;
</pre>
    </div>
</div>

<h5><a name="ValidationFramework2.x-ValidationErrorMessageComponent"></a>Validation Error Message Component</h5>

<p>The OpenFaces validation framework provides an alternative way to present validation messages by using the <cite>FloatingIconMessage</cite>
    component.</p>

<h6><a name="ValidationFramework2.x-FloatingIconMessage"></a>FloatingIconMessage</h6>

<p><b>Tag:</b> <u>&lt;o:floatingIconMessage&gt;</u></p>

<p>The <cite>FloatingIconMessage</cite> component allows you to display a validation error of a validated component by
    changing its appearance and adding a floating icon over the component. A <cite>FloatingIconMessage</cite>
    does not change the page layout, so it can be added safely without raising any problems with the layout change. The
    validation error description will be shown through a standard HTML <b>title</b> attribute for the invalid component
    and floating icon.</p>

<p><cite>FloatingIconMessage</cite> is the default presentation component for failed validation if no application-wide
    <a href="#ValidationFramework2.x-defaultValidationPresentationClass">defaultValidationPresentationClass</a>
    parameter is specified or the <a href="#ValidationFramework2.x-ClientValidationSupport">ClientValidationSupport</a>
    component doesn't have the default presentation component declaration. This means that if no messages are configured
    for a component and no application- or form-wide validation presentation component is defined, the <cite>FloatingIconMessage</cite>
    will be automatically added for every component with client-side validators.</p>

<p>Example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"form1"</span>&gt;
...
    &lt;h:inputText id=<span class="code-quote">"requiredInput"</span> required=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span>/&gt;
    &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span> style=<span
            class="code-quote">"border: 2px solid red;"</span>/&gt;
...
&lt;/form&gt;
</pre>
    </div>
</div>
<p>Specific attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>      Attribute name      </pre></th>
            <th class="confluenceTh"> <pre>  Type  </pre></th>
            <th class="confluenceTh"> <pre>EL support</pre></th>
            <th class="confluenceTh"> <pre>Default value</pre></th>
            <th class="confluenceTh"><pre>        Description           </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>for</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"> required attribute</td>
            <td class="confluenceTd"> The id of the validated component. This attribute is required.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>id</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> no</td>
            <td class="confluenceTd">&nbsp;</td>
            <td class="confluenceTd"> The component identifier. This value must be unique within the closest parent
                component that is a named container.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>showDetail</b></td>
            <td class="confluenceTd"> boolean</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>true</i></td>
            <td class="confluenceTd"> Flag indicating whether the "detail" portion of displayed messages should be
                included in the description of the error.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>showSummary</b></td>
            <td class="confluenceTd"> boolean</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>false</i></td>
            <td class="confluenceTd"> Flag indicating whether the "summary" portion of displayed messages should be
                included in the description of the error.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>imageUrl</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"> URL to OpenFaces default icon message</td>
            <td class="confluenceTd"> URL to the image file that will be used to render the icon near the component in
                case of failed validation.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>offsetTop</b></td>
            <td class="confluenceTd"> int</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>-4</i></td>
            <td class="confluenceTd"> Vertical offset of the icon from the top of the invalid component.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>offsetLeft</b></td>
            <td class="confluenceTd"> int</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>-4</i></td>
            <td class="confluenceTd"> Horizontal offset of the icon from the leftmost side of the invalid component.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>noImage</b></td>
            <td class="confluenceTd"> Boolean</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> If set to <i>"true"</i>, the icon will not be used over the invalid component.
                Only the component's style will be changed. The validation message will be assigned to the component's
                <b>title</b> attribute.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>noStyle</b></td>
            <td class="confluenceTd"> Boolean</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> If set to <i>"true"</i>, no additional styles will be applied to the components to
                show the validation error.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>style</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>"background: #F8D3D4;"</i></td>
            <td class="confluenceTd"> Standard CSS style string with properties for
                presenting the component in case of failed validation.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>styleClass</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> Standard CSS class that will be applied to the component in case of failed
                validation. The class will be applied to the component in addition to its existing CSS style classes.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>binding</b></td>
            <td class="confluenceTd"> FloatingIconMessage</td>
            <td class="confluenceTd"> only EL</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> ValueExpression linking this component to a property in
                a backing bean.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h5><a name="ValidationFramework2.x-ClientSideComponentValue"></a>Client-Side Component Value</h5>

<p></p>

<p>The value of the component to validate during client-side validation is retrieved during validation triggering by
    following these rules:</p>
<ul>
    <li>If the component is represented by the element which tag name is "input", the component.value property is used
        as a value.
    </li>
    <li>If the component is represented by the element which tag name is "checkbox" or "radio", the value is <i>true</i>
        if the component is <em>checked</em> and <i>false</i> otherwise.
    </li>
    <li>If the component is represented by the element which tag name is "select" and the component type is
        "select-one", the collection of options will be obtained and the value of a selected option will be treated as
        the component value. So if there is no selected option, the value will be an empty string.
    </li>
    <li>If the component is represented by the element which tag name is "select" and the component type is
        "select-many", the collection of options will be obtained and the array of selected options will be treated as
        the component value. If there is no selected option, the value will be an empty string. If there is only one
        selected option, the array with the one element will be used as the component value.
    </li>
    <li>In all other cases, the component is treated as a container which accommodates other input elements. In the
        current version, only a group of the elements which can be <em>checked</em> is processed. For example, if the
        component is a layout table with radio buttons, the value of a selected radio button will be used as the value
        of the whole component.
    </li>
</ul>


<p></p>

<p>You can specify the value to be validated by client-side validation by providing a custom JavaScript function that
    will be called each time the framework needs to get the component value. You should provide a JavaScript code
    snippet returning the value of the component by using a standard <u>&lt;f:attribute&gt;</u> nested tag with the name
    <em>clientValueFunction</em>.</p>

<p>In the example below, the value of the component 'test1' will be returned as the value of the component 'test2'
    during the client-side validation.

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"test1"</span>/&gt;
  &lt;h:inputText id=<span class="code-quote">"test2"</span> &gt;
    &lt;f:attribute name=<span class="code-quote">"clientValueFunction"</span>
     value="<span class="code-keyword">return</span>
        document.getElementById('testForm:test1').value;" /&gt;
  &lt;/h:inputText&gt;
  ...
&lt;/form&gt;
</pre>
    </div>
</div>

<h5><a name="ValidationFramework2.x-ClientSideAPI"></a>Client-Side API</h5>

<p>The OpenFaces validation framework provides the following client-side functions that can be called from
    JavaScript.</p>

<h6><a name="ValidationFramework2.x-validate"></a>validate</h6>

<p>Function: <tt>O$.validate(component)</tt></p>

<p>Triggers all present client-side validators for the component represented by the DOM node which is specified in the
    <em>component</em> parameter. The value of the component is determined as described in the section <a
            href="#ValidationFramework2.x-ClientSideComponentValue">Client-Side Component Value</a>. Client-side
    validators corresponding to the server-side converters will be processed before other validators. If a
    converter-corresponding validator considers the value invalid, the
    following validators will not be processed, and
    only the conversion error message will be shown.</p>

<p><b>Parameters</b><br>
    <b>component</b> - A DOM node representing the component to validate.</p>

<p><b>Return value</b> - boolean, <i>"true"</i> if the component value is valid, <i>"false"</i> - otherwise.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"requiredInput"</span>
               required=<span class="code-quote">"<span class="code-keyword">true</span>"</span>
               onchange=<span class="code-quote">"O$.validate(<span class="code-keyword">this</span>);"</span>/&gt;
  &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span>
                         style=<span class="code-quote">"border: 2px solid red;"</span>/&gt;
  ...
&lt;/form&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-validateById"></a>validateById</h6>

<p>Function: <tt>O$.validateById(component_id)</tt></p>

<p>Triggers all present client-side validators for the component with the id specified in the <em>component_id</em>
    parameter. It is equivalent to finding the component by id and then invoking the <tt>O$.validate(component)</tt>
    function.</p>

<p><b>Parameters</b><br>
    <b>component_id</b> - String. A client-side JSF component's id that will be used to retrieve the DOM node
    representing the component on the client side. The DOM node will be validated.
</p>

<p><b>Return value</b> - boolean. <i>"true"</i> if the component value is valid, <i>"false"</i> - otherwise.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"requiredInput"</span> required=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> /&gt;
  &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span>
                         style=<span class="code-quote">"border: 2px solid red;"</span>/&gt;
  &lt;h:commandButton action=<span class="code-quote">"#{Bean.action}"</span>
                   onclick=<span class="code-quote">"O$.validateById('testForm:requiredInput');"</span>/&gt;
  ...
&lt;/form&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-validateForm"></a>validateForm</h6>

<p>Function: <tt>O$.validateForm(form)</tt></p>

<p>Triggers all present client-side validators for all the components within the form specified in the <em>form</em>
    parameter. It is equivalent to invoking the <tt>O$.validate(component)</tt> function for all the components within a
    form. In the
    current version, validation is triggered for all the components rendered on the server side and included into the
    response. If on the client side, the <b>visible</b> property is set to
    <i>"false"</i>, the validation will be triggered anyway.</p>

<p><b>Parameters</b><br>
    <b>form</b> - A DOM node representing the form to validate.</p>

<p><b>Return value</b> - boolean. <i>"true"</i> if all components within a specified form are valid, <i>"false"</i> - if
    there is even one invalid component within a form.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"requiredInput"</span> required=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> /&gt;
  &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span>
                         style=<span class="code-quote">"border: 2px solid red;"</span>/&gt;
  &lt;h:commandButton action=<span class="code-quote">"#{Bean.action}"</span>
     onclick=<span class="code-quote">"O$.validateForm(document.getElementById('testForm'));"</span>/&gt;
  ...
&lt;/form&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-validateFormById"></a>validateFormById</h6>

<p>Function: <tt>O$.validateFormById(form_id)</tt></p>

<p>Triggers all present client-side validators for all the components within the form whose id is specified in the <em>form_id</em>
    parameter. It is equivalent to invoking the <tt>O$.validate(component)</tt> function for all the components within
    the form.</p>

<p><b>Parameters</b><br>
    <b>form_id</b> - String. A client-side JSF form component's id that will be used to retrieve the DOM representing
    the form on the client side. This form will be validated.</p>

<p><b>Return value</b> - boolean. <i>"true"</i> if all components within a specified form are valid, <i>"false"</i> - if
    there is even one invalid component within a form.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"requiredInput"</span> required=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> /&gt;
  &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span>
                         style=<span class="code-quote">"border: 2px solid red;"</span>/&gt;
  &lt;h:commandButton action=<span class="code-quote">"#{Bean.action}"</span>
                   onclick=<span class="code-quote">"O$.validateFormById('testForm');"</span>/&gt;
  ...
&lt;/form&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-validateEnclosingForm"></a>validateEnclosingForm</h6>

<p>Function: <tt>O$.validateEnclosingForm(component)</tt></p>

<p>Triggers all present client-side validators for all the components within the form containing the component specified
    in the <em>component</em> parameter. It is equivalent to invoking the <tt>O$.validate(component)</tt> function for
    all the components within the form.</p>

<p><b>Parameters</b><br>
    <b>component</b> - A DOM node representing the component whose parent form is validated.</p>

<p><b>Return value</b> - boolean. <i>"true"</i> if all components within the form to which the specified component
    belongs are valid, <i>"false"</i> - if there is even one invalid component within the form.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"requiredInput"</span> required=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> /&gt;
  &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span>
                         style=<span class="code-quote">"border: 2px solid red;"</span>/&gt;
  &lt;h:commandButton action=<span class="code-quote">"#{Bean.action}"</span>
                   onclick=<span class="code-quote">"O$.validateEnclosingForm(<span class="code-keyword">this</span>);"</span>/&gt;
  ...
&lt;/form&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-submitWithoutValidation"></a>submitWithoutValidation</h6>

<p>Function: <tt>O$.submitWithoutValidation(component)</tt></p>

<p>Submits the form containing the component specified in the <em>component</em> parameter by skipping client-side
    validation triggering. Note that this only skips the client-side validation, and server-side validation will be
    performed anyway. This method might be useful in cases when a request should be sent to the server regardless of the
    state of client validation.</p>

<p><b>Parameters</b><br>
    <b>component</b> - A DOM node representing the component whose form is
    submitted.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
...
    &lt;h:inputText id=<span class="code-quote">"requiredInput"</span> required=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> /&gt;
    &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span> style=<span
            class="code-quote">"border: 2px solid red;"</span>/&gt;
    &lt;h:commandButton action=<span class="code-quote">"#{Bean.action}"</span>
                     onclick=<span class="code-quote">"O$.submitWithoutValidation(<span class="code-keyword">this</span>);"</span>/&gt;
...
&lt;/form&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-resetFormValidation"></a>resetFormValidation</h6>

<p>Function: <tt>O$.resetFormValidation(form)</tt></p>

<p>Resets all client-side validators and clears validation messages for all the input components within the form
    specified in the <b>form</b> parameter.</p>

<p><b>Parameters</b><br>
    <b>form</b> - A DOM node representing the form to reset validation.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"requiredInput"</span> required=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> /&gt;
  &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span>
                         style=<span class="code-quote">"border: 2px solid red;"</span>/&gt;
  &lt;h:commandButton value=<span class="code-quote">"Cancel"</span> action=<span class="code-quote">"back"</span>
     onclick=<span class="code-quote">"O$.resetFormValidation(document.getElementById('testForm'));"</span>/&gt;
  ...
&lt;/form&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-resetFormValidationById"></a>resetFormValidationById</h6>

<p>Function: <tt>O$.resetFormValidationById(formId)</tt></p>

<p>Resets all client-side validators and clears validation messages for all the input components within the form whose
    id is specified in the <b>form_id</b> parameter.</p>

<p><b>Parameters</b><br>
    <b>form_id</b> - String. A client-side JSF form component's id that will be used to retrieve the DOM representing
    the form on the client side. The validation will be reset for this form.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"requiredInput"</span> required=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> /&gt;
  &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span>
                         style=<span class="code-quote">"border: 2px solid red;"</span>/&gt;
  &lt;h:commandButton action=<span class="code-quote">"back"</span> value=<span class="code-quote">"Cancel"</span>
                   onclick=<span class="code-quote">"O$.resetFormValidationById('testForm');"</span>/&gt;
  ...
&lt;/form&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-resetEnclosingFormValidation"></a>resetEnclosingFormValidation</h6>

<p>Function: <tt>O$.resetEnclosingFormValidation(element)</tt></p>

<p>Resets all client-side validators and clears validation messages for all the input components within the form
    containing the component specified in the <b>component</b> parameter.</p>

<p><b>Parameters</b><br>
    <b>component</b> - A DOM node representing the component. The validation will be reset for the parent form of this
    component.</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;form id=<span class="code-quote">"testForm"</span>&gt;
  ...
  &lt;h:inputText id=<span class="code-quote">"requiredInput"</span> required=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> /&gt;
  &lt;o:floatingIconMessage <span class="code-keyword">for</span>=<span class="code-quote">"requiredInput"</span>
                         style=<span class="code-quote">"border: 2px solid red;"</span>/&gt;
  &lt;h:commandButton action=<span class="code-quote">"back"</span> value=<span class="code-quote">"Cancel"</span>
                   onclick=<span class="code-quote">"O$.validateEnclosingForm(<span class="code-keyword">this</span>);"</span>/&gt;
  ...
&lt;/form&gt;
</pre>
    </div>
</div>

<h5><a name="ValidationFramework2.x-OpenFacesValidators"></a>OpenFaces Validators</h5>

<p>The OpenFaces validation framework provides several validators to complement a set of standard JSF validators. All
    the OpenFaces validators are supported both on the server and client side. In addition, they come with the
    attributes that allow you to specify validation messages for each validator.</p>

<h6><a name="ValidationFramework2.x-org.openfaces.Custom"></a>org.openfaces.Custom</h6>

<p>Allows you to write custom code to validate a value. This validator has two attributes to specify the code to
    validate a value: <b>clientFunction</b> and <b>serverFunction</b>. The <b>clientFunction</b> attribute should
    contain a JavaScript function that returns a boolean value. The <b>serverFunction</b> attribute should be specified
    as a method-binding expression that references a method that should validate a value. Please note that the <b>serverFunction</b>
    attribute is only effective for the server-side validation and the <b>clientFunction</b> attribute -- for the client
    side validation. So, to make <u>&lt;o:validateCustom&gt;</u> work both on the server and client side, you should
    write the validation logic twice: in the JavaScript function and in the Java method.</p>

<p><b>Tag:</b> <u>&lt;o:validateCustom&gt;</u><br>
    <b>Validator ID:</b> org.openfaces.Custom</p>

<p>Attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>      Name     </pre></th>
            <th class="confluenceTh"> <pre> Type </pre></th>
            <th class="confluenceTh"> <pre>EL support</pre></th>
            <th class="confluenceTh"> <pre>Default value</pre></th>
            <th class="confluenceTh"><pre>                  Description                    </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>clientFunction</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The parameter should contain JavaScript code returning a boolean value
                (<i>"true"</i> for valid). The following variables are available: <br class="atl-forced-newline">
                <em>input</em> - the DOM element for which the validator was specified. <br class="atl-forced-newline">
                <em>value</em> - the value of the element to validate.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>serverFunction</b></td>
            <td class="confluenceTd"> javax.el.MethodExpression <br class="atl-forced-newline">
                (signature must match boolean action(FacesContext context, UIComponent component, Object value))
            </td>
            <td class="confluenceTd">&nbsp;</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> Reference to the method to validate the value on the server. The following
                variables are available: <br class="atl-forced-newline">
                <em>context</em> - FacesContext <br class="atl-forced-newline">
                <em>component</em> - validated component <br
                        class="atl-forced-newline">
                <em>value</em> - a validated value. <br class="atl-forced-newline">
                The code must return a boolean value (<i>"true"</i> for valid).
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>summary</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The summary description of a validation error. The default value is specified in
                <a href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>detail</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The detailed description of a validation error. The default value is specified in
                <a href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p> The validation checks on
    the client and server sides are completely independent and do not interact. If both functions, clientFunction and
    serverFunction, are omitted, this validator will have no sense, but this situation is not checked by the framework
    because it will not cause any trouble.</p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    The JavaScript code provided as the <em>clientFunction</em> parameter will be wrapped into
    a JavaScript function and invoked during client-side validation. The server-side method referenced with
    the <em>serverFunction</em> parameter will be invoked during a standard JSF validation phase on the
    server side.
</blockquote>

<p>Suppose there's a page with a text field for entering card code information. If a card with this code exists in the
    database, the user can see detailed information from this card. The code starts with "IC" and should not exceed the
    length of 10 characters. We could check these validation rules on the client side, but we need to check whether
    there is a card with certain code in the database.<br>
    Page:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:form&gt;
 Please, enter a card code:
 &lt;h:inputText id=<span class="code-quote">"cardCodeField"</span>&gt;
      &lt;o:validateCustom clientFunction=<span class="code-quote">"<span class="code-keyword">return</span> (value.length&gt;0 &amp;&amp; value.indexOf('IC')==0);"</span>
               detail=<span class="code-quote">"Card code should start with 'IC' and should be 10 characters <span
            class="code-object">long</span>."</span>
               summary=<span class="code-quote">"Card code validation error."</span>/&gt;
     &lt;o:validateCustom serverFunction=<span class="code-quote">"#{Bean.testCardCode}"</span>
               detail=<span class="code-quote">"Please check the card code. There is no card with code provided."</span>
               summary=<span class="code-quote">"Card code validation error."</span>/&gt;

&lt;/h:inputText&gt;
&lt;h:commandButton id=<span class="code-quote">"viewCardButton"</span> action=<span
            class="code-quote">"viewCard"</span> value=<span class="code-quote">"view card"</span>/&gt;
&lt;/h:form&gt;
</pre>
    </div>
</div>
<p>Backing bean:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> class Bean(){
  ...
  <span class="code-keyword">public</span> <span class="code-object">boolean</span> testCardCode(FacesContext context, UIComponent component, <span
            class="code-object">Object</span> value){
     Card card = CardCode.findCardByCode(value);
     <span class="code-keyword">return</span> card!=<span class="code-keyword">null</span>;
  }
  ...
}
</pre>
    </div>
</div>
<p>The example above uses two validators, but it is possible to use <tt>clientFunction</tt> and <tt>serverFunction</tt>
    at the same time in one validator, provided they have the same error description.</p>

<h6><a name="ValidationFramework2.x-org.openfaces.RegularExpression"></a>org.openfaces.RegularExpression</h6>

<p>Ensures that a value matches the pattern described as a regular expression in the <em>pattern</em> attribute.</p>

<p><b>Tag:</b> <u>&lt;o:validateRegex&gt;</u><br>
    <b>ValidatorID:</b> org.openfaces.RegularExpression</p>

<p>Attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>      Name     </pre></th>
            <th class="confluenceTh"> <pre> Type </pre></th>
            <th class="confluenceTh"> <pre>EL support</pre></th>
            <th class="confluenceTh"> <pre>Default value</pre></th>
            <th class="confluenceTh"> <pre>        Description           </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>pattern</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> String representation of a regular expression in JavaScript form. <font
                    color="red">isn't is required?</font></td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>summary</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The summary description of a validation error. The default value is specified in
                <a href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>detail</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The detailed description of a validation error. The default value is specified in
                <a href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"regexValidatorField"</span> style=<span
        class="code-quote">"width: 120px;"</span>&gt;
  &lt;o:validateRegex
          pattern=<span class="code-quote">"\+\d\d [(]\d\d\d[)] \d\d\d \d\d \d\d"</span>
          summary=<span class="code-quote">"Wrong number"</span>
          detail="Please provide phone number
                  in the following format: +xx (xxx) xxx xx xx"/&gt;
&lt;/h:inputText&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-org.openfaces.EMail"></a>org.openfaces.EMail</h6>

<p>Ensures that the component has a well-formed e-mail address as a value. It is based on one of the <a
        href="http://regexlib.com/REDetails.aspx?regexp_id=333" class="external-link" rel="nofollow">regular
    expressions</a>.</p>

<p><b>Tag:</b> <u>&lt;o:validateEmail&gt;</u><br>
    <b>ValidatorID:</b> org.openfaces.EMail</p>

<p>Attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>      Name     </pre></th>
            <th class="confluenceTh"> <pre> Type </pre></th>
            <th class="confluenceTh"> <pre>EL support</pre></th>
            <th class="confluenceTh"> <pre>Default value</pre></th>
            <th class="confluenceTh"> <pre>        Description           </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>summary</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The summary description of a validation error. The default value is specified in
                <a href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>detail</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The detail description of a validation error. The default value is specified in <a
                    href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"emailValidatorField"</span> style=<span
        class="code-quote">"width: 120px;"</span>&gt;
  &lt;o:validateEmail summary=<span class="code-quote">"Incorrect email"</span>
                    detail=<span class="code-quote">"Please provide correct email address"</span>/&gt;
&lt;/h:inputText&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-org.openfaces.URL"></a>org.openfaces.URL</h6>

<p>Ensures that the component has a valid URL as a value. Based on the <a
        href="http://regexlib.com/REDetails.aspx?regexp_id=819" class="external-link" rel="nofollow">regular
    expression</a>.</p>

<p><b>Tag:</b> <u>&lt;o:validateUrl&gt;</u><br>
    <b>ValidatorID:</b> org.openfaces.URL</p>

<p>Attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>      Name     </pre></th>
            <th class="confluenceTh"> <pre> Type </pre></th>
            <th class="confluenceTh"> <pre>EL support</pre></th>
            <th class="confluenceTh"> <pre>Default value</pre></th>
            <th class="confluenceTh"> <pre>        Description           </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>summary</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The summary description of a validation error. The default value is specified in
                <a href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>detail</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The detail description of a validation error. The default value is specified in <a
                    href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"urlValidatorField"</span> style=<span
        class="code-quote">"width: 120px;"</span>&gt;
  &lt;o:validateUrl summary=<span class="code-quote">"Incorrect URL"</span>
                  detail=<span class="code-quote">"Please provide valid URL address"</span>/&gt;
&lt;/h:inputText&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-org.openfaces.Equal"></a>org.openfaces.Equal</h6>

<p>Checks that the values of two input components are the same. In the <b>for</b>
    attribute, you should specify the component whose value must be equal to the value of the component the validator is
    assigned to. A common example is a double password or double e-mail address.</p>

<p><b>Tag:</b> <u>&lt;o:validateEqual&gt;</u><br>
    <b>ValidatorID:</b> org.openfaces.Equal</p>

<p>Attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>      Name     </pre></th>
            <th class="confluenceTh"> <pre> Type </pre></th>
            <th class="confluenceTh"> <pre>EL support</pre></th>
            <th class="confluenceTh"> <pre>Default value</pre></th>
            <th class="confluenceTh"> <pre>        Description           </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>for</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> no</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> A string representing the id of the component whose value must be equal to the
                value of the component this validator is assigned to.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>summary</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The summary description of a validation error. The default value is specified in
                <a href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>detail</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> The detailed description of a validation error. The default value is specified in
                <a href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a>. See the section
                <a href="#ValidationFramework2.x-ConfiguringValidatorMessages">Configuring Validator Messages</a> for
                additional information.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    The org.openfaces.Equal must be rendered after the component specified by the <b>for</b> attribute.&nbsp;
</blockquote>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"equalValidatorField1"</span> style=<span
        class="code-quote">"width: 120px;"</span>&gt;
  &lt;o:validateCustom clientFunction=<span class="code-quote">"<span class="code-keyword">return</span> value.length &gt; 0"</span>
                     detail=<span class="code-quote">"Value should not be empty"</span>/&gt;
&lt;/h:inputText&gt;
&lt;h:inputText id=<span class="code-quote">"equalValidatorField2"</span> style=<span
            class="code-quote">"width: 120px;"</span>&gt;
  &lt;o:validateEqual <span class="code-keyword">for</span>=<span class="code-quote">"equalValidatorField1"</span>/&gt;
&lt;/h:inputText&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-ConfiguringValidatorMessages"></a>Configuring Validator Messages</h6>


<p>The messages generated by the validators and converters are handled by JSF normal
    application message queue and can be displayed with the standard <a
            href="http://java.sun.com/javaee/javaserverfaces/1.2/docs/tlddocs/h/message.html" class="external-link"
            rel="nofollow">HtmlMessage</a> and <a
            href="http://java.sun.com/javaee/javaserverfaces/1.2/docs/tlddocs/h/messages.html" class="external-link"
            rel="nofollow">HtmlMessages</a> components and OpenFaces <cite>FloatingIconMessage</cite> component (for
    more details, see the section <a href="#ValidationFramework2.x-ValidationErrorMessageComponent">Validation Error
        Message Component</a> ). Messages have the summary and
    detailed description of a validation error. The messages of OpenFaces validators and converters have severity level
    information like those of standard JSF validators and converters. These messages
    are configured using a normal Java resource bundle called a message bundle with one
    extra rule for handling the detailed error description. The OpenFaces validation framework supports this way of
    specifying messages of validators and converters and provides <a
            href="#ValidationFramework2.x-OpenFacesMessageBundle">OpenFaces Message Bundle</a> that contains default
    messages for the OpenFaces validators. The client-side validation errors for the standard validators and converters
    which are ported to the client side are the same as for server-side validation.</p>

<p>In JSF standard, the parameters in the messages are filled by the framework, and
    there is a limited number of the parameters. For instance, if there is a
    parameter {0} in the message, during the rendering phase it will be replaced with the client-side id of the
    component for which this message will be shown. The OpenFaces validation framework supports all standard parameters
    for the specified messages. Also, you can use additional parameters for the
    OpenFaces validators. Their values should be embedded into the component with a nested <a
            href="#ValidationFramework2.x-MessageParam">MessageParam</a> tag.</p>

<p>There is one more way to specify the summary and detailed error description for the OpenFaces validators. You can use
    the <b>summary</b> and <b>detail</b> attributes.<br>
    Example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"i1"</span>&gt;
     &lt;o:validateEmail detail=<span class="code-quote">"Please enter a valid first user's email"</span>/&gt;
 &lt;/h:inputText&gt;
 &lt;h:inputText id=<span class="code-quote">"i2"</span>&gt;
     &lt;o:validateEmail detail=<span class="code-quote">"Please enter a valid second user's email"</span>/&gt;
 &lt;/h:inputText&gt;
</pre>
    </div>
</div>

<h6><a name="ValidationFramework2.x-MessageParam"></a>MessageParam</h6>

<p>The <tt>MessageParam</tt> component allows you to specify parameters for validation messages within any OpenFaces
    validator.<br>
    Tag: <u>&lt;o:messageParam&gt;</u>. Should be embedded into the validator's tag.</p>

<p>Attributes:</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> <pre>      Name     </pre></th>
            <th class="confluenceTh"> <pre> Type </pre></th>
            <th class="confluenceTh"> <pre>EL support</pre></th>
            <th class="confluenceTh"> <pre>Default value</pre></th>
            <th class="confluenceTh"> <pre>        Description           </pre></th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>value</b></td>
            <td class="confluenceTd"> String</td>
            <td class="confluenceTd"> yes</td>
            <td class="confluenceTd"><i>null</i></td>
            <td class="confluenceTd"> A string that will be used as a parameter for formatting <font
                    color="red">?</font>validator or converter messages.
            </td>
        </tr>
        </tbody>
    </table>
</div>

<p>For example, if you have several input components with e-mail addresses, you can use a clearer message than the
    standard ones.<br>
    Message bundle:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">org.openfaces.EMailValidatorMessage = E-mail Validator Error
org.openfaces.EMailValidatorMessage_detail = Please enter a valid \{1\} e-mail
</pre>
    </div>
</div>
<p>Page:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">&lt;h:inputText id=<span class="code-quote">"i1"</span>&gt;
  &lt;o:validateEmail&gt;
    &lt;o:messageParam value=<span class="code-quote">"first user's"</span> /&gt;
  &lt;/o:validateEmail&gt;
&lt;/h:inputText&gt;
&lt;h:inputText id=<span class="code-quote">"i2"</span>&gt;
  &lt;o:validateEmail&gt;
    &lt;o:messageParam value=<span class="code-quote">"second user's"</span> /&gt;
  &lt;/o:validateEmail&gt;
&lt;/h:inputText&gt;
</pre>
    </div>
</div>
<p>In this case, two parameters will be accessible during formatting of the messages. Standard {0} with the client-side
    id of the component (it will not be used in the particular example so there is no {0} in the message body) and the
    next parameter {1} whose value will be <em>first user</em> for the first field and <em>second user</em> for the next
    one. So the message detailed description will be <em>Please enter a valid first user's email</em> and <em>Please
        enter a valid second user's email</em> respectively.</p>

<h5><a name="ValidationFramework2.x-OpenFacesMessageBundle"></a>OpenFaces Message Bundle</h5>

<p>Following the JavaServer Faces technology standard to access default messages via message bundles, the OpenFaces
    validation framework provides a message bundle (standard message.properties file) with the following messages:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">org.openfaces.CustomValidatorMessage = Validation Error
org.openfaces.CustomValidatorMessage_detail = validation error in input ''{0}''
org.openfaces.RegexValidatorMessage = Regex Validator Error
org.openfaces.RegexValidatorMessage_detail = ''{0}'': does not match regex
org.openfaces.URLValidatorMessage = URL Validator Error
org.openfaces.URLValidatorMessage_detail = ''{0}'': not a valid URL
org.openfaces.EMailValidatorMessage = E-mail Validator Error
org.openfaces.EMailValidatorMessage_detail = ''{0}'': not a valid e-mail
org.openfaces.EqualValidatorMessage = Equal Validator Error
org.openfaces.EqualValidatorMessage_detail = ''{0}'' must be equal to the ''{1}''
</pre>
    </div>
</div>
<p>Parameter values:<br>
    {0} - Client-side id of the component for which the message will be displayed in case of failed validation<font
            color="red">right?</font>.<br>
    {1} - Client-side id of the second component (Equal validator only).</p>

<p>Each message can reference the predefined parameter storing the client-side id of the component for which the message
    will be displayed by "{0}". (Equal validator has also a second parameter ("{1}") referencing the second
    component.</p>

<p>You can change the messages by adding a new message bundle and registering it within the application settings section
    in web.xml.</p>

<h4><a name="ValidationFramework2.x-AnnotationbasedValidation"></a>Annotation-based Validation</h4>

<p>The OpenFaces validation framework provides an alternative way to configure validation - using annotations. To enable
    annotation-based validation you have to enclose components to be validated within <tt>&lt;o:validateAll&gt;</tt>
    tag. This tag will add server-side validators for child input components and client-side validators for supported
    annotations if client-side validation is enabled. See details below.</p>

<h5><a name="ValidationFramework2.x-ServersideAnnotationbasedValidation"></a>Server-side Annotation-based Validation
</h5>

<p>Server-side Annotation-based Validation supports all hibernate validator annotations and allows to define custom
    validator annotations by providing implementation of <a
            href="http://docs.jboss.org/hibernate/stable/validator/api/org/hibernate/validator/Validator.html"
            class="external-link" rel="nofollow">org.hibernate.validator.Validator</a> interface. Please refer Hibernate
    Validator documentation for <a
            href="http://docs.jboss.org/hibernate/stable/validator/reference/en/html_single/#validator-defineconstraints-builtin"
            class="external-link" rel="nofollow">a list of supported annotations</a> and on <a
            href="http://docs.jboss.org/hibernate/stable/validator/reference/en/html_single/#validator-defineconstraints-own"
            class="external-link" rel="nofollow">how to define your own validator</a>.</p>

<h5><a name="ValidationFramework2.x-ClientsideAnnotationbasedValidation"></a>Client-side Annotation-based Validation
</h5>

<p>This type of validation can be enabled by application-wide or form-wide client-side validation configuration.
    Per-component configuration is not supported yet. Please refer section <a
            href="#ValidationFramework2.x-ConfiguringComponentsforClientSideValidation">Configuring Components for
        Client-Side Validation</a> for details. List of supported annotations for client-side validation:
    <tt>@NotNull</tt>, <tt>@NotEmpty</tt>, <tt>@Email</tt>, <tt>@Length</tt>, <tt>@Pattern</tt>, <tt>@Range</tt>, <tt>@Max</tt>,
    <tt>@Min</tt>.</p>

<h5><a name="ValidationFramework2.x-ValidateAllComponent"></a>ValidateAll Component</h5>

<p>The <tt>ValidateAll</tt> component is a container that automatically adds annotation-based validators to all child
    input components. Currently it is almost the same to JBossSeam's <tt>&lt;s:validateAll&gt;</tt> component but also
    provides client-side validation. It requires Hibernate annotations library to be available in classpath.</p>

<p>Tag: <u>&lt;o:validateAll&gt;</u></p>

<p>Example:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">...
&lt;o:validateAll&gt;
    &lt;h:inputText id=<span class="code-quote">"email"</span> value=<span
            class="code-quote">"#{ValidateAllBean.email}"</span>/&gt;
    &lt;h:message id=<span class="code-quote">"emailMessage"</span> <span class="code-keyword">for</span>=<span
            class="code-quote">"email"</span> showSummary=<span class="code-quote">"<span
            class="code-keyword">true</span>"</span> showDetail=<span class="code-quote">"<span class="code-keyword">false</span>"</span>/&gt;&lt;br/&gt;

    &lt;o:dateChooser id=<span class="code-quote">"registrationDate"</span> value=<span class="code-quote">"#{ValidateAllBean.registrationDate}"</span> pattern=<span
            class="code-quote">"dd/MM/yyyy"</span>/&gt;
    &lt;h:message id=<span class="code-quote">"registrationDateMessage"</span> <span
            class="code-keyword">for</span>=<span class="code-quote">"registrationDate"</span> showDetail=<span
            class="code-quote">"<span class="code-keyword">false</span>"</span> showSummary=<span
            class="code-quote">"<span class="code-keyword">true</span>"</span>/&gt;&lt;br/&gt;
&lt;o:validateAll&gt;

&lt;h:commandButton value=<span class="code-quote">"Submit"</span> id=<span class="code-quote">"submit"</span>/&gt;
...
</pre>
    </div>
</div>


<p>Here is an example of how the EditUserBean backing bean can be implemented:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"><span class="code-keyword">public</span> class EditUserBean{

    <span class="code-keyword">private</span> Date registrationDate;
    <span class="code-keyword">private</span> <span class="code-object">String</span> email;


    @Email
    <span class="code-keyword">public</span> <span class="code-object">String</span> getEmail() {
        <span class="code-keyword">return</span> email;
    }

    <span class="code-keyword">public</span> void setEmail(<span class="code-object">String</span> email) {
        <span class="code-keyword">this</span>.email = email;
    }

    @Past
    <span class="code-keyword">public</span> Date getRegistrationDate() {
        <span class="code-keyword">return</span> registrationDate;
    }

    <span class="code-keyword">public</span> void setRegistrationDate(Date registrationDate) {
        <span class="code-keyword">this</span>.registrationDate = registrationDate;
    }
}
</pre>
    </div>
</div>
