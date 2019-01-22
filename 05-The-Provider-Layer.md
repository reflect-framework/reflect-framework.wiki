<div id="content">
 <h1 id="TheProviderLayer">The Provider Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer.java"></a> </p>
 <p> The <a href="ReferenceName_ProviderLayer">ProviderLayer</a> contains <a href="ReferenceName_Provider">Provider</a> objects that provide generic <a href="ReferenceName_ReflectFramework">ReflectFramework</a> capabilities (<a href="cross cutting concerns">cross cutting concerns</a>) to support the higher layers (see <a href="ReferenceName_ReflectArchitecture">ReflectArchitecture</a>) </p> 
 <p> The <a href="ReferenceName_ProviderContainer">ProviderContainer</a> is an <a href="ReferenceName_DependencyInjectionContainer">DependencyInjectionContainer</a> that represents the <a href="ReferenceName_ProviderLayer">ProviderLayer</a> and holds and manages <a href="ReferenceName_Provider">Provider</a> Objects. </p> 
 <p></p> 
 <p> Note that this layer is the bottom layer (see <a href="ReferenceName_ReflectArchitecture">ReflectArchitecture</a> ), which means that objects in the upper layers may haved references to <a href="ReferenceName_Provider">Provider</a>Objects, but not visa versa! </p> 
 <h2 id="TheProviderLayer_ProviderObjects">Provider Objects</h2> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurlprovider.java"></a> A <a href="ReferenceName_ClassResourceUrlProvider">ClassResourceUrlProvider</a> handles a <a href="ReferenceName_ClassResourceUrl">ClassResourceUrl</a>. </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurl.java"></a> </p> 
 <p> A <a href="ReferenceName_ClassResourceUrl">ClassResourceUrl</a> is a <a href="ReferenceName_ReflectUrl">ReflectUrl</a> that helps to create a reference to a class resource (See <a href="ReferenceName_Class">Class.getResource(String)</a>) </p> 
 <p> The format of a <a href="ReferenceName_ClassResourceUrl">ClassResourceUrl</a> is: reflect-class-resource://&lt;class path&gt;/&lt;resource name&gt; </p> 
 <p> E.g.: reflect-class-resource://com.acme.SalesApp/sales.png; (for a sales.png file in the com.acme package, next to the SalesApp class) </p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>