<A name="The Service Layer"><H1>The Service Layer</H1></A>
 

 <P>
 The <A href="03-The-Service-Layer">ServiceLayer</A> (sometimes also called <A href="application layer">application layer</A>) gives the user access to the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s so that the user can work on them.
 </P>
 <P>The <A>ServiceContainer</A> is an <A href="01-The-Introspect-Framework#dependency-injection">IntrospectContainer</A> that
 represents the <A href="03-The-Service-Layer">ServiceLayer</A> and holds and manages
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s. </P>
 <P>
 Note that the <A href="03-The-Service-Layer">ServiceLayer</A> is a middle layer(see
 <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>):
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
 The word 'service' implies: <UL>
 <LI>
 There is a client that needs to be served (the user, trough the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A>)</LI>
 <LI>There are activities\ operations (defined as <A>ActionMethod</A>'s)</LI>
 <LI>An activity\ operation is done with other things ( <A>ActionMethod</A> parameters and return values should be <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s)</LI>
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
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s contain <A href="03-The-Service-Layer#action-methods">ServiceObjectActionMethod</A>s. The
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays these methods as menu items and
 invokes these methods once a user clicks on the menu item.
 <A href="03-The-Service-Layer#action-methods">ServiceObjectActionMethod</A>s create or retrieve <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s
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
 According to Eric Evans: <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s should be state-less.
 State-less here means that any client can use any instance of the
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s without regard to the instance&#8217;s individual history.
 The execution of the service will use information that is accessible
 globally, and may even change that global information (have side-effects).
 But it does not hold state of its own that affects its behavior, as most
 domain objects do.
 </P>
 <P>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s do not have state and therefore should not have
 properties (no getter and setter methods). My personal opinion is that a
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A> with state is a <A href="http://en.wikipedia.org/wiki/Code_smell">code-smell</A>, which you can
 solve by moving the <A href="03-The-Service-Layer#action-methods">ServiceObjectActionMethod</A>s that share state
 (fields) to an new or existing <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s.
 </P>
 <H3>Service Objects should be flat</H3>
 <P>
 <A href="https://en.wikipedia.org/?title=Object-oriented_programming"> Object
 Orientated Programming</A> favors to put business logic and the validation
 logic into the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s (and sometimes
 <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s) as much as possible.
 <A href="03-The-Service-Layer#action-methods">ServiceObjectActionMethod</A>s should therefore not contain business
 logic or validation logic, but delegate the work to collaborations of
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s and <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>, in order to prevent
 the <A href="http://martinfowler.com/bliki/AnemicDomainModel.html">Anemic
 Domain Model</A> - <A href="http://en.wikipedia.org/wiki/Anti-pattern">anti-pattern</A>.
 </P>
 <P></P>
 <H3>A web shop example</H3>
 <UL>
 <LI>The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> class calls the
 <A href="03-The-Service-Layer#action-methods">ServiceObjectActionMethod</A> findProduct(searchCriteria) method on
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>: ProductService</LI>
 <LI>This method will call the findProduct on <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>:
 ProductRepository</LI>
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
 The principle of &#8220;naked objects&#8221; is that any <A href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">'Plain Old Java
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
 	&#64;Override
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
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s can have references to other objects. These reference
 objects are injected into the <A href="03-The-Service-Layer#service-objects">ServiceObject</A> as constructor parameter
 during the creation of the <A href="03-The-Service-Layer#service-objects">ServiceObject</A> by the
 <A href="01-The-Introspect-Framework">IntrospectFramework</A> (by the <A>ServiceContainer</A>). This
 constructor can than be linked to a private final field, so that it can be
 used throughout the <A href="03-The-Service-Layer#service-objects">ServiceObject</A>.
 </P>
 In example:
 
 
```
 public class ProductService {
 
 	private final ProductRepository productRepository;
 
 	public ProductService(ProductRepository productRepository) {
 		this.productRepository = productRepository;
 	}
 
 	&#064;GenericReturnType(Product.class)
 	public List&lt;Product&gt; findProduct(ProductSearchCritiria searchCritiria) {
 		return productRepository.findProduct(searchCritiria);
 	}
 
 	// other action methods...
 }
 
```
 <P>
 Note that you can only inject reference object types (use constructor
 parameters types) that are known to the <A href="01-The-Introspect-Framework">IntrospectFramework</A>.
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s can be injected with the following types (see also
 <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>):
 <UL>
 <LI>The <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> class</LI>
 <LI>Types registered to the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getServiceClasses()</A>
 method</LI>
 <LI>Types registered to the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getDomainClasses()</A>
 method</LI>
 <LI>Types registered to the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getInfrastructureClasses()</A> method</LI>
 <LI>The <A href="05-The-Provider-Layer#provider-objects">Provider</A> classes</LI>
 </UL>
 </P>
 <P>
 Note that it is good practice to link the constructor parameter (reference
 object) to a <A href="https://en.wikibooks.org/wiki/Java_Programming/Keywords/private">private</A> <A href="https://en.wikipedia.org/wiki/Final_(Java)#Final_variables">final</A>
 field, so that it is encapsulated and immutable.
 </P>
 <P>
 Note that that if your <A href="03-The-Service-Layer#service-objects">ServiceObject</A> needs a lot of references to
 other objects (too many constructor parameters), your <A href="03-The-Service-Layer#service-objects">ServiceObject</A>
 has most likely to many responsibilities, which could be solved by splitting
 up a <A href="03-The-Service-Layer#service-objects">ServiceObject</A>.
 </P>
 
 <H3>Presentation</H3> TODO main menu's, object menu's, property menu's <BR>
 
 <H3>Service object members</H3>
 <P>
 Service objects contain:
 <UL>
 <LI><A href="03-The-Service-Layer#action-methods">ServiceObjectActionMethod</A>s: that define user actions</LI>
 <LI>Methods: that define <A href="07-Object-behavior">ObjectBehavior</A></LI>
 <LI>Annotations: that define <A href="07-Object-behavior">ObjectBehavior</A></LI>
 </UL>
 These members are discussed in more detail in the following paragraphs.
 </P>
 <A name="Action Methods"><H2>Action Methods</H2></A> 

 <P>
 An action is a method in a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or <A href="03-The-Service-Layer#service-objects">ServiceObject</A> that
 is displayed by the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> as a menu item. An
 <A>ActionMethod</A> is invoked by the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> when
 the user clicks on the menu item.
 </P>
 <H3>Action Methods for Service Objects</H3>
 <P>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s always have one ore more <A>ActionMethod</A>s.
 </P>
 <UL>
 <LI>These <A>ActionMethod</A>s are displayed by the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> as menu options in the main menu or in a form
 tab that represents the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>.</LI>
 <LI>Examples: an CustomerService object may have an <A>ActionMethod</A> such
 as findCustomer(CustomerSearchArgument searchArgument).</LI>
 </UL>
 
 <P>
 <A href="https://en.wikipedia.org/?title=Object-oriented_programming"> Object
 Orientated Programming</A> favors to put business logic and the validation
 logic into the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s (and sometimes
 <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s) as much as possible.
 <A href="03-The-Service-Layer#action-methods">ServiceObjectActionMethod</A>s should therefore not contain business
 logic or validation logic, but delegate the work to collaborations of
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s and <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s, in order to prevent
 the <A href="http://martinfowler.com/bliki/AnemicDomainModel.html">Anemic
 Domain Model</A> - <A href="http://en.wikipedia.org/wiki/Anti-pattern">anti-pattern</A>.
 </P>
 
 
 
 

 <H3>Action Methods Convention</H3>
 <P>
 Any method in a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or <A href="03-The-Service-Layer#service-objects">ServiceObject</A> can be an
 Action method, provided that it complies with the following convention:
 </P>
 <UL>
 <LI>The method has no parameter or a single <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> parameter</LI>
 <LI>Its return type (if any) are types recognized by the Introspect framework
 (see below)</LI>
 <LI>The method is not a getter method or a setter method (see
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>)</LI>
 <LI>The method is public (not private)</LI>
 <LI>The method is NOT static</LI>
 </UL>
 <H3>Action method names</H3>
 <P>
 The name of an <A>ActionMethod</A> should describe the action and match the
 <A href="http://martinfowler.com/bliki/UbiquitousLanguage.html">Ubiquitous
 Language</A> (in terms understood by both users and developers). Keep in mind
 that the goal of a user is almost never to create, update or delete objects.
 Method names like: createPerson, updatePerson and removePerson should
 therefore be avoided where possible. Method names like registerNewBirth,
 registerMarriage, registerPersonDeceased would be better names.
 </P>
 <H3>Action method parameter</H3>
 <P>
 An action method either has no parameter or a single <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> as
 a parameter. If not, the Introspect Framework will not recognize a method as
 an <A>ActionMethod</A>.
 </P>
 <H3>Action method return value</H3>
 <P>
 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> renders the output of a method, depending
 on the type of the action method return value:
 <UL>
 <LI>No return value (void method): The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will
 display a short message when the method has been executed</LI>
 <LI><A href="null">A
 primitive data type</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will display a
 message dialog that displays the return value after the method is been
 executed</LI>
 <LI>A <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> in a form on a new tab.</LI>
 <LI>A <A href="http://en.wikipedia.org/wiki/Java_collections_framework">collection</A>
 of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s in table on a new tab. Note that you will need to annotate the
 Action method with a @<A>GenericReturnType</A> annotation in which you need
 to define the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> type.</LI>
 <LI>A URI: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the contents of the
 URI on a new tab.</LI>
 <LI>A <A>DownloadStream</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will open a
 "Save as" dialog" so that the file can be down loaded.</LI>
 </UL>
 </P>
 <H3>Action execution modes</H3> <A>ActionMethod</A>s can be annotated, so
 that the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> knows how the <A>ActionMethod</A>
 needs to be invoked after the user has clicked on the corresponding menu
 item.
 <UL>
 <LI>@<A>ExecutionMode</A>(<A>ExecutionModeType.EXECUTE_METHOD_DIRECTLY</A>
 ): executes the method directly without user intervention</LI>
 <LI>@<A>ExecutionMode</A>(
 <A>ExecutionModeType.EXECUTE_METHOD_AFTER_CONFORMATION</A>): the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> opens a confirmation dialog. The method is
 executed after the user activates the confirmation button. The method is NOT executed
 when the user cancels the confirmation dialog.</LI>
 <LI>@<A>ExecutionMode</A>(
 <A>ExecutionModeType.EDIT_PARAMETER_THAN_EXECUTE_METHOD_OR_CANCEL</A>): the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> opens a form on a new tab, so that the user
 can modify (edit) the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>. The method is executed with the
 edited <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> as the method parameter, when the user clicks the
 confirmation button on the button bar. The method is NOT executed when the
 user clicks on cancel in the bottom bar.</LI>
 </UL>
 <H3>Action behavior</H3> You can specify certain things about both the
 behavior and presentation of actions methods, such as their display name,
 icon, visibility, enabled state, etc with help of annotations or behavior
 methods. See chapter on <A href="07-Object-behavior">ObjectBehavior</A>.
 
 
 

---
<A href="02-The-Domain-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="04-The-Infrastructure-Layer">Next&gt;</A>