<div id="content">
 <h1 id="TheProviderLayer">The Provider Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer.java"></a> </p>
 <p> The <a href="TheProviderLayer">ProviderLayer</a> contains <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_authorization_defaultauthorizationprovider.java">Provider</a> objects that provide generic <a href="TheReflectFramework">ReflectFramework</a> capabilities (<a href="cross cutting concerns">cross cutting concerns</a>) to support the higher layers (see <a href="TheReflectFramework_ArchitectureOfAnReflectApplication">ReflectArchitecture</a>) </p> 
 <p> The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providercontainer.java">ProviderContainer</a> is an <a href="TheReflectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a> that represents the <a href="TheProviderLayer">ProviderLayer</a> and holds and manages <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_authorization_defaultauthorizationprovider.java">Provider</a> Objects. </p> 
 <p></p> 
 <p> Note that this layer is the bottom layer (see <a href="TheReflectFramework_ArchitectureOfAnReflectApplication">ReflectArchitecture</a> ), which means that objects in the upper layers may haved references to <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_authorization_defaultauthorizationprovider.java">Provider</a>Objects, but not visa versa! </p> 
 <h2 id="TheProviderLayer_ProviderObjects">Provider Objects</h2> 
 <p> </p> 
 <p></p> 
</div>