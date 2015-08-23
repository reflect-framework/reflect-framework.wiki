<A name="The Service Layer"><H1>The Service Layer</H1></A> 

 <P>
 The <A href="03-The-Service-Layer">ServiceLayer</A> (sometimes also called <A href="application layer">application layer</A>) gives the user access to the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s so that the user can work on them.
 </P>
 <P>The <A>ServiceContainer</A> is an <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A> that
 represents the <A href="03-The-Service-Layer">ServiceLayer</A> and holds and manages
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s. </P>
 <P>
 Note that the <A href="03-The-Service-Layer">ServiceLayer</A> is a middle layer (see
 <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>):
 <UL>
 <LI>
 The <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s have NO references to objects in the
 <A href="06-The-UserInterface-Layer">UserInterfaceLayer</A></LI>
 <LI>The <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s may have references to the objects in the
 lower <A href="02-The-Domain-Layer">DomainLayer</A>, <A href="04-The-Infrastructure-Layer">InfrastructureLayer</A> and
 <A href="05-The-Provider-Layer">ProviderLayer</A>, but not visa versa!</LI>
 </UL>
 </P>
 <A name="Service Objects"><H2>Service Objects</H2></A> 

 <P>
 The word 'service' implies:
 <UL>
 <LI>
 There is a client that needs to be served. For the IntrospectFramework this
 is the user, trough the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A></LI>
 <LI>There are activities\ operations. For the IntrospectFramework these are
 defined as <A href="07-Action-Methods">ActionMethod</A>'s</LI>
 <LI>An activity\ operation is done with other things. For the
 IntrospectFramework these operations are done with or on <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>
 s trough <A href="07-Action-Methods">ActionMethod</A> parameters and return values</LI>
 </UL>
 </P>
 Eric Evans explains in his book <A href="https://en.wikipedia.org/wiki/Domain-driven_design">Domain Driven
 Design</A>, that a good <A href="03-The-Service-Layer#service-objects">ServiceObject</A> has three characteristics:
 <UL>
 <LI>
 The operation relates to a domain concept that is not a natural part of a
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> (Entities or Value Objects).</LI>
 <LI>The interface is defined in terms of other elements of the domain model.</LI>
 <LI>The operation is state-less</LI>
 </UL>
 These characteristics are discussed in more detail in the following
 paragraphs.
 
 <H3>Service objects operations relates to a domain concept that is not a
 natural part of a DomainObject</H3>
 <P>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s contain <A href="07-Action-Methods#action-methods-for-service-objects">ServiceObjectActionMethod</A>s. The
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays these methods as menu items and
 invokes these methods once a user clicks on the menu item.
 <A href="07-Action-Methods#action-methods-for-service-objects">ServiceObjectActionMethod</A>s create or retrieve <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s
 where the user does not have an existing <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> to navigate
 from.
 </P>
 <H3>Service objects define an interface in terms of the domain model</H3>
 <P>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s basically provides the user (via the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A>) access to <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s, so that the
 user can work on them (via the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A>).
 </P>
 
 <H3>Service objects are state-less</H3>
 <P>
 Quoting Eric Evans: &ldquo;<A href="03-The-Service-Layer#service-objects">ServiceObject</A>s should be state-less. State-less
 here means that any client can use any instance of the <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s
 without regard to the instance&rsquo;s individual history. The execution of the
 service will use information that is accessible globally, and may even change
 that global information (have side-effects). But it does not hold state of
 its own that affects its behavior, as most domain objects do.&quot;
 </P>
 <P>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s do not have state and therefore should not have
 properties (no getter and setter methods). My personal opinion is that a
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A> with state is a <A href="http://en.wikipedia.org/wiki/Code_smell">code-smell</A>, which you can
 solve by moving the <A href="07-Action-Methods#action-methods-for-service-objects">ServiceObjectActionMethod</A>s that share state
 (fields) to new or existing <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s.
 </P>
 <H3>Service Objects should be flat</H3>
 <P>
 <A href="https://en.wikipedia.org/?title=Object-oriented_programming"> Object
 Orientated Programming</A> favors to put business logic and the validation
 logic into the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s (and sometimes
 <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s) as much as possible.
 <A href="07-Action-Methods#action-methods-for-service-objects">ServiceObjectActionMethod</A>s should therefore not contain business
 logic or validation logic, but delegate the work to collaborations of
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s and <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s, in order to prevent
 the <A href="http://martinfowler.com/bliki/AnemicDomainModel.html">Anemic
 Domain Model</A> - <A href="http://en.wikipedia.org/wiki/Anti-pattern">anti-pattern</A>.
 </P>
 <P></P>
 <H3>A web shop example</H3>
 <UL>
 <LI>The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> class calls the
 <A href="07-Action-Methods#action-methods-for-service-objects">ServiceObjectActionMethod</A> findProduct(searchCriteria) method on
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>: ProductService</LI>
 <LI>This method will call the findProduct on the <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>
 : ProductRepository</LI>
 <LI>This method will return a list of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s that meet the
 search criteria</LI>
 <LI>The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the found list of
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s as a table in a new tab.</LI>
 </UL>
 
 
 <H3>Naming</H3>
 <P>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s are normally named after the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s
 that they service and have the suffix 'Service' (e.g. CustomerService,
 OrderService, etc).
 </P>
 
 <H3>Construction</H3>
 <P>
 The principle of &ldquo;naked objects&rdquo; is that any <A href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">'Plain Old Java
 Object' (POJO)</A> can function as a <A href="03-The-Service-Layer#service-objects">ServiceObject</A>. In other words: a
 service class does not have to inherit from any special class, nor implement
 any particular interface, nor have any specific attributes.
 </P>
 <P>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s are instiantated by the <A href="01-The-Introspect-Framework">IntrospectFramework</A>,
 and therefore need to be registered to the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getServiceClasses()</A> method.
 </P>
 In example:
 
 
```
 public class WebShop extends IntrospectApplicationFor... {
 	@Override
 	public List<Class<?>> getServiceClasses() {
 		List<Class<?>> serviceClasses = new ArrayList<>();
 		serviceClasses.add(ProductService.class);
 		serviceClasses.add(ShoppingCartService.class);
 		serviceClasses.add(OrderService.class);
 		return serviceClasses;
 	}
 	// etc...
 }
 
```
 <P>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s can have references to other objects. These objects
 are injected into the ServiceObject (see the
 <A href="01-The-Introspect-Framework#constructor-injection">ConstructionInjection</A> section)
 </P>
 
 <H3>Service object members</H3>
 <P>
 Service objects contain:
 <UL>
 <LI><A href="07-Action-Methods#action-methods-for-service-objects">ServiceObjectActionMethod</A>s: that define user actions</LI>
 <LI>Methods: that define <A href="08-Object-behavior">ObjectBehavior</A></LI>
 <LI>Annotations: that define <A href="08-Object-behavior">ObjectBehavior</A></LI>
 </UL>
 These members are discussed in more detail in the following paragraphs.
 </P>
 <A name="Action Methods"><H2>Action Methods</H2></A> 
<P><A href="03-The-Service-Layer#service-objects">ServiceObject</A>s are all about <A href="07-Action-Methods">ActionMethod</A>s that represent the main menu items (see section <A href="07-Action-Methods#action-methods-for-service-objects">ServiceObjectActionMethod</A>)
</P>
 
 

---
<A href="02-The-Domain-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="04-The-Infrastructure-Layer">Next&gt;</A>