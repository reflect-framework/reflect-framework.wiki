<div id="content">
 <h1 id="ReflectInfrastructureProjects">Reflect Infrastructure Projects</h1> 
 <p><a id="Reference_ReflectInfrastructureProjects"></a> </p>
 <p> Depending on your application you are creating, you might need different InfrasturcoreObjects to communicate with databases (repositories), mail servers (email clients), web servers (e.g. SOAP or restful clients), etc. The <a href="01-The-Reflect-Framework">ReflectFramework</a> comes with several <a href="11-Reflect-Infrastructure-Projects">ReflectInfrastructureProjects</a> that you can optionally use and/or extend. </p>
 <p> Before you can use an <a href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</a>, you need to register an <a href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</a> by overwriting the <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication.getInfrastructureClasses()</a> method. </p> 
 <p> You can use an <a href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</a> in a <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> or <a href="03-The-Service-Layer#service-objects">ServiceObject</a> by adding the <a href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</a> as a parameter of the constructor and linking it to a private final field. </p> 
 <p> The following sections will describe the optional <a href="11-Reflect-Infrastructure-Projects">ReflectInfrastructureProjects</a> that come with the <a href="01-The-Reflect-Framework">ReflectFramework</a>. </p>
 <p> TODO </p> 
 <p></p> 
</div>