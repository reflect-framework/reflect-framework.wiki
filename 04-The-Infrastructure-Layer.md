<A name="The Infrastructure Layer"><H1>The Infrastructure Layer</H1></A>
 

 The <A href="04-The-Infrastructure-Layer">InfrastructureLayer</A> is part if the <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>. <BR>
 The <A href="04-The-Infrastructure-Layer">InfrastructureLayer</A> is also know as:
 <UL><LI><A href="http://en.wikipedia.org/wiki/Data_access_layer">Data access layer</A></LI>
 <LI><A href="http://en.wikipedia.org/wiki/Persistence_layer">Persistence layer</A></LI>
 <LI>Logging Layer</LI>
 <LI>Networking Layer</LI>
 <LI>And other services which are required to support the <A href="03-The-Service-Layer">ServiceLayer</A> or <A href="02-The-Domain-Layer">DomainLayer</A></LI> 
 </UL>
 The <A href="04-The-Infrastructure-Layer">InfrastructureLayer</A> contains <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>'s that provide generic technical capabilities to support the higher layers (see <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>)<BR>
 The <A href="04-The-Infrastructure-Layer">InfrastructureLayer</A> is implemented by the <A>InfrastructureContainer</A><BR>
 Note that this layer is the bottom layer, which means that objects in the upper layers may know the objects in this layer but not visa versa! See <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>
 
 <A name="Infrastructure Objects"><H2>Infrastructure Objects</H2></A>
 

 <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s do not need to implement any interface or
 superclass.<BR>
 <BR>
 <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s are placed in the <A href="04-The-Infrastructure-Layer">InfrastructureLayer</A>
 and provide technical capabilities for the higher layers, such as:
 <UL>
 <LI>Communicating with an database (classes are named ...Repository, i.e:
 CustomerRepository, OrderRepository, etc)</LI>
 <LI>Communicating with an other system (classes are named ...Client, i.e:
 EmailClient, GoogleMapsClient, SOAPClient, etc)</LI>
 <LI>Logging (classes are named ...Logger)</LI>
 <LI>Creating value object (classes are named ...Factory, i.e: ReportFactory,
 etc)</LI>
 </UL>
 <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s can be new classes that are being developed, classes in an existing application, or existing <A>Introspect</A> classes or <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s from other open source projects

 
 
 

---
<A href="03-The-Service-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="05-The-Provider-Layer">Next&gt;</A>