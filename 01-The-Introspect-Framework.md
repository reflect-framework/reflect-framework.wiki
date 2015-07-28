<A name="The Introspect Framework"><H1>The Introspect Framework</H1></A> 
 

 <P>
 Introspect is a light weight <A href="http://en.wikipedia.org/wiki/Java_(programming_language)">Java</A> <A href="http://en.wikipedia.org/wiki/Application_framework">Application
 Framework</A>. It provides a framework for writing business like applications
 for viewing and editing information in forms and tables (not for graphical
 applications such as games)
 </P>
 <P>
 With the introspect framework you only need to create domain classes.
 Introspect provides you the user interface, without writing any user
 interface code. This means is that the Introspect Framework is ideal for
 rapid prototyping, rapid development or to learn programming (e.g. at schools
 to teach: <A href="https://en.wikipedia.org/wiki/Object-oriented_programming">Object
 Oriented Programming</A> or <A href="https://en.wikipedia.org/wiki/Domain-driven_design">Domain Driven
 Design</A>).
 </P>
 <P>
 The Introspect framework provides different user interface implementations
 that you can use for:
 <UL>
 <LI>The desktop (based on <A href="http://en.wikipedia.org/wiki/Swing_(Java)">Swing</A>)</LI>
 <LI>Mobile devices (based on <A href="http://en.wikipedia.org/wiki/Android_(operating_system)">Android</A>)</LI>
 <LI>The web (based on <A href="http://en.wikipedia.org/wiki/Vaadin">Vaadin</A>)</LI>
 <LI><A href="http://en.wikipedia.org/wiki/Command-line_interface">Command
 line</A></LI>
 <LI>And others</LI>
 </UL>
 </P>
 <P>
 If you want to start coding right now (even if you are a beginner) please go
 to the <A href="08-Getting-Started">IntrospectGettingStarted</A> section. If you want to know more about the
 Introspect Framework keep reading....
 </P>
 <A name="Why the Introspect framework was developed"><H2>Why the Introspect framework was developed</H2></A> 

 <P>
 Almost everyday new libraries, frameworks and tools are being released by the
 developer community, many of which reinvent the wheel.
 </P>
 <P>
 This is called the "Yet Another Framework Syndrome" (YAFS), or in more
 general terms "Not Invented Here" (NIH). While innovation is something we
 should all welcome, YAFS can lead to confusion and frustration for users
 because there's a big risk of it introducing more noise than value.<BR>
 </P>
 <P>
 So why did I develop a new framework while there are so many Java application
 frameworks out there?
 </P>
 <H3>Reason 1: Because its fun</H3> Probably the best reason ever!
 <H3>Reason 2: Because I wanted to learn</H3> The journey of developing yet
 another framework has thought me more than I could have learned implementing
 an existing framework. Specifically on how other frameworks solved issues
 that I run into.
 <H3>Reason 3: Because I wanted to do it different</H3> I love the thoughts
 behind the <A href="http://nakedobjects.codeplex.com/">Naked Objects
 Framework</A> (for <A href="http://en.wikipedia.org/wiki/.NET_Framework">.net</A>) and the <A href="http://isis.apache.org/">Apache Isis Framework</A> (for <A href="http://en.wikipedia.org/wiki/Java_(programming_language)">Java</A>).
 But looking at the Apache Isis Framework, there are several things I
 wanted to do it different in the <A href="01-The-Introspect-Framework">IntrospectFramework</A> (good or bad is all open for debate):
 <UL>
 <LI>The <A href="http://en.wikipedia.org/wiki/Business_logic">domain
 objects</A> and service objects (often repository objects) usually extend a
 convenience class that contains methods to interact with the Apache Isis
 framework/ object container. Extending such a class is not mandatory, because
 you can implement these methods in your objects, but to me this still ignores
 the principle of "Naked objects" or <A href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">POJO&#8217;s</A> .</LI>
 <LI><A href="http://isis.apache.org/">Apache Isis</A> uses (depends on) <A href="http://en.wikipedia.org/wiki/Apache_Maven">Maven</A>. Maven has its
 pros (managing dependencies, and standardizing the build process), but is
 also famous for its cons (difficult to configure, steep learning curve, etc,
 etc).</LI>
 <LI>I personally dislike the way Apache Isis manages the editing of objects.
 This is very tightly linked to its <A href="http://en.wikipedia.org/wiki/Persistence_framework">persistence
 framework</A>. I however believe that objects do not necessarily need to be
 persisted after its been edited. I prefer a different approach: domain
 objects can be passed to a method as a method parameter. This method
 parameter can be edited by a user before a method is executed (depending on
 how the method is annotated). The domain object/ method parameter may then be
 handled by a <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A> like a persistence service (or not
 at all).</LI>
 </UL>
 <H3>Reason 4: I could not find what I needed.</H3> I have not found an
 framework that provides an out of the box User Interface for both desktop,
 mobile devices, web interface, command line interface, etc. They are probably
 out there (Naked Objects and Isis coming close) but I haven't found one (or
 one that I liked).
 
 
 <A name="Introspect Core Values"><H2>Introspect Core Values</H2></A> 

 Introspect is designed around the following core values: <H3>Based on the
 Naked Objects Design Pattern</H3> See the Wiki page on the <A href="http://en.wikipedia.org/wiki/Naked_objects">Naked Objects Design
 Pattern</A>:
 <UL>
 <LI>All <A href="http://en.wikipedia.org/wiki/Business_logic">business
 logic</A> should be encapsulated onto the <A href="http://en.wikipedia.org/wiki/Business_object_(computer_science)">domain
 objects</A>. This principle is not unique to naked objects: it is just a
 strong commitment to <A href="null">encapsulation</A>.</LI>
 <LI>The <A href="http://en.wikipedia.org/wiki/User_interface">user
 interface</A> should be a direct representation of the domain objects, with
 all user actions consisting, explicitly, of creating or retrieving domain
 objects and/or invoking <A href="http://en.wikipedia.org/wiki/Method_(computer_science)">methods</A> on
 those objects. This principle is also not unique to naked objects: it is just
 a specific interpretation of an <A href="http://en.wikipedia.org/wiki/Object-oriented_user_interface">object-oriented user interface (OOUI)</A>.</LI>
 <LI>The user interface should be created 100% automatically from the
 definition of the domain objects. Introspect uses <A href="http://en.wikipedia.org/wiki/Reflection_(computer_science)">reflection</A> instead of code generation (hence the name of the
 <A href="01-The-Introspect-Framework">IntrospectFramework</A>).</LI>
 </UL>
 <H3>Provide a good structure for applications</H3>
 <UL>
 <LI>Enforce <A href="http://en.wikipedia.org/wiki/Separation_of_concerns">separation of
 concerns</A> (see <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>).</LI>
 <LI>Facilitate <A href="http://en.wikipedia.org/wiki/Domain-driven_design">domain driven
 design</A>.</LI>
 <LI>The Introspect Framework should not create a <A href="http://en.wikipedia.org/wiki/Vendor_lock-in">vendor lock-in</A> (not
 that there is such a thing as an Introspect Framework Vendor, since it is
 open source). <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>'s, <A href="03-The-Service-Layer#service-objects">ServiceObject</A>'s and
 <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>'s should have no (or almost no) dependencies
 with the Introspect Framework so that the Introspect Framework could easily
 (within a few hours) be replaced with another dependency injection framework
 (such as <A href="http://en.wikipedia.org/wiki/Spring_Framework">Spring</A>,
 <A href="http://en.wikipedia.org/wiki/Google_Guice">Guice</A> or <A href="http://picocontainer.codehaus.org/">Pico container</A>, etc...) or visa
 versa.</LI>
 <LI>The introspect framework exists of a few basic interfaces like
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> and <A href="05-The-Provider-Layer#provider-objects">Provider</A>s that can have multiple
 different implementations.</LI>
 </UL>
 <H3>Lightweight</H3>
 <UL>
 <LI>The Introspect framework should only be a few kilobytes in size.</LI>
 </UL>
 <H3>Simple to configure</H3> The Introspect framework has no configuration
 files (see <A href="null">&#8220;Code or configuration files&#8221;</A> section in Martin Fowlers article for the
 arguments why).<BR>
 <BR>
 There are 3 things that need to be configured:
 <UL>
 <LI>Which implementations of the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> and
 <A href="05-The-Provider-Layer#provider-objects">Provider</A>'s are going to be used by the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A>.
 </LI>
 <LI>Which <A href="03-The-Service-Layer#service-objects">ServiceObject</A> classes and <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>
 classes are going to be used by the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A>.</LI>
 <LI>The <A>Behavior</A> of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>'s and <A href="03-The-Service-Layer#service-objects">ServiceObject</A>
 's (how the domain needs to handled by the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A>)</LI>
 </UL>
 <P>
 Furthermore the Introspect framework prefers &#8220;Configure by Exception&#8221;. This
 means that the Introspect framework uses reasonable defaults wherever
 possible. These default values can be overridden by the developer.
 </P>
 <H3>No dependencies with tools</H3>
 <UL>
 <LI>No dependencies with an Integrated Development Environment or build tool.
 </LI>
 </UL>
 
 
 <A name="Introspect License"><H2>Introspect License</H2></A> 

 Introspect is an <A href="http://en.wikipedia.org/wiki/Open_source">open
 source</A> project under the <A href="http://en.wikipedia.org/wiki/GNU_Lesser_General_Public_License">GNU
 Lesser General Public License</A>. The license can be found <A href="null">here</A>.
 
 
 <A name="Architecture of an introspect application"><H2>Architecture of an introspect application</H2></A> 

 The Introspect Framework helps you to create a <A href="http://en.wikipedia.org/wiki/Multilayered_architecture">multi layer
 architecture</A> for your application. A multi layer architecture has several
 <A href="http://martinfowler.com/bliki/LayeringPrinciples.html"> design
 principles</A>:
 <UL>
 <LI>Separation of concerns (separate responsibilities within the application
 into different layers).</LI>
 <LI>Low coupling between layers, high cohesion within them.</LI>
 <LI>User interface modules should contain no business logic.</LI>
 <LI>Layers should be testable individual.</LI>
 <LI>Business logic layers contain no user interface and don't refer to user
 interface modules.</LI>
 <LI>No circular references between layers.</LI>
 <LI>Business layer only uses abstractions of technological services.</LI>
 <LI>Lower layers should not depend on upper layers.</LI>
 <LI>Layers should be shy about their internals.</LI>
 <LI>Layers may share infrastructural aspects (eg security)</LI>
 <LI>Inbound external interface modules (eg web service handlers) should not
 contain business logic.</LI>
 </UL>
 <P>
 These multi layer architecture design principles try to prevent <A href="http://en.wikipedia.org/wiki/Spaghetti_code"> spaghetti code</A>, which
 is hard to extend, hard to trouble shoot, hard to test and hard to keep <A href="http://en.wikipedia.org/wiki/Software_bug#Etymology">bug</A> free.<BR>
 </P>
 
 <P>
 There are many different opinions and definitions on the number of layers,
 the names of the layers and what each layer should do (see these <A href="https://www.google.nl/search?q=layered+architecture&tbm=isch">examples</A>). It would be nice if everyone would use the same model and
 naming. The <A href="null">definition of layers</A> from Eric Evans <A href="https://en.wikipedia.org/wiki/Domain-driven_design">Domain Driven
 Design approach</A> is likely the most commonly used. The most important thing is
 that your multi layered architecture complies with the design principles
 above.
 </P>
 
 <P>
 The <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A> uses the following layer definition, which
 is pretty close to <A href="https://en.wikipedia.org/wiki/Domain-driven_design">Eric Evans Domain
 Driven Design</A> approach.:
 <UL>
 <LI><A href="06-The-UserInterface-Layer">UserInterfaceLayer</A></LI>
 <LI><A href="03-The-Service-Layer">ServiceLayer</A> (called "application layer" by Eric Evans)</LI>
 <LI><A href="02-The-Domain-Layer">DomainLayer</A></LI>
 <LI><A href="04-The-Infrastructure-Layer">InfrastructureLayer</A></LI>
 <LI><A href="05-The-Provider-Layer">ProviderLayer</A> (extra layer for <A href="https://en.wikipedia.org/wiki/Cross-cutting_concern">cross cutting concerns</A>)</LI>
 </UL>
 </P>
 Each layer is implemented by an <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A><BR>
 <BR>
 
 <IMG src="IntrospectArchitecture.png"><BR>
 <BR>
 
 Red objects are provided by the Introspect framework<BR>
 Yellow objects need to be written or included by the developer.
 
 <A name="Dependency Injection Container"><H2>Dependency Injection Container</H2></A> 

 <P>
 The <A href="01-The-Introspect-Framework">IntrospectFramework</A> is a dependency injection framework and
 consists of several <A href="http://en.wikipedia.org/wiki/Dependency_injection">dependency
 injection containters</A>.
 </P>
 <P>
 Please read <A href="http://en.wikipedia.org/wiki/Martin_Fowler">Martin
 Fowler</A>'s easy to read <A href="http://martinfowler.com/articles/injection.html">article</A> in which
 he explains the basics dependency injection.
 </P>
 <P>
 Each <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A> is responsible for:
 <UL>
 <LI>Creating new instances of types that are registered to a
 <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A> with the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A>.get...Class() or .get...Classes() methods</LI>
 <LI>Linking dependencies (references to other objects) to these new instances
 (using constructor injection)</LI>
 <LI>Caching these new instances, if we only need one instance (like a
 singleton)</LI>
 </UL>
 </P>
 <P>
 The <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A> consists of several layers. Each layer has
 its own <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A> that is for managing the objects in the
 same layer:
 <UL>
 <LI><A href="06-The-UserInterface-Layer">UserInterfaceLayer</A>: <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> object is
 managed by a <A>UserInterfaceContainer</A>. The
 <A>UserInterfaceContainer</A> knows the <A>ServiceContainer</A></LI>
 <LI><A href="03-The-Service-Layer">ServiceLayer</A>: <A href="03-The-Service-Layer#service-objects">ServiceObject</A>'s are managed by a
 <A>ServiceContainer</A>. The <A>ServiceContainer</A> knows the
 <A>DomainContainer</A></LI>
 <LI><A href="02-The-Domain-Layer">DomainLayer</A>: <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>'s are managed by a
 <A>DomainContainer</A>. The <A>DomainContainer</A> knows the
 <A>InfrastructureContainer</A></LI>
 <LI><A href="04-The-Infrastructure-Layer">InfrastructureLayer</A>: <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>'s are managed
 by a <A>InfrastructureContainer</A>. The <A>DomainContainer</A> knows the
 <A>ProviderContainer</A></LI>
 <LI><A href="05-The-Provider-Layer">ProviderLayer</A>: <A href="05-The-Provider-Layer#provider-objects">Provider</A> object's are managed by a
 <A>ProviderContainer</A>.</LI>
 </UL>
 </P>
 
 <H3>Constructor Injection</H3>
 <P>
 

 <P>
 The <A href="01-The-Introspect-Framework">IntrospectFramework</A> favors constructor injection (see <A href="http://en.wikipedia.org/wiki/Martin_Fowler">Martin Fowler</A>'s easy to
 read <A href="null">article</A></P> for the arguments why).
 </P>
 <P>
 All objects within an <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> can have references to
 (may know) other objects. These reference objects are injected into an object
 as constructor parameter during the creation of the object by the
 <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A> of that specific layer. This constructor
 parameter can than be linked to a private final field, so that it can be used
 throughout the object.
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
 It is good practice to link the constructor parameter (reference object) to a
 <A href="https://en.wikibooks.org/wiki/Java_Programming/Keywords/private">private</A> <A href="https://en.wikipedia.org/wiki/Final_(Java)#Final_variables">final</A>
 field, so that it is <A href="https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)">encapsulated</A> and <A href="https://en.wikipedia.org/wiki/Immutable_object">immutable</A>.
 </P>
 
 <P>
 If your object needs a lot of references to other objects (too many
 constructor parameters), your object has most likely to many
 responsibilities, which could be solved by splitting up this object.
 </P>
 
 Note that you can only inject reference object types (use constructor
 parameters types) that are known to the that specific layer:
 <UL>
 <LI>The IntrospectApplication class can be injected in all layers</LI>
 <LI>You can only inject objects of the same layer or lower layers (see
 <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>). The <A href="01-The-Introspect-Framework">IntrospectFramework</A> tries to
 prevent that objects in the lower layer know (have references to) objects in
 the higher layers because this is against several design principles of an
 layered architecture</LI>
 <LI>You can only inject objects that are registered to the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> by overriding the get...Classes() or
 get...Class() methods.</LI>
 </UL>
  IntrospectArchitecture
 
 
 <A name="The Introspect Application"><H2>The Introspect Application</H2></A> 

 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> is used as initialization parameter for the
 <A>Introspect</A> framework.<BR>
 An Introspect application has several purposes:
 <UL>
 <LI>It provides the name, icon and description of the application (see
 <A href="07-Object-behavior">ObjectBehavior</A>)</LI>
 <LI>It provides the location of the distribution package (jar, war)</LI>
 <LI>It provides the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> type, needed for the
 application with the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getUserInterfaceControllerClass()</A> method. Each
 application type (commandline, swing, vaadin) requires different
 implementations of the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A></LI>
 <LI>It provides a list of <A href="03-The-Service-Layer#service-objects">ServiceObject</A> types with the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getServiceClasses()</A> method.
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s basically provide the actionable/menu items</LI>
 <LI>It provides a list of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> types that need to be created
 using dependency injection, with the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getDomainClasses()</A> method.</LI>
 <LI>It provides a list of <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A> types with the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getInfrastructureClasses()</A> method.
 <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s basically communicate to the outside world
 (i.e. data base access objects, email clients, soap clients, etc)</LI>
 <LI>It provides the <A href="05-The-Provider-Layer#provider-objects">Provider</A> types with the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.get...ProviderClass()</A> methods. <A href="05-The-Provider-Layer#provider-objects">Provider</A>
 Objects help with <A href="https://en.wikipedia.org/wiki/Cross-cutting_concern">cross cutting
 concerns</A>. Each application type (commandline, swing, vaadin) requires
 different implementations of the providers</LI>
 </UL>
 <P>
 Each application type (command line, Android, Vaadin, etc..) has its own
 implementation of <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> to help initializing the
 framework. See the type hierarchy of <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> to learn
 which classes can be used and view their java doc to learn how to use them.
 </P>
 
 <P>
 If you create a new application you will be extending one of these classes.
 You will only need to implement some of the methods mentioned above (at least
 the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getServiceClasses()</A> method).
 </P>
 
 An example of a desktop application:
 
 
```
 public class AcmeWebShop extends IntrospectApplicationForSwing {
 
 	// constructor not displayed
 
 	// main method
 
 	&#064;Override
 	public List&lt;Class&lt;?&gt;&gt; getServiceClasses() {
 		List&lt;Class&lt;?&gt;&gt; serviceClasses = new ArrayList&lt;Class&lt;?&gt;&gt;();
 		serviceClasses.add(ShoppingCartService.class);
 		serviceClasses.add(ProductService.class);
 		return serviceClasses;
 	}
 
 	&#064;Override
 	public List&lt;Class&lt;?&gt;&gt; getInfrastructureClasses() {
 		List&lt;Class&lt;?&gt;&gt; infrastructureClasses = new ArrayList&lt;Class&lt;?&gt;&gt;();
 		infrastructureClasses.add(ProductRepository.class);
 		infrastructureClasses.add(EmailClient.class);
 		infrastructureClasses.add(PaymentClient.class);
 		return infrastructureClasses;
 	}
 
 }
 
```
 <P>
 For more (detailed) examples see the <A href="08-Getting-Started">IntrospectGettingStarted</A> section.
 </P>
 
 <A name="Starting a new Introspect Project"><H2>Starting a new Introspect Project</H2></A> 

 <P>
 How you create a new Introspect application depends on the type of
 application type that you want to create.
 </P>
 <P>
 First decide on the type of application you want to create. Then look up the
 corresponding paragraph in the <A href="08-Getting-Started">IntrospectGettingStarted</A> section.
 There you will learn how to create a java project that contains an
 application class that extends the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> class. This
 class will initialize and start the <A href="01-The-Introspect-Framework">IntrospectFramework</A>. This class
 also contains methods that you need to implement to provide the
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A> classes and <A href="04-The-Infrastructure-Layer">InfrastructureLayer</A> classes that
 are required in the application.
 </P>
 
 
 

---
<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="02-The-Domain-Layer">Next&gt;</A>