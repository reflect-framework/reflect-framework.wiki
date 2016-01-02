<div id="content">
 <h1 id="IntrospectProviderProjects">Introspect Provider Projects</h1> 
 <p><a id="Reference_IntrospectProviderProjects"></a> </p>
 <p> <a href="05-The-Provider-Layer#TheProviderLayer_ProviderObjects">Provider</a> objects can have different implementations. Depending on the type of application you can write your own implementation of a provider or use or extend one of the <a href="10-Introspect-Provider-Projects">IntrospectProviderProjects</a> that come with the framework. In example, depending on your application you might need a different <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider</a> such as: </p> 
 <ul> 
  <li>hard coded authorization</li> 
  <li>file based authorization</li> 
  <li>database authorization</li> 
  <li>web container authorization (e.g. <a href="https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html">Apache Tomcat Realm</a>)</li> 
  <li><a href="https://nl.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol">LDAP</a></li> 
  <li><a href="https://nl.wikipedia.org/wiki/Active_Directory">Active directory</a></li> 
  <li>or other</li> 
 </ul> 
 <p> If you wish to use a non default <a href="05-The-Provider-Layer#TheProviderLayer_ProviderObjects">Provider</a>, you need to register a <a href="05-The-Provider-Layer#TheProviderLayer_ProviderObjects">Provider</a> by overwriting the matching <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication.get ...ProviderClass()</a> method. </p> 
 <p> The following sections will describe the optional <a href="10-Introspect-Provider-Projects">IntrospectProviderProjects</a> that come with the <a href="01-The-Introspect-Framework">IntrospectFramework</a>. </p>
 <h2 id="IntrospectProviderProjects_IntrospectProviderTomcatAuthorization">IntrospectProviderTomcatAuthorization</h2> 
 <p> {@include ...} </p> 
 <p></p> 
</div>