<A name="The Infrastructure Layer"><H1>The Infrastructure Layer</H1></A> 

 <P>
 The <A>InfrastructureLayer</A> contains <A>InfrastructureObject</A>'s that
 provide generic technical capabilities to support the higher layers.
 </P>
 <P> The <A>InfrastructureLayer</A> is also know as:
 <UL>
 <LI><A href="http://en.wikipedia.org/wiki/Data_access_layer">Data access
 layer</A></LI>
 <LI><A href="http://en.wikipedia.org/wiki/Persistence_layer">Persistence
 layer</A></LI>
 <LI>Logging Layer</LI>
 <LI>Networking Layer</LI>
 <LI>And other services which are required to support the <A>ServiceLayer</A>
 or <A>DomainLayer</A></LI>
 </UL>
 </P>
 <P>
 The <A>InfrastructureContainer</A> is an <A>DependencyInjectionContainer</A> that
 represents the <A>InfrastructureLayer</A> and holds and manages
 <A>InfrastructureObject</A>s.<BR>
 </P>

 Note that the <A>InfrastructureLayer</A> is a middle layer (see
 <A>IntrospectArchitecture</A>):
 <UL>
 <LI>
 The <A>InfrastructureObject</A>s have NO references to objects in the upper
 <A>UserInterfaceLayer</A>, <A>ServiceLayer</A> nor <A>DomainLayer</A></LI>
 <LI>The <A>InfrastructureObject</A>s may have references to the objects in
 the lower <A>ProviderLayer</A>, but not visa versa!</LI>
 </UL>
 <A name="Infrastructure Objects"><H2>Infrastructure Objects</H2></A> 

 <P>
 <A>InfrastructureObject</A>s provide generic technical capabilities to
 support the higher layers. <A>InfrastructureObject</A>s communicate with
 other systems such as external hardware (like disks), databases,
 web-services, etc...
 </P>
 <H3>Function and naming of InfrastructureObjects</H3>
 <P>
 The name of an <A>InfrastructureObject</A>s depends on what it does. It is
 common practice to use the following naming:
 <UL>
 <LI>Communicating with a <A href="https://en.wikipedia.org/wiki/Database">database</A>:<BR>
 class names end with 'Repository', e.g.: CustomerRepository, OrderRepository,
 etc...</LI>
 <LI>Communicating with a <A href="null">web-service</A>:<BR>
 class names end with 'Client', e.g.: EmailClient, GoogleMapsClient,
 SOAPClient, etc..</LI>
 <LI>Creating objects with a <A href="https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)">factory</A> class:<BR>
 class names end with 'Factory', e.g.: ReportFactory, etc..</LI>
 <LI><A href="https://en.wikipedia.org/wiki/Logfile">Logging</A>:<BR>
 class names end with 'Logger'</LI>
 </UL>
 </P>
 <H3>Construction</H3>
 <P>
 The principle of &#8220;naked objects&#8221; is that any <A href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">'Plain Old Java
 Object' (POJO)</A> can function as a <A>InfrastructureObject</A>. In other
 words: a <A>InfrastructureObject</A> class does not have to inherit from any
 special class, nor implement any particular interface, nor have any specific
 attributes.
 </P>
 <P>
 You can:
 <UL>
 <LI>
 write new <A>InfrastructureObject</A>s.</LI>
 <LI>reuse <A>InfrastructureObject</A>s from existing projects</LI>
 <LI>use or extend one of the <A>InfrastructureObject</A>s of one of the
 <A>Introspect</A>Infrastructure projects. Open the type hierarchy of the
 <A>InfrastructureObject</A>, to see all these convenience classes</LI>
 <LI>or use or extend <A>InfrastructureObject</A>s from other (open source)
 projects</LI>
 </UL>
 <A>InfrastructureObject</A>s can have references to other objects. These objects are
 injected into the InfrastructureObjects (see the <A>ConstructionInjection</A>
 section.)
 </P>
 <H3>Infrastructure Object Presentation</H3>
 <P>
 The methods of infrastructure object are unknown to the
 <A>UserInterfaceController</A> and are not displayed on the <A href="https://en.wikipedia.org/wiki/User_interface">User Interface</A>.</P>

 
 
 

---
<A href="03-The-Service-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="05-The-Provider-Layer">Next&gt;</A>