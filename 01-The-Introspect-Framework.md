<div id="content">
 <h1 id="TheIntrospectFramework">The Introspect Framework</h1> 
 <p><a id="Reference_IntrospectFramework"></a> </p>
 <p> Introspect is a light weight <a href="http://en.wikipedia.org/wiki/Java_(programming_language)">Java</a> <a href="http://en.wikipedia.org/wiki/Application_framework">Application Framework</a>. It provides a framework for writing business like applications for viewing and editing information in forms and tables (not for graphical applications such as games) </p> 
 <p> With the introspect framework you only need to create domain classes. Introspect provides you the user interface, without writing any user interface code. This means is that the Introspect Framework is ideal for rapid prototyping, rapid development or to learn programming (e.g. at schools to teach: <a href="https://en.wikipedia.org/wiki/Object-oriented_programming">Object Oriented Programming</a> or <a href="https://en.wikipedia.org/wiki/Domain-driven_design">Domain Driven Design</a>). </p> 
 <p> The Introspect framework provides different user interface implementations that you can use for: </p> 
 <ul> 
  <li>The desktop (based on <a href="http://en.wikipedia.org/wiki/Swing_(Java)">Swing</a>)</li> 
  <li>Mobile devices (based on <a href="http://en.wikipedia.org/wiki/Android_(operating_system)">Android</a>)</li> 
  <li>The web (based on <a href="http://en.wikipedia.org/wiki/Vaadin">Vaadin</a>)</li> 
  <li><a href="http://en.wikipedia.org/wiki/Command-line_interface">Command line</a></li> 
  <li>And others</li> 
 </ul> 
 <p></p> 
 <p> If you want to start coding right now (even if you are a beginner) please go to the <a>IntrospectGettingStarted</a> section. If you want to know more about the Introspect Framework keep reading.... </p> 
 <h2 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped">Why the Introspect framework was developed</h2> 
 <p><a id="Reference_IntrospectWhyItWasDeveloped"></a> </p>
 <p> Almost everyday new libraries, frameworks and tools are being released by the developer community, many of which reinvent the wheel. </p> 
 <p> This is called the &quot;Yet Another Framework Syndrome&quot; (YAFS), or in more general terms &quot;Not Invented Here&quot; (NIH). While innovation is something we should all welcome, YAFS can lead to confusion and frustration for users because there's a big risk of it introducing more noise than value.<br /> </p> 
 <p> So why did I develop a new framework while there are so many Java application frameworks out there? </p> 
 <h3 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped_Reason1BecauseItsFun">Reason 1: Because its fun</h3> Probably the best reason ever! 
 <h3 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped_Reason2BecauseIWantedToLearn">Reason 2: Because I wanted to learn</h3> The journey of developing yet another framework has thought me more than I could have learned implementing an existing framework. Specifically on how other frameworks solved issues that I run into. 
 <h3 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped_Reason3BecauseIWantedToDoItDifferent">Reason 3: Because I wanted to do it different</h3> I love the thoughts behind the 
 <a href="http://nakedobjects.codeplex.com/">Naked Objects Framework</a> (for 
 <a href="http://en.wikipedia.org/wiki/.NET_Framework">.net</a>) and the 
 <a href="http://isis.apache.org/">Apache Isis Framework</a> (for 
 <a href="http://en.wikipedia.org/wiki/Java_(programming_language)">Java</a>). But looking at the Apache Isis Framework, there are several things I wanted to do it different in the 
 <a href="01-The-Introspect-Framework">IntrospectFramework</a> (good or bad is all open for debate): 
 <ul> 
  <li>The <a href="http://en.wikipedia.org/wiki/Business_logic">domain objects</a> and service objects (often repository objects) usually extend a convenience class that contains methods to interact with the Apache Isis framework/ object container. Extending such a class is not mandatory, because you can implement these methods in your objects, but to me this still ignores the principle of &quot;Naked objects&quot; or <a href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">POJO’s</a> .</li> 
  <li><a href="http://isis.apache.org/">Apache Isis</a> uses (depends on) <a href="http://en.wikipedia.org/wiki/Apache_Maven">Maven</a>. Maven has its pros (managing dependencies, and standardizing the build process), but is also famous for its cons (difficult to configure, steep learning curve, etc, etc).</li> 
  <li>I personally dislike the way Apache Isis manages the editing of objects. This is very tightly linked to its <a href="http://en.wikipedia.org/wiki/Persistence_framework">persistence framework</a>. I however believe that objects do not necessarily need to be persisted after its been edited. I prefer a different approach: domain objects can be passed to a method as a method parameter. This method parameter can be edited by a user before a method is executed (depending on how the method is annotated). The domain object/ method parameter may then be handled by a <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a> like a persistence service (or not at all).</li> 
 </ul> 
 <h3 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped_Reason4ICouldNotFindWhatINeeded">Reason 4: I could not find what I needed.</h3> I have not found an framework that provides an out of the box User Interface for both desktop, mobile devices, web interface, command line interface, etc. They are probably out there (Naked Objects and Isis coming close) but I haven't found one (or one that I liked). 
 <p></p> 
 <h2 id="TheIntrospectFramework_IntrospectCoreValues">Introspect Core Values</h2> 
 <p><a id="Reference_IntrospectCoreValues"></a> Introspect is designed around the following core values: </p>
 <h3 id="TheIntrospectFramework_IntrospectCoreValues_BasedOnTheNakedObjectsDesignPattern">Based on the Naked Objects Design Pattern</h3> See the Wiki page on the 
 <a href="http://en.wikipedia.org/wiki/Naked_objects">Naked Objects Design Pattern</a>: 
 <ul> 
  <li>All <a href="http://en.wikipedia.org/wiki/Business_logic">business logic</a> should be encapsulated onto the <a href="http://en.wikipedia.org/wiki/Business_object_(computer_science)">domain objects</a>. This principle is not unique to naked objects: it is just a strong commitment to <a href="http://en.wikipedia.org/wiki/Encapsulation_%28object-oriented_programming%29">encapsulation</a>.</li> 
  <li>The <a href="http://en.wikipedia.org/wiki/User_interface">user interface</a> should be a direct representation of the domain objects, with all user actions consisting, explicitly, of creating or retrieving domain objects and/or invoking <a href="http://en.wikipedia.org/wiki/Method_(computer_science)">methods</a> on those objects. This principle is also not unique to naked objects: it is just a specific interpretation of an <a href="http://en.wikipedia.org/wiki/Object-oriented_user_interface">object-oriented user interface (OOUI)</a>.</li> 
  <li>The user interface should be created 100% automatically from the definition of the domain objects. Introspect uses <a href="http://en.wikipedia.org/wiki/Reflection_(computer_science)">reflection</a> instead of code generation (hence the name of the <a href="01-The-Introspect-Framework">IntrospectFramework</a>).</li> 
 </ul> 
 <h3 id="TheIntrospectFramework_IntrospectCoreValues_ProvideAGoodStructureForApplications">Provide a good structure for applications</h3> 
 <ul> 
  <li>Enforce <a href="http://en.wikipedia.org/wiki/Separation_of_concerns">separation of concerns</a> (see <a href="01-The-Introspect-Framework#TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">IntrospectArchitecture</a>).</li> 
  <li>Facilitate <a href="http://en.wikipedia.org/wiki/Domain-driven_design">domain driven design</a>.</li> 
  <li>The Introspect Framework should not create a <a href="http://en.wikipedia.org/wiki/Vendor_lock-in">vendor lock-in</a> (not that there is such a thing as an Introspect Framework Vendor, since it is open source). <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>'s, <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a>'s and <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a>'s should have no (or almost no) dependencies with the Introspect Framework so that the Introspect Framework could easily (within a few hours) be replaced with another dependency injection framework (such as <a href="http://en.wikipedia.org/wiki/Spring_Framework">Spring</a>, <a href="http://en.wikipedia.org/wiki/Google_Guice">Guice</a> or <a href="http://picocontainer.codehaus.org/">Pico container</a>, etc...) or visa versa.</li> 
  <li>The introspect framework exists of a few basic interfaces like <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> and <a href="05-The-Provider-Layer#TheProviderLayer_ProviderObjects">Provider</a>s that can have multiple different implementations.</li> 
 </ul> 
 <h3 id="TheIntrospectFramework_IntrospectCoreValues_Lightweight">Lightweight</h3> 
 <ul> 
  <li>The Introspect framework should only be a few kilobytes in size.</li> 
 </ul> 
 <h3 id="TheIntrospectFramework_IntrospectCoreValues_SimpleToConfigure">Simple to configure</h3> The Introspect framework has no configuration files (see 
 <a href="http://www.martinfowler.com/articles/injection.html#CodeOrConfigurationFiles">“Code or configuration files”</a> section in Martin Fowlers article for the arguments why).
 <br /> 
 <br /> There are 3 things that need to be configured: 
 <ul> 
  <li>Which implementations of the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> and <a href="05-The-Provider-Layer#TheProviderLayer_ProviderObjects">Provider</a>'s are going to be used by the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a>. </li> 
  <li>Which <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a> classes and <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a> classes are going to be used by the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a>.</li> 
  <li>The <a href="08-Object-behavior">ObjectBehavior</a> of <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>'s and <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a> 's (how the domain needs to handled by the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a>)</li> 
 </ul> 
 <p> Furthermore the Introspect framework prefers “Configure by Exception”. This means that the Introspect framework uses reasonable defaults wherever possible. These default values can be overridden by the developer. </p> 
 <p></p> 
 <h2 id="TheIntrospectFramework_IntrospectLicense">Introspect License</h2> 
 <p><a id="Reference_IntrospectLicense"></a> Introspect is an <a href="http://en.wikipedia.org/wiki/Open_source">open source</a> project under the <a href="http://en.wikipedia.org/wiki/GNU_Lesser_General_Public_License">GNU Lesser General Public License</a>. The license can be found <a href="https://github.com/ntenhoeve/Introspect-Framework/blob/master/LICENSE">here</a>. </p> 
 <h2 id="TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">Architecture of an introspect application</h2> 
 <p><a id="Reference_IntrospectArchitecture"></a> The Introspect Framework helps you to create a <a href="http://en.wikipedia.org/wiki/Multilayered_architecture">multi layer architecture</a> for your application. A multi layer architecture has several <a href="http://martinfowler.com/bliki/LayeringPrinciples.html"> design principles</a>: </p>
 <ul> 
  <li>Separation of concerns (separate responsibilities within the application into different layers).</li> 
  <li>Low coupling between layers, high cohesion within them.</li> 
  <li>User interface modules should contain no business logic.</li> 
  <li>Layers should be testable individual.</li> 
  <li>Business logic layers contain no user interface and don't refer to user interface modules.</li> 
  <li>No circular references between layers.</li> 
  <li>Business layer only uses abstractions of technological services.</li> 
  <li>Lower layers should not depend on upper layers.</li> 
  <li>Layers should be shy about their internals.</li> 
  <li>Layers may share infrastructural aspects (eg security)</li> 
  <li>Inbound external interface modules (eg web service handlers) should not contain business logic.</li> 
 </ul> 
 <p> These multi layer architecture design principles try to prevent <a href="http://en.wikipedia.org/wiki/Spaghetti_code"> spaghetti code</a>, which is hard to extend, hard to trouble shoot, hard to test and hard to keep <a href="http://en.wikipedia.org/wiki/Software_bug#Etymology">bug</a> free.<br /> </p> 
 <p> There are many different opinions on the number of layers, the names of the layers and what each layer should do (see these <a href="https://www.google.nl/search?q=layered+software+architecture&amp;tbm=isch">examples</a>). The <a href="http://www.herrodius.com/blog/wp-content/uploads/2010/03/LayeredArchitecture.png">definition of layers</a> from Eric Evans <a href="https://en.wikipedia.org/wiki/Domain-driven_design">Domain Driven Design approach</a> is likely the most commonly used. The most important thing is that your multi layered architecture complies with the design principles above. </p> 
 <p> The <a href="01-The-Introspect-Framework#TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">IntrospectArchitecture</a> uses the following layer definition, which is pretty close to <a href="https://en.wikipedia.org/wiki/Domain-driven_design">Eric Evans Domain Driven Design</a> approach.: </p> 
 <ul> 
  <li><a href="06-The-UserInterface-Layer">UserInterfaceLayer</a></li> 
  <li><a href="03-The-Service-Layer">ServiceLayer</a> (called &quot;application layer&quot; by Eric Evans)</li> 
  <li><a href="02-The-Domain-Layer">DomainLayer</a></li> 
  <li><a href="04-The-Infrastructure-Layer">InfrastructureLayer</a></li> 
  <li><a href="05-The-Provider-Layer">ProviderLayer</a> (extra layer for <a href="https://en.wikipedia.org/wiki/Cross-cutting_concern">cross cutting concerns</a>)</li> 
 </ul> 
 <p></p> Each layer is implemented by an 
 <a href="01-The-Introspect-Framework#TheIntrospectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a>
 <br /> 
 <br /> 
 <img src="IntrospectArchitecture.png" />
 <br /> 
 <br /> Red objects are provided by the Introspect framework
 <br /> Yellow objects need to be written or included by the developer. 
 <p></p> 
 <h2 id="TheIntrospectFramework_DependencyInjectionContainer">Dependency Injection Container</h2> 
 <p><a id="Reference_DependencyInjectionContainer"></a> </p>
 <p> The <a href="01-The-Introspect-Framework">IntrospectFramework</a> is a dependency injection framework and consists of several <a href="http://en.wikipedia.org/wiki/Dependency_injection">dependency injection containers</a>. </p> 
 <p> If you new to Dependency Injection I recommend reading <a href="http://en.wikipedia.org/wiki/Martin_Fowler">Martin Fowler</a>'s <a href="http://martinfowler.com/articles/injection.html">article</a> in which he explains the basics dependency injection. </p> 
 <p> Each <a href="01-The-Introspect-Framework#TheIntrospectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a> is responsible for: </p> 
 <ul> 
  <li>Creating new instances of types that are registered to a <a href="01-The-Introspect-Framework#TheIntrospectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a> with the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a> .get...Class() or .get...Classes() methods</li> 
  <li>Linking dependencies (references to other objects) to these new instances (using constructor injection)</li> 
  <li>Caching these new instances, if we only need one instance (like a singleton)</li> 
 </ul> 
 <p></p> 
 <p> The <a href="01-The-Introspect-Framework#TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">IntrospectArchitecture</a> consists of several layers. Each layer has its own <a href="01-The-Introspect-Framework#TheIntrospectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a> that is for managing the objects in the same layer: </p> 
 <ul> 
  <li><a href="06-The-UserInterface-Layer">UserInterfaceLayer</a>: <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> object is managed by a <a>UserInterfaceContainer</a>. The <a>UserInterfaceContainer</a> knows the <a>ServiceContainer</a></li> 
  <li><a href="03-The-Service-Layer">ServiceLayer</a>: <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a>'s are managed by a <a>ServiceContainer</a>. The <a>ServiceContainer</a> knows the <a>DomainContainer</a></li> 
  <li><a href="02-The-Domain-Layer">DomainLayer</a>: <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>'s are managed by a <a>DomainContainer</a>. The <a>DomainContainer</a> knows the <a>InfrastructureContainer</a></li> 
  <li><a href="04-The-Infrastructure-Layer">InfrastructureLayer</a>: <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a>'s are managed by a <a>InfrastructureContainer</a>. The <a>DomainContainer</a> knows the <a>ProviderContainer</a></li> 
  <li><a href="05-The-Provider-Layer">ProviderLayer</a>: <a href="05-The-Provider-Layer#TheProviderLayer_ProviderObjects">Provider</a> object's are managed by a <a>ProviderContainer</a>.</li> 
 </ul> 
 <p></p> 
 <h3 id="TheIntrospectFramework_DependencyInjectionContainer_ConstructorInjection">Constructor Injection</h3> 
 <p><a id="Reference_ConstructionInjection"></a> </p>
 <p> The <a href="01-The-Introspect-Framework">IntrospectFramework</a> favors constructor injection (see <a href="http://en.wikipedia.org/wiki/Martin_Fowler">Martin Fowler</a>'s easy to read <a href="http://martinfowler.com/articles/injection.html#ConstructorVersusSetterInjection">article</a> for the arguments why). </p> 
 <p> All objects within an <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a> can have references to (may know) other objects. These reference objects are injected into an object as constructor parameter during the creation of the object by the <a href="01-The-Introspect-Framework#TheIntrospectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a> of that specific layer. This constructor parameter can than be linked to a private final field, so that it can be used throughout the object. </p> In example: 
 <pre>
 public class ProductService {
 
 	private final ProductRepository productRepository;
 
 	public ProductService(ProductRepository productRepository) {
 		this.productRepository = productRepository;
 	}
 
 	public List&lt;Product&gt; findProduct(ProductSearchCritiria searchCritiria) {
 		return productRepository.findProduct(searchCritiria);
 	}
 
 	// other action methods...
 }
 </pre> 
 <p> It is good practice to link the constructor parameter (reference object) to a <a href="https://en.wikibooks.org/wiki/Java_Programming/Keywords/private">private</a> <a href="https://en.wikipedia.org/wiki/Final_(Java)#Final_variables">final</a> field, so that it is <a href="https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)">encapsulated</a> and <a href="https://en.wikipedia.org/wiki/Immutable_object">immutable</a>. </p> 
 <p> If your object needs a lot of references to other objects (too many constructor parameters), your object has most likely to many responsibilities, which could be solved by splitting up this object. </p> Note that you can only inject reference object types (use constructor parameters types) that are known to the that specific layer: 
 <ul> 
  <li>The IntrospectApplication class can be injected in all layers</li> 
  <li>You can only inject objects of the same layer or lower layers (see <a href="01-The-Introspect-Framework#TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">IntrospectArchitecture</a>). The <a href="01-The-Introspect-Framework">IntrospectFramework</a> tries to prevent that objects in the lower layer know (have references to) objects in the higher layers because this is against several design principles of an layered architecture</li> 
  <li>You can only inject objects that are registered to the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a> by overriding the get...Classes() or get...Class() methods.</li> 
 </ul> 
 <p></p> 
 <p></p> 
 <h2 id="TheIntrospectFramework_TheIntrospectApplication">The Introspect Application</h2> 
 <p><a id="Reference_IntrospectApplication"></a> <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a> is used as initialization parameter for the <a>Introspect</a> framework.<br /> An Introspect application has several purposes: </p>
 <ul> 
  <li>It provides the name, icon and description of the application (see <a href="08-Object-behavior">ObjectBehavior</a>)</li> 
  <li>It provides the location of the distribution package (jar, war)</li> 
  <li>It provides the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> type, needed for the application with the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication.getUserInterfaceControllerClass()</a> method. Each application type (commandline, swing, vaadin) requires different implementations of the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a></li> 
  <li>It provides a list of <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a> types with the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication.getServiceClasses()</a> method. <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a>s basically provide the actionable/menu items</li> 
  <li>It provides a list of <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> types that need to be created using dependency injection, with the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication.getDomainClasses()</a> method.</li> 
  <li>It provides a list of <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a> types with the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication.getInfrastructureClasses()</a> method. <a href="04-The-Infrastructure-Layer#TheInfrastructureLayer_InfrastructureObjects">InfrastructureObject</a>s basically communicate to the outside world (i.e. data base access objects, email clients, soap clients, etc)</li> 
  <li>It provides the <a href="05-The-Provider-Layer#TheProviderLayer_ProviderObjects">Provider</a> types with the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication.get...ProviderClass()</a> methods. <a href="05-The-Provider-Layer#TheProviderLayer_ProviderObjects">Provider</a> Objects help with <a href="https://en.wikipedia.org/wiki/Cross-cutting_concern">cross cutting concerns</a>. Each application type (commandline, swing, vaadin) requires different implementations of the providers</li> 
 </ul> 
 <p> Each application type (command line, Android, Vaadin, etc..) has its own implementation of <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a> to help initializing the framework. See the type hierarchy of <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a> to learn which classes can be used and view their java doc to learn how to use them. </p> 
 <p> If you create a new application you will be extending one of these classes. You will only need to implement some of the methods mentioned above (at least the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication.getServiceClasses()</a> method). </p> An example of a desktop application: 
 <pre>
 public class AcmeWebShop extends IntrospectApplicationForSwing {
 
 	// constructor not displayed
 
 	// main method
 
 	@Override
 	public List&lt;Class&lt;?&gt;&gt; getServiceClasses() {
 		List&lt;Class&lt;?&gt;&gt; serviceClasses = new ArrayList&lt;Class&lt;?&gt;&gt;();
 		serviceClasses.add(ShoppingCartService.class);
 		serviceClasses.add(ProductService.class);
 		return serviceClasses;
 	}
 
 	@Override
 	public List&lt;Class&lt;?&gt;&gt; getInfrastructureClasses() {
 		List&lt;Class&lt;?&gt;&gt; infrastructureClasses = new ArrayList&lt;Class&lt;?&gt;&gt;();
 		infrastructureClasses.add(ProductRepository.class);
 		infrastructureClasses.add(EmailClient.class);
 		infrastructureClasses.add(PaymentClient.class);
 		return infrastructureClasses;
 	}
 
 }
 </pre> 
 <p> For more (detailed) examples see the <a>IntrospectGettingStarted</a> section. </p> 
 <p></p> 
 <h2 id="TheIntrospectFramework_StartingANewIntrospectProject">Starting a new Introspect Project</h2> 
 <p><a id="Reference_IntrospectStartingANewProject"></a> </p>
 <p> How you create a new Introspect application depends on the type of application type that you want to create. </p> 
 <p> First decide on the type of application you want to create. Then look up the corresponding paragraph in the <a>IntrospectGettingStarted</a> section. There you will learn how to create a java project that contains an application class that extends the <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a> class. This class will initialize and start the <a href="01-The-Introspect-Framework">IntrospectFramework</a>. This class also contains methods that you need to implement to provide the <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a> classes and <a href="04-The-Infrastructure-Layer">InfrastructureLayer</a> classes that are required in the application. </p> 
 <p></p> 
 <p></p> 
</div>