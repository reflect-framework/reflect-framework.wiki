<div id="content">
 <h1 id="TheProviderLayer">The Provider Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer.java"></a> </p>
 <p> The <a href="ReferenceName_theproviderlayer">ProviderLayer</a> contains <a href="ReferenceName_reflectproviderprojects">Provider</a> objects that provide generic <a href="ReferenceName_documentation">ReflectFramework</a> capabilities (<a href="cross cutting concerns">cross cutting concerns</a>) to support the higher layers (see <a href="ReferenceName_reflectapplicationprojectsgettingstarted_reflectforjunit">ReflectArchitecture</a>) </p> 
 <p> The <a href="ReferenceName_theproviderlayer">ProviderContainer</a> is an <a href="ReferenceName_theuserinterfacelayer">DependencyInjectionContainer</a> that represents the <a href="ReferenceName_theproviderlayer">ProviderLayer</a> and holds and manages <a href="ReferenceName_reflectproviderprojects">Provider</a> Objects. </p> 
 <p></p> 
 <p> Note that this layer is the bottom layer (see <a href="ReferenceName_reflectapplicationprojectsgettingstarted_reflectforjunit">ReflectArchitecture</a> ), which means that objects in the upper layers may haved references to <a href="ReferenceName_reflectproviderprojects">Provider</a>Objects, but not visa versa! </p> 
 <h2 id="TheProviderLayer_ProviderObjects">Provider Objects</h2> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_urlprovider.java"></a> </p> 
 <p> You can use custom URL's or <a href="ReferenceName_theproviderlayer_providerobjects_fonticonurlprovider">ReflectUrl</a>'s that are translated to normal URL's using <a href="ReferenceName_reflectproviderprojects">UrlProvider</a>s. <a href="ReferenceName_reflectproviderprojects">UrlProvider</a>s need to be registered with the <a href="ReferenceName_reflectinfrastructureprojects">ReflectApplication.getUrlProviderClasses()</a> so that they can be registered with <a href="ReferenceName_theproviderlayer_providerobjects">URL.setURLStreamHandlerFactory()</a> (See <a href="ReferenceName_theproviderlayer_providerobjects">ReflectUrlStreamHandlerFactory</a>). The following paragraphs show examples of <a href="ReferenceName_reflectproviderprojects">UrlProvider</a>s </p> 
 <h3 id="TheProviderLayer_ProviderObjects_ApplicationUrlProvider">ApplicationUrlProvider</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_application_applicationurlprovider.java"></a> A <a href="ReferenceName_theproviderlayer_providerobjects_applicationurlprovider">ApplicationUrlProvider</a> handles a <a href="ReferenceName_theproviderlayer_providerobjects_applicationurlprovider">ApplicationUrl</a>. </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_application_applicationurl.java"></a> </p> 
 <p> A <a href="ReferenceName_theproviderlayer_providerobjects_applicationurlprovider">ApplicationUrl</a> is a <a href="ReferenceName_theproviderlayer_providerobjects_fonticonurlprovider">ReflectUrl</a> that helps to create a reference to the application folder e.g. to get a resource file </p> 
 <p> The format of a <a href="ReferenceName_theproviderlayer_providerobjects_applicationurlprovider">ApplicationUrl</a> is: reflect-application://&lt;relative path to resource&gt; </p> 
 <p> E.g.: reflect-application://images/sales.png (for a reference to the sales.png file in the application sub folder images) </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h3 id="TheProviderLayer_ProviderObjects_ClassResourceUrlProvider">ClassResourceUrlProvider</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurlprovider.java"></a> A <a href="ReferenceName_theproviderlayer_providerobjects_classresourceurlprovider">ClassResourceUrlProvider</a> handles a <a href="ReferenceName_objectbehavior_applicationicon_applicationiconmethod">ClassResourceUrl</a>. </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurl.java"></a> </p> 
 <p> A <a href="ReferenceName_objectbehavior_applicationicon_applicationiconmethod">ClassResourceUrl</a> is a <a href="ReferenceName_theproviderlayer_providerobjects_fonticonurlprovider">ReflectUrl</a> that helps to create a reference to a class resource (See <a href="ReferenceName_objectbehavior_displayname_displaynamedefault">Class.getResource(String)</a>) </p> 
 <p> The format of a <a href="ReferenceName_objectbehavior_applicationicon_applicationiconmethod">ClassResourceUrl</a> is: reflect-class-resource://&lt;class path&gt;/&lt;resource name&gt; </p> 
 <p> E.g.: reflect-class-resource://com.acme.SalesApp/sales.png; (for a sales.png file in the com.acme package, next to the SalesApp class) </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h3 id="TheProviderLayer_ProviderObjects_FontIconUrlProvider">FontIconUrlProvider</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_fonticon_fonticonurlprovider.java"></a> The <a href="ReferenceName_theproviderlayer_providerobjects_fonticonurlprovider">FontIconUrlProvider</a> resolves <a href="ReferenceName_objectbehavior_fonticon_fonticonmethod">FontIconUrl</a>s. </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_fonticon_fonticonurl.java"></a> </p> 
 <p> A <a href="ReferenceName_objectbehavior_fonticon_fonticonmethod">FontIconUrl</a> is a <a href="ReferenceName_theproviderlayer_providerobjects_fonticonurlprovider">ReflectUrl</a> that helps to create a reference to a <a href="ReferenceName_objectbehavior_applicationicon_applicationiconmethod">FontIcon</a>. </p> 
 <p> The format of a <a href="ReferenceName_objectbehavior_fonticon_fonticonmethod">FontIconUrl</a> is: reflect-font-icon://&lt;font name&gt;/&lt;font fontIconUrl&gt;#&lt;uni code&gt; </p> 
 <p> E.g.: reflect-font-icon://FontAwesome/META-INF/resources/webjars/font-awesome/4.5.0/ fonts/fontawesome-webfont.ttf#F0C9 for a menu/navigation icon </p> 
 <p> <a href="ReferenceName_objectbehavior_fonticon_fonticonmethod">FontIconUrl</a>'s can be used in your code with e.g. FontAwesomeUrl.NAVIGATION </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>