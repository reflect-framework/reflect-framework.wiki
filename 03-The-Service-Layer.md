<A name="The Service Layer"><H1>The Service Layer</H1></A>
 

 The <A href="03-The-Service-Layer">ServiceLayer</A> is part if the <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>. <BR>
 The <A href="03-The-Service-Layer">ServiceLayer</A> is also know as application layer.<BR>
 The <A href="03-The-Service-Layer">ServiceLayer</A> contains <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s.<BR>
 The <A href="03-The-Service-Layer">ServiceLayer</A> defines the jobs the software is supposed to do and
 directs the expressive domain objects to work out problems. The tasks this
 layer is responsible for are meaningful to the business or necessary for
 interaction with the application layers of other systems. This layer is kept
 thin (see Martin Fowlers article on <A href="http://martinfowler.com/bliki/AnemicDomainModel.html">Anemic Domain Model</A> on why the service
 layer should be thin). It does not contain business rules or knowledge, but
 only coordinates tasks and delegates work to collaborations of domain objects
 in the next layer down. It does not have state reflecting the business
 situation, but it can have state that reflects the progress of a task for the
 user or the program.<BR><BR>
 The <A href="03-The-Service-Layer">ServiceLayer</A> is implemented by the <A>ServiceContainer</A><BR>
 Note that this layer is a middle layer: the <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s have no knowledge of the <A href="06-The-UserInterface-Layer">UserInterfaceLayer</A> , the <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s may know the objects in the lower layers but not visa versa!
 
 <A name="Service Objects"><H2>Service Objects</H2></A>
 

 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s do not need to implement any interface or superclass.<BR>
 <BR>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s are placed in the <A href="03-The-Service-Layer">ServiceLayer</A><BR>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s contain methods that basically represent the main menu
 items in <A>UserInterfaceController</A> <BR>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s are normally named to the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s that they service (e.g. CustomerService).
 
 

---
<A href="02-The-Domain-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="04-The-Infrastructure-Layer">Next&gt;</A>