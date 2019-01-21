<div id="content">
 <h1 id="TheProviderLayer">The Provider Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer.java"></a> </p>
 <p> The <a href="ReferenceName_ProviderLayer">ProviderLayer</a> contains <a href="ReferenceName_Provider">Provider</a> objects that provide generic <a href="ReferenceName_ReflectFramework">ReflectFramework</a> capabilities (<a href="cross cutting concerns">cross cutting concerns</a>) to support the higher layers (see <a href="ReferenceName_ReflectArchitecture">ReflectArchitecture</a>) </p> 
 <p> The <a href="ReferenceName_ProviderContainer">ProviderContainer</a> is an <a href="ReferenceName_DependencyInjectionContainer">DependencyInjectionContainer</a> that represents the <a href="ReferenceName_ProviderLayer">ProviderLayer</a> and holds and manages <a href="ReferenceName_Provider">Provider</a> Objects. </p> 
 <p></p> 
 <p> Note that this layer is the bottom layer (see <a href="ReferenceName_ReflectArchitecture">ReflectArchitecture</a> ), which means that objects in the upper layers may haved references to <a href="ReferenceName_Provider">Provider</a>Objects, but not visa versa! </p> 
 <h2 id="TheProviderLayer_ProviderObjects">Provider Objects</h2> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_application_applicationurlprovider.java"></a> A <a href="ReferenceName_ApplicationUrlProvider">ApplicationUrlProvider</a> handles a <a href="ReferenceName_ApplicationUrl">ApplicationUrl</a>. </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_application_applicationurl.java"></a> </p> 
 <p> A <a href="ReferenceName_ApplicationUrl">ApplicationUrl</a> is a <a href="ReferenceName_ReflectUrl">ReflectUrl</a> that helps to create a reference to the application folder e.g. to get a resource file </p> 
 <p> The format of a <a href="ReferenceName_ApplicationUrl">ApplicationUrl</a> is: reflect-application://&lt;relative path to resource&gt; </p> 
 <p> E.g.: reflect-application://images/sales.png (for a reference to the sales.png file in the application sub folder images) </p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>