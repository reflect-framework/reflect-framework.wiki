<div id="content">
 <h1 id="IntrospectInfrastructureProjects">Introspect Infrastructure Projects</h1> 
 <p><a id="Reference_IntrospectInfrastructureProjects"></a> </p>
 <p> Depending on your application you are creating, you might need different InfrasturcoreObjects to communicate with databases (repositories), mail servers (email clients), web servers (e.g. SOAP or restful clients), etc. The <a href="01-The-Introspect-Framework">IntrospectFramework</a> comes with several <a href="11-Introspect-Infrastructure-Projects">IntrospectInfrastructureProjects</a> that you can optionally use and/or extend. </p>
 <p> Before you can use an <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a>, you need to register an <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a> by overwriting the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication.getInfrastructureClasses()</a> method. </p> 
 <p> U can use an <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a> in a <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> or <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a> by adding the <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a> as a parameter of the constructor and linking it to a private final field. </p> 
 <p> The following sections will describe the optional <a href="11-Introspect-Infrastructure-Projects">IntrospectInfrastructureProjects</a> that come with the <a href="01-The-Introspect-Framework">IntrospectFramework</a>. </p>
 <h2 id="IntrospectInfrastructureProjects_TODO">TODO</h2> 
 <p> {@include ...} </p> 
 <p></p> 
</div>