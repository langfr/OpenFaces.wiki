<p>TOCSTART</p>
<div>
    <ul>
        <li><a href="#FileUpload2.x-KeyFeatures">Key Features</a></li>
        <li><a href="#FileUpload2.x-DeclaringtheFileUploadFilter">Declaring the File Upload Filter</a></li>
        <li><a href="#FileUpload2.x-GeneralUsage">General Usage</a></li>
        <ul>
            <li><a href="#FileUpload2.x-StoringUploadedFiles">Storing Uploaded Files</a></li>
            <li><a href="#FileUpload2.x-HandlingtheUploadCompletionEvent">Handling the Upload Completion Event</a></li>
            <li><a href="#FileUpload2.x-RestrictingMaximumFileSize">Restricting the Maximum File Size</a></li>
            <li><a href="#FileUpload2.x-AdditionalCustomizations">Additional Customizations</a></li>
        </ul>
        <li><a href="#FileUpload2.x-SingleFileUploadstructure">Single File Upload structure</a></li>
        <li><a href="#FileUpload2.x-AppearanceCustomization">Appearance Customization</a></li>
        <ul>
            <li><a href="#FileUpload2.x-AddingFileWithDragAndDropFeature">Adding file(s) with drag and drop
                feature.</a></li>
            <li><a href="#FileUpload2.x-Externalbrowsebuttonfeature.">External browse button feature.</a></li>
            <li><a href="#FileUpload2.x-Showinpopupfeature.">Show in popup feature.</a></li>
        </ul>
        <li><a href="#FileUpload2.x-ClientSideEvents">Client-Side Events</a></li>
        <li><a href="#FileUpload2.x-ClientSideAPI">Client-Side API</a></li>
        <ul>
            <li><a href="#FileUpload2.x-ClientSideApiForSingleFileUpload">Client-Side API for single
                <b><cite>FileUpload</cite></b></a></li>
            <li><a href="#FileUpload2.x-ClientSideApiForMultipleFileUpload">Client-Side API for multiple <b><cite>FileUpload</cite></b></a>
            </li>
        </ul>
    </ul>
</div>
<p>TOCEND</p>


<p>The <b><cite>FileUpload</cite></b> component allows adding the single and multiple file upload capability
    to your applications.</p>

<p><img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/FileUpload%202.x/UploadFile_In_DataTable.png">
    <br>
    <a href="http://www.openfaces.org/demo/">Online Demo</a></p>



<h4><a name="FileUpload2.x-KeyFeatures"></a>Key Features</h4>

<ul>
    <li><a href="#FileUpload2.x-RightExtension">Adding files with right extension</a></li>
    <li><a href="#FileUpload2.x-StoringUploadedFiles">Changing the upload directory</a></li>
    <li><a href="#FileUpload2.x-RestrictingMaximumFileSize">Specifying a maximum size of the files which can be uploaded</a></li>
    <li><a href="#FileUpload2.x-AddingFileWithDragAndDropFeature">Adding files by dragging from out of browser</a></li>
    <li><a href="#FileUpload2.x-ClientSideApiForSingleFileUpload">Single FileUpload</a></li>
    <li><a href="#FileUpload2.x-ClientSideApiForMultipleFileUpload">Multiple FileUpload</a></li>

</ul>






<h4><a name="FileUpload2.x-DeclaringtheFileUploadFilter"></a>Declaring the File Upload Filter</h4>

<p>If you aren't using Servlet-3.0 to make <b><cite>FileUpload</cite></b> components to work, the following filter
    should be registered in application's <tt>web.xml</tt> file:</p>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">  &lt;filter&gt;
    &lt;filter-name&gt;ResourceFilter&lt;/filter-name&gt;
    &lt;filter-class&gt;org.openfaces.util.ResourceFilter&lt;/filter-class&gt;
  &lt;/filter&gt;

  &lt;filter-mapping&gt;
    &lt;filter-name&gt;ResourceFilter&lt;/filter-name&gt;
    &lt;servlet-name&gt;Faces Servlet&lt;/servlet-name&gt;
    &lt;dispatcher&gt;REQUEST&lt;/dispatcher&gt;
    &lt;dispatcher&gt;FORWARD&lt;/dispatcher&gt;
  &lt;/filter-mapping&gt;
</pre>
    </div>
</div>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    Note that, if you are using OpenFaces 2.0, you will need this ResourceFilter anyway.
</blockquote>

<p>There are also some optional application context parameters, which are related to various aspects of functionality of
    all <b><cite>FileUpload</cite></b> components used in the application. See the <a
            href="#FileUpload2.x-StoringUploadedFiles">Storing Uploaded Files</a> and <a
            href="#FileUpload2.x-RestrictingMaximumFileSize">Restricting the Maximum File Size</a> sections below.
</p>

<h4><a name="FileUpload2.x-GeneralUsage"></a>General Usage</h4>

<p>The file upload component lets the user upload file(s) on server. There are two file upload components available: for
    single file upload - <u>&lt;o:singleFileUpload&gt;</u> and for multiple file upload - <u>&lt;o:multipleFileUpload&gt;</u>.
    These components have a lot in common, so if it is not explicitly said that they have differences, they, eventually,
    haven't.</p>

<p>Here's a very basic example of how <u>&lt;o:singleFileUpload&gt;</u> component can be used.</p>


<pre class="code-java">&lt;o:singleFileUpload completionListener=<span class="code-quote">"#{FileUploadBean.uploadComplete}"</span>
                    render=<span class="code-quote">"uploadedFilesSummary"</span>
                    acceptedFileTypes=<span class="code-quote">"jpg png bmp jpeg gif"</span>
                    acceptedMimeTypes=<span class="code-quote">"image/*"</span>/&gt;

&lt;h:outputText id=<span>"uploadedFilesSummary"</span> value=<span>"#{FileUploadBean
                                                .uploadedFilesSummary}"</span>/&gt;
</pre>


<p>And here's the appropriate portion of the session-scoped <tt>FileUploadBean</tt> class.</p>


<pre>
<span>private</span> List&lt;FileUploadItem&gt; uploadedFiles
                                      = <span>new</span> ArrayList&lt;FileUploadItem&gt;();

<span>public</span> void uploadComplete(UploadCompletionEvent e) {
    uploadedFiles.addAll(e.getFiles());
}

<span>public</span> <span>String</span> getUploadedFilesSummary() {
    <span>if</span> (uploadedFiles == <span>null</span>)
        <span>return</span> <span>"No files uploaded"</span>;
    <span>int</span> totalUploadedSize = 0;
    <span>for</span> (FileUploadItem uploadedFile : uploadedFiles) {
        File file = uploadedFile.getFile();
        <span>if</span> (file != <span>null</span>)
            totalUploadedSize += file.length();
    }
    <span>return</span> uploadedFiles.size() + <span>" file(s) uploaded with a total"
           + " length of "</span> + (totalUploadedSize / 1024) + <span>"Kb"</span>;
}
</pre>


<p>Here's how it works.</p>

<p>The <u>&lt;o:singleFileUpload&gt;</u> tag adds the <b><cite>SingleFileUpload</cite></b> component itself. The <b>completionListener</b>
    attribute specifies the binding expression for an event listener method which will be invoked when upload completes.
    This method receives a parameter of type <tt>UploadCompletionEvent</tt>, and it contains the full information
    about each uploaded file (upload status, file name, and file content), see the <a
            href="#FileUpload2.x-HandlingtheUploadCompletionEvent">Handling the Upload Completion Event</a> section
    below.</p>

<p>In essence, the <u>&lt;o:singleFileUpload&gt;</u> tag declaration with <b>completionListener</b> attribute is enough
    to add the file upload capability to your application.</p>

<p>It is a quite common scenario to update some portions of the page in response to upload completion though, to reflect
    the status or content of the uploaded files. To support this scenario, the <b><cite>FileUpload</cite></b> component
    have the attribute <b>render</b>, which re-render components when upload completes.<br>
    The example above shows how to use this attribute to update the page with Ajax to reflect the uploaded files.</p>

<p><a name="FileUpload2.x-RightExtension"></a>To allow to add files only with right extension the <b>acceptedFileTypes</b> attribute is used. You can specify
    file's extensions for which upload is allowed. To simplify for user to find <b><cite>FileUpload</cite></b>
    component's supported extensions in file dialog window, the <b>acceptedMimeTypes</b> attribute is used.</p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    Note that <b>acceptedMimeTypes</b> attribute is supported for only HTML5-supported browsers.
</blockquote>

<h5><a name="FileUpload2.x-StoringUploadedFiles"></a>Storing Uploaded Files</h5>

<p>All of the uploaded files are stored in the temporary directory, whose location can optionally be customized with the
    <tt>org.openfaces.fileUpload.tempDir</tt> application context parameter in application's <tt>web.xml</tt> file. By
    default, the standard Java temporary directory is used, as defined by the <tt>java.io.tmpdir</tt> system property.
</p>

<p>Here's an example of changing the upload directory to <tt>c:/tempUploadDir</tt>.</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">  &lt;context-param&gt;
    &lt;param-name&gt;org.openfaces.fileUpload.tempDir&lt;/param-name&gt;
    &lt;param-value&gt;c:/tempUploadDir&lt;/param-value&gt;
  &lt;/context-param&gt;
</pre>
    </div>
</div>

<p>When file upload completes, it gives references to the newly uploaded files stored in the temporary directory via the
    <b>completionListener</b> method described above. It is possible that the file with the same name as the newly
    uploaded one already exists in the temporary directory. In this case the <b><cite>FileUpload</cite></b> component
    stores the file under a modified unique file name with the same extension, and still provides the original file name
    through the upload completion event parameter, as described in the section below.</p>

<h5><a name="FileUpload2.x-HandlingtheUploadCompletionEvent"></a>Handling the Upload Completion Event</h5>

<p>As noted above, the event upload completion listener receives one parameter of type <tt>UploadCompletionEvent</tt>.</p>

<p>The main method of interest in this class is the <tt>List&lt;FileUploadItem&gt; getFiles()</tt> method, which returns
    a list of <tt>FileUploadItem</tt> instances, that specify all of the
    details about each uploaded file. Each <tt>FileUploadItem</tt> instance in this list has the following methods.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>String getFileName()</tt></td>
            <td class="confluenceTd"> Returns the original file name as it was named on the client's machine prior to
                downloading, without the file path. Note that it might differ from the name of the file stored in the
                upload directory, because the file might be renamed there to avoid name collisions, as described in the
                section above.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>File getFile()</tt></td>
            <td class="confluenceTd"> Returns a reference to the uploaded file stored in the temporary upload directory,
                or <tt>null</tt> if upload was terminated or failed. See also the upload status description below.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><tt>FileUploadStatus getStatus()</tt></td>
            <td class="confluenceTd"> Returns an enumeration-typed value which defines the upload status of this file.
                There are three such statuses:
                <ul class="alternate" type="square">
                    <li><tt>FileUploadStatus.SUCCESSFUL</tt> – the file has been uploaded successfully, and is available
                        in the upload directory;
                    </li>
                    <li><tt>FileUploadStatus.STOPPED</tt> – file upload has been terminated by the user (no file is
                        stored in the upload directory);
                    </li>
                    <li><tt>FileUploadStatus.FAILED</tt> – file upload has terminated due to any input/output error (no
                        file is stored in the upload directory).
                    </li>
                </ul>
            </td>
        </tr>
        </tbody>
    </table>
</div>

<ul class="alternate" type="square">
    <li><tt>FileUploadStatus.SIZE_LIMIT_EXCEEDED</tt> – file upload has terminated because file's size is bigger than
        specified(as a context parameter in the web.xml or through attribute <b>fileSizeLimit</b>).
    </li>
</ul>


<p>Note that when the upload completion listener method is invoked, the uploaded files are stored in the temporary
    directory as noted above. It is up to the application how to handle these files from this moment – the application
    can either intentionally retain the files there, read them, or copy to a different location, and/or remove files
    from the temporary directory. The <b><cite>FileUpload</cite></b> component does not automatically remove these files
    from this directory.</p>

<h5><a name="FileUpload2.x-RestrictingMaximumFileSize"></a>Restricting the Maximum File Size</h5>

<p>By default, the size of the files which can be uploaded with <b><cite>FileUpload</cite></b> component is not limited.
    To limit the size of files to some value, you can specify <b><cite>FileUpload</cite></b> component's attribute <b>fileSizeLimit</b>
    or the <tt>org.openfaces.fileUpload.fileSizeLimit</tt> application context parameter in the <tt>web.xml</tt> file.
    In both cases, value should be specified in kilobytes.</p>

<p>Here's an example which specifies a maximum size of file as 10000Kb(or roughly 10Mb) for all
    <b><cite>FileUpload</cite></b> components through application context parameter in the <tt>web.xml</tt>, except
    <b><cite>FileUpload</cite></b> component with <b>id</b>=<i>"multipleFileUpload"</i> - for it maximum size of file is
    specified as 30000Kb(or roughly 30Mb)</p>
<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java">  &lt;context-param&gt;
    &lt;param-name&gt;org.openfaces.fileUpload.fileSizeLimit&lt;/param-name&gt;
    &lt;param-value&gt;10000&lt;/param-value&gt;
  &lt;/context-param&gt;
</pre>
    </div>
</div>

<div class="code panel" style="border-width: 1px;">
    <div class="codeContent panelContent">
<pre class="code-java"> &lt;o:multipleFileUpload id=<span
        class="code-quote">"multipleFileUpload"</span> fileSizeLimit=<span class="code-quote">"30000"</span>
            completionListener=<span class="code-quote">"#{FileUploadBean.uploadComplete}"</span> /&gt;
</pre>
    </div>
</div>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    Note that due to the technical limitations of FileUpload being a pure HTML component, without using any
    browser plug-ins, checking the size of file against file size limit is not a byte-to-byte strict
    checking, and there can be a checking error of up to 1Kb.
</blockquote>

<h5><a name="FileUpload2.x-AdditionalCustomizations"></a>Additional Customizations</h5>

<p>Here are some additional attributes for customizing component's functionality:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>autoUpload</b></td>
            <td class="confluenceTd"> Specifying the value of <i>true</i> for this attribute will make the files to be
                uploaded automatically as they are being added to the component with the <tt>"Add..."</tt> button. This
                attribute is only applicable for the multiple upload mode, where this functionality is turned off by
                default. The <b><cite>FileUpload</cite></b> component in the single upload mode always uploads the file
                as the user has chosen the file from the "File Open" dialog.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>disabled</b></td>
            <td class="confluenceTd"> Specifying the value of <i>true</i> for this attribute disables an ability to
                select and upload files.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>tabindex</b></td>
            <td class="confluenceTd"> Similar to the other components, which can receive focus, specifies the integer
                value defining the focus traversal order.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="FileUpload2.x-SingleFileUploadstructure"></a>Single File Upload structure</h4>

<p>The <u>&lt;o:singleFileUpload&gt;</u> tag allows to change structure of component with the following attributes:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Customization Structure Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>layoutMode</b></td>
            <td class="confluenceTd"> Defines whether single file upload component should show <i>full</i> information
                about upload or should be <i>compact</i>.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>browseButtonDuringUpload</b></td>
            <td class="confluenceTd"> This attribute defines what is happening to browseButton while file is uploading.
                You can set values: <i>hide</i>, <i>disable</i> or <i>showStop</i>.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>stopButtonNearProgress</b></td>
            <td class="confluenceTd"> This attribute defines if stop icon will be displayed near progress while file is
                uploading.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>showInfoAfterUpload</b></td>
            <td class="confluenceTd"> This flag defines what appearance component will has after upload complete -
                should it show information about file upload or it should return to the first state.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h4><a name="FileUpload2.x-AppearanceCustomization"></a>Appearance Customization</h4>

<p>Here are the attributes that can be set for <u>&lt;o:singleFileUpload&gt;</u> and <u>&lt;o:multipleFileUpload&gt;</u>
    tags, which you can use to change style of the various parts of these <b><cite>FileUpload</cite></b> components.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Customization Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>style</b>/<b>styleClass</b></td>
            <td class="confluenceTd"> The in-place style declaration/CSS class name for the entire
                <b><cite>FileUpload</cite></b> component. Things like width, border and background for the entire
                <b><cite>FileUpload</cite></b> component can typically be customized here.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>fileNameStyle</b>/<b>fileNameClass</b></td>
            <td class="confluenceTd"> Style for the file name text.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>statusStyle</b>/<b>statusClass</b></td>
            <td class="confluenceTd"> Style for the upload status text.</td>
        </tr>
        </tbody>
    </table>
</div>


<p>Here is an additional list for <u>&lt;o:multipleFileUpload&gt;</u> tag.</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Customization Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>headerStyle</b>/<b>headerClass</b></td>
            <td class="confluenceTd"> The style for the header area in the <b><cite>FileUpload</cite></b> component –
                the top-most row where the <tt>"Add"</tt> and <tt>"Upload"</tt> buttons are shown.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>rowStyle</b>/<b>rowClass</b></td>
            <td class="confluenceTd"> The style for each file upload row, which corresponds to each added, or uploaded
                file.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>If you'd like to customize the texts displayed in the <b><cite>FileUpload</cite></b> component's buttons, you can
    specify text's values in attributes: <b>browseButtonText</b>, <b>stopButtonText</b><br>
    As <u>&lt;o:multipleFileUpload&gt;</u> tag also has buttons "Upload", "Remove All", "Stop All", "Remove", "Clear",
    attributes to specify the text is also provided.</p>

<p>To perform more detailed button customizations (e.g. specify their individual tab indexes, etc.), you can specify
    your own <u>&lt;h:commandButton&gt;</u> declarations for each respective button, in the appropriate facet of the <b><cite>FileUpload</cite></b>
    component. Also, if you want to customize appearance of <b>progressBar</b>, you can specify <u>
        &lt;o:progressBar&gt;</u> declaration in the facet <b>progressBar</b>.</p>

<p>Here's a list of such facets.</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Facet Name</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>browseButton</b></td>
            <td class="confluenceTd"> The "Browse" button (in case of using &lt;o:singleFileUpload&gt; tag) or The
                "Upload" (&lt;o:multipleFileUpload&gt; tag) which is displayed on the left.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>stopButton</b></td>
            <td class="confluenceTd"> The "Stop" button, which allows terminating file upload while it is in progress.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>Additional facets for <u>&lt;o:multipleFileUpload&gt;</u> tag.</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Facet Name</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>uploadButton</b></td>
            <td class="confluenceTd"> The "Upload" button, which is displayed on the right in a multiple upload mode.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>clearButton</b></td>
            <td class="confluenceTd"> The "Clear" button, which removes an appropriate file entry for an already
                uploaded file.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>removeButton</b></td>
            <td class="confluenceTd"> The "Remove" button, which allows removing a file before it was uploaded.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>removeAllButton</b></td>
            <td class="confluenceTd"> The "Remove All" button, which is displayed at the bottom of the component in the
                multiple upload mode, to clear all file entries.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>stopAllButton</b></td>
            <td class="confluenceTd"> The "Stop All" button stopping all uploading of all files, which is displayed at
                the bottom of the component in the multiple upload mode while files are uploading.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>It is also possible to customize all kinds of texts displayed by the <b><cite>FileUpload</cite></b> component using
    the following attributes.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>fileSizeLimitErrorText</b></td>
            <td class="confluenceTd"> The message that is displayed when the file exceeds the maximum allowed file size
                (as configured in the application).
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>notUploadedStatusText</b></td>
            <td class="confluenceTd"> The upload status text displayed at the right of the progress bar when the upload
                for an appropriate file has not been started yet.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>inProgressStatusText</b></td>
            <td class="confluenceTd"> The upload status text displayed at the right of the progress bar when the
                appropriate file is being uploaded.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>stoppedStatusText</b></td>
            <td class="confluenceTd"> The upload status text displayed at the right of the progress bar when the upload
                for an appropriate file has been terminated by the user.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>uploadedStatusText</b></td>
            <td class="confluenceTd"> The upload status text displayed at the right of the progress bar when the upload
                for an appropriate file has finished successfully.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>wrongFileTypeText</b></td>
            <td class="confluenceTd"> When user adds file with not appropriate extension(which you specified in <b>acceptedFileTypes</b>
                attribute, <b>onwrongfiletype</b> event is fired. By default, alert popup with the text. This attribute
                allows to change this text.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>directoryDroppedText</b></td>
            <td class="confluenceTd"> Only for HTML5-supported browsers. When user adds folder as an file , the <b>ondirectorydropped</b>
                event is fired. By default, alert popup with the text. This attribute allows to change this text.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<p>The <u>&lt;o:multipleFileUpload&gt;</u> tag has <b>uploadMode</b>which allows you to specify mode how several files
    will be uploaded: <i>parallel</i> or <i>sequential</i>.</p>

<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    Note that you can specify to show useful information (such as size of file) for status with attributes:
    <b>inProgressStatusText</b>, <b>stoppedStatusText</b>, <b>uploadedStatusText</b>.<br>
    Here is FileUpload component which shows size and current uploaded size(only when upload in progress) of
    file in KB:
<pre class="code-java">&lt;o:multipleFileUpload id=<span class="code-quote">"multipleFileUpload"</span>
                      inProgressStatusText=<span class="code-quote">"{uploaded}/{size}KB[KB]"</span>
                      uploadedStatusText=<span class="code-quote">"{size} KB[KB]"</span>
                      fileSizeLimitErrorText=<span class="code-quote">"{size}[KB] is too big"</span>/&gt;
</pre>
</blockquote>


<h5><a name="FileUpload2.x-AddingFileWithDragAndDropFeature"></a>Adding file(s) with drag and drop feature.</h5>

<p>This feature is allow users to add files by dragging from out of browser (For example: file manager or desktop). It
    is supported only for browsers, which fully support HTML5 File API such as Chrome and Firefox.
    <b><cite>FileUpload</cite></b> component is provide drop target area inside component but if you need it somewhere
    else, component allows to specify external drop target area instead of default one. You can customize drop target
    area appearance with the following attributes.</p>

<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Attribute</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dropTargetStyle</b>/<b>dropTargetClass</b></td>
            <td class="confluenceTd"> A style for dropTarget.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dropTargetDragoverStyle</b>/<b>dropTargetDragoverClass</b></td>
            <td class="confluenceTd"> A dragover style for drop target.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>dropTargetText</b></td>
            <td class="confluenceTd"> The drop target text displayed.</td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>externalDropTarget</b></td>
            <td class="confluenceTd"> Define an id of element which will be used as dropTarget for this component
                instead of built-in component's drop target.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<h5><a name="FileUpload2.x-Externalbrowsebuttonfeature."></a>External browse button feature.</h5>

<p>Additional <b>externalBrowseButton</b> string attribute refers to a user-defined Browse button by its id, so that
    when that button is clicked, the appropriate file upload component's Browse dialog is shown. If this attribute is
    specified, then the built-in Browse button of the File Upload component itself is not shown.</p>

<h5><a name="FileUpload2.x-Showinpopupfeature."></a>Show in popup feature.</h5>

<p>Can be added by <b>showInPopup</b> boolean attribute which specifies whether the upload progress with a related
    information should be shown in-place in an upload component itself, or in a separate pop-up window. When this
    attribute is set to true, the upload component itself will only display a browse button (unless external browse
    button is specified), and the reset is displayed in a pop-up window.</p>

<p>When the showInPopup attribute is shown to true, it is possible to control the popup's alignment by adding the &lt;o:position&gt;
    tag into the &lt;o:singleFileUpload&gt; or &lt;o:multipleFileUpload&gt; tag. This tag will have the following
    attributes:</p>
<ul class="alternate" type="square">
    <li><b>by</b> – a reference to a component by which the popup should be aligned. This attribute is optional and the
        default reference component is a browse button.
    </li>
    <li><b>horizontalAlignment, verticalAlignment, horizontalDistance, verticalDistance</b> – specify how the file
        upload popup will be aligned relative to the reference component, specified by the "by" attribute.
    </li>
</ul>


<p>If you'd like to customize Close button you can specify text's value in the attribute <b>cloaseButtonText</b> or
    specify declaration in the <b>closeButton</b> facet.</p>

<h4><a name="FileUpload2.x-ClientSideEvents"></a>Client-Side Events</h4>

<p>The <b><cite>FileUpload</cite></b> component supports a set of standard client-side events such as <b>onblur</b>, <b>onchange</b>,
    <b>onclick</b>, <b>oncontextmenu</b>, <b>ondblclick</b>, <b>onkeyup</b>, <b>onkeydown</b>, <b>onkeypress</b>, <b>onfocus</b>,
    <b>onmousedown</b>, <b>onmouseover</b>, <b>onmouseup</b>, <b>onmouseout</b>, <b>onmousemove</b>.</p>

<p>In addition, it supports the following <b><cite>FileUpload</cite></b> specific client-side events:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Event attribute name</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onstart</b></td>
            <td class="confluenceTd"> Occurs when upload (single or multiple) starts. You can get files from event:
                e.files or e.file - depends on <b><cite>FileUpload</cite></b> tag you are using: <u>&lt;o:multipleFileUpload&gt;</u>
                or <u>&lt;o:singleFileUpload&gt;</u></td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onend</b></td>
            <td class="confluenceTd"> Occurs when upload for all files (or one, in case of a single file upload)
                completes. You can get files from event: e.files or e.file - depends on <b><cite>FileUpload</cite></b>
                tag you are using: <u>&lt;o:multipleFileUpload&gt;</u> or <u>&lt;o:singleFileUpload&gt;</u></td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onfilestart</b></td>
            <td class="confluenceTd"> Occurs when file upload(for current one) starts. You can get the current file from
                event: e.file
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onfileinprogress</b></td>
            <td class="confluenceTd"> Occurs when progress of file upload changes. You can get the current file from
                event: e.file
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onfileend</b></td>
            <td class="confluenceTd"> Occurs when file upload(for current one) completes. You can get the current file
                from event: e.file
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>onwrongfiletype</b></td>
            <td class="confluenceTd"> Occurs when user is trying to add file with not appropriate extension(which you
                specified in <b>acceptedFileTypes</b> attribute.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"><b>ondirectorydropped</b></td>
            <td class="confluenceTd"> Only for HTML5-supported browsers - occurs when the user is trying to drop folder
                in drop target for files.
            </td>
        </tr>
        </tbody>
    </table>
</div>


<blockquote>
    <img src="https://github.com/TeamDev-Ltd/OpenFaces/blob/master/wikiResources/warning.gif">
    Note that, if you want to remove default behavior for <b>onwrongfiletype</b> and <b>ondirectorydropped</b> events,
    your handler function should return false.
</blockquote>

<p>Such events as <b>onstart</b>, <b>onend</b>, <b>onfilestart</b>, <b>onfileinprogress</b> and <b>onfileend</b> are
    provide information about file(s).<br>
    If you are using <u>&lt;o:multipleFileUpload&gt;</u> tag, to get files from <b>onstart</b> and <b>onend</b> events,
    refer to <i>e.files</i> instead of <i>e.file</i></p>


<pre class="code-java">&lt;script type=<span class="code-quote">"text/javascript"</span>&gt;
      function fileUploaded(e){
        <span class="code-keyword">var</span> file = e.file;
        alert(<span class="code-quote">"File :"</span> + file.getName() + <span class="code-quote">" has size:"</span> + file.getSize());
      }

      function allFilesUploaded(e) {
        <span class="code-keyword">var</span> files = e.files;
        <span class="code-keyword">var</span> result = "";
        <span class="code-keyword">for</span> (<span class="code-keyword">var</span> i = 0; i &amp;lt; files.length; i++) {
          <span class="code-keyword">var</span> file = files[i];
          result += <span class="code-quote">"File :"</span> + file.getName() + <span>" has size:"</span>
                    + file.getSize() + <span class="code-quote">"\n"</span>;
        }
        alert(result);
      }
&lt;/script&gt;
&lt;o:multipleFileUpload completionListener=<span class="code-quote">"#{FileUploadBean.complete}"</span>
                      onfileend=<span class="code-quote">"fileUploaded(event)"</span>
                      onend=<span class="code-quote">"allFilesUploaded(event)"</span>
/&gt;
</pre>



<h4><a name="FileUpload2.x-ClientSideAPI"></a>Client-Side API</h4>


<h5><a name="FileUpload2.x-ClientSideApiForSingleFileUpload"></a>Client-Side API for single <b><cite>FileUpload</cite></b>
</h5>

<p>There is a only one method for single FileUpload component: getFile() which returns a current File object.</p>

<h5><a name="FileUpload2.x-ClientSideApiForMultipleFileUpload"></a>Client-Side API for multiple <b><cite>FileUpload</cite></b>
</h5>

<p>All client-side API methods for the <u>&lt;o:multipleFileUpload&gt;</u> tag are listed in the following table:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> Method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"> getFiles()</td>
            <td class="confluenceTd"> Returns an array of File's object.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> uploadAllFiles()</td>
            <td class="confluenceTd"> Uploads all added files, which are not uploaded yet.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> removeAllFiles()</td>
            <td class="confluenceTd"> Removes all files and their information windows. Make sure, that there is no files
                which upload is in progress.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"> stopAllUploads()</td>
            <td class="confluenceTd"> Stops all files which are uploading now.</td>
        </tr>
        </tbody>
    </table>
</div>


<p>The client side File object has the following methods:</p>
<div class="table-wrap">
    <table class="confluenceTable">
        <tbody>
        <tr>
            <th class="confluenceTh"> File object method</th>
            <th class="confluenceTh"> Description</th>
        </tr>
        <tr>
            <td class="confluenceTd"> getName()</td>
            <td class="confluenceTd"> Returns the name of the file.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> getStatus()</td>
            <td class="confluenceTd"> Returns the upload status of the file.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> getSize()</td>
            <td class="confluenceTd"> Returns the size of the file.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> getProgress()</td>
            <td class="confluenceTd"> Returns the upload progress of the file.</td>
        </tr>
        <tr>
            <td class="confluenceTd"> remove()</td>
            <td class="confluenceTd"> Removes the file and it's information window if it's upload not in progress. This
                method can be applied to the file in case if it's already uploaded or it's not started upload yet.
            </td>
        </tr>
        <tr>
            <td class="confluenceTd"> stopUpload()</td>
            <td class="confluenceTd"> Stops the upload of file.</td>
        </tr>
        </tbody>
    </table>
</div>