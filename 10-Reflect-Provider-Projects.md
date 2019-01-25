<div id="content">
 <h1>Reflect Provider Projects</h1> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectproviderprojects"></a> </p>
 <p> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_reflectionprovider">Provider</a> objects can have different implementations. Depending on the type of application you can write your own implementation of a provider or use or extend one of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectproviderprojects">ReflectProviderProjects</a> that come with the framework. In example, depending on your application you might need a different <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_authorization_defaultauthorizationprovider">AuthorizationProvider</a> such as: </p> 
 <ul> 
  <li>hard coded authorization</li> 
  <li>file based authorization</li> 
  <li>database authorization</li> 
  <li>web container authorization (e.g. <a href="https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html">Apache Tomcat Realm</a>)</li> 
  <li><a href="https://nl.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol">LDAP</a></li> 
  <li><a href="https://nl.wikipedia.org/wiki/Active_Directory">Active directory</a></li> 
  <li>or other</li> 
 </ul> 
 <p> If you wish to use a non default <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_reflectionprovider">Provider</a>, you need to register a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_reflectionprovider">Provider</a> by overwriting the matching <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication">ReflectApplication.get ...ProviderClass()</a> method. </p> 
 <p> The following sections will describe the optional <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectproviderprojects">ReflectProviderProjects</a> that come with the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a>. </p> 
 <h2>ReflectProviderTomcatAuthorization</h2> 
 <p> TODO </p> 
 <p></p> 
</div>