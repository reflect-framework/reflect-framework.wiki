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
 items in <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> <BR>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s are normally named to the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s that they service (e.g. CustomerService).
 
 
 &#8226;	To provide methods for creating and retrieving domain objects where the user does not have an existing object to navigate from. Services that perform this role are often referred to as 'repositories'. (Some designers prefer to draw a distinction between a 'factory' service, which has responsibility for creating domain objects, and a 'repository' service for retrieving them. If you prefer to maintain this distinction, then they may be implemented in two separate services. However, there is merit in keeping the ideas together, and we tend to refer to the combination as a 'repository'. For more information see Section 2.2.5, &#8220;Repository&#8221;.
&#8226;	To provide a bridge to external functionality. For more information see Section 2.2.6, &#8220;External or System service&#8221;.
&#8226;	To provide functionality that is to be shared by multiple classes of domain objects which do not necessarily have any common superclass. This is achieved through the concept of contributed actions whereby methods are written on a service but appear to the user as actions on a domain object. For more information see Section 2.2.7, &#8220;Contributed action&#8221;.
In whichever of these roles, a service is just an ordinary POCO class but without any state - just methods. Just like a domain object it does not have to inherit from any special class, nor implement any interface, nor include any specific attribute. What makes it a service is simply that it is registered as a service in the Services property of the Run class. Registering the service serves two purposes:
&#8226;	It makes the service's actions available to the user
&#8226;	It instructs the Naked Objects framework to inject that service into any domain object that needs access to it. See Dependency Injection.
A service may provide multiple methods any of which may appear as user actions - following the same rules as for actions on a domain object.

 Service objects contain:
 <UL>
  * <LI>Methods: that either represent a <A href="03-The-Service-Layer#action-methods">ServiceObjectActionMethod</A>s or
 define <A href="07-Object-behavior">ObjectBehavior</A></LI>
 <LI>Annotations: that define <A href="07-Object-behavior">ObjectBehavior</A></LI>
 </UL>
 TODO service objects are not suppose to have state (TODO explain why) and therefore may not have properties (no getter and setter methods).
 
 
 <H3>Naming</H3> Domain objects names are nouns, such as customer, product and
 order. They basically describe the things that are important in your
 application.
 
 <H3>Construction</H3>
 
 The principle of &#8220;naked objects&#8221; is that any <A href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">'Plain Old Java
 Object' (POJO)</A> can function as a domain object. In other words: a domain
 class does not have to inherit from any special class, nor implement any
 particular interface, nor have any specific attributes.
 

TODO: Service objects need to be registred to the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getServiceClasses()</A> method
 
 <BR>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s are created by the <A>ServiceContainer</A>. TODO how objects are created with Dependency Injection by the <A href="01-The-Introspect-Framework">IntrospectFramework</A>:<BR>
 
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s can have references to other objects (being other <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s, <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s, <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s or
 <A href="05-The-Provider-Layer#provider-objects">Provider</A> objects). In example: TODO: A Customer object needs a references to
 a ShoppingCartFactory object. The Customer object can therefore be created by
 the <A>DomainContainer</A> with Customer customer=(Customer)
 domainContainer.getObject(Customer.class). The ShopingCart object will
 automatically be injected as a constructor parameter of the Customer class.
 In order to create <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s using dependency injection you need
 to:
 <UL>
 <LI>Add the reference object as a parameter in the constructor and link it to
 a private field, so that it can be used throughout the class. TODO what happens see above</LI>
 <LI>Override the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getDomainClasses()</A> method and
 return a list of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s that need to be created using
 Dependency Injection</LI>
 <LI>The object that creates the Customer objects needs to have a reference to
 the <A>DomainContainer</A>. A CustomerService object can get a reference to
 the <A>DomainContainer</A> when it is created by the
 <A>ServiceContainer</A> (which is done by the <A href="01-The-Introspect-Framework">IntrospectFramework</A>)</LI>
 </UL>
 
 
 <H3>Presentation</H3> TODO menu items
 <BR>
 <A name="Action Methods"><H2>Action Methods</H2></A> 

 
 An action is a method in a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or <A href="03-The-Service-Layer#service-objects">ServiceObject</A> is
 displayed by the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> as a menu item. An Action
 method is invoked by the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> when the user clicks
 on the menu item.
 
 <H3>Action Methods for Service Objects</H3>
 
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s always have one ore more <A>ActionMethod</A>s.
 
 <UL>
 <LI>These <A>ActionMethod</A>s are displayed by the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> as menu options in the main menu or in a form tab
 that represents the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>.</LI>
 <LI>Examples: an CustomerService object may have an <A>ActionMethod</A> such as
 findCustomer(CustomerSearchArgument searchArgument).</LI>
 </UL>
 
 
 Note that business logic should be placed in <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s and therefore have no place in <A>ActionMethod</A>s in service objects! <A>ActionMethod</A>s in service objects should only give access to  
 
 
 

 <H3>Action Methods Convention</H3>
 
 Any method in a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or <A href="03-The-Service-Layer#service-objects">ServiceObject</A> can be an
 Action method, provided that it complies with the following:
 
 <UL>
 <LI>The method has no parameter or a single <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> parameter</LI>
 <LI>Its return type (if any) are types recognized by the Introspect framework
 (see below)</LI>
 <LI>The method is not a getter method or a setter method (see
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>)</LI>
 <LI>The method is public (not private)</LI>
 <LI>The method is NOT static</LI>
 </UL>
 
 <H3>Action method parameter</H3> An action method either has no parameter or
 a single parameter (must be a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> type). If not, the
 Introspect Framework recognized a method as an Action method. <H3>Action
 method return value</H3> The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> renders the
 output of a method, depending on type of the action method return value:
 <UL>
 <LI>No return value (void method): The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will
 display a short message when the method has been executed</LI>
 <LI><A href="null">A
 primitive data type</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will display a
 message dialog that displays the return value after the method is been
 executed</LI>
 <LI>A <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the
 domain object in a form on a new tab.</LI>
 <LI>A <A href="http://en.wikipedia.org/wiki/Java_collections_framework">collection</A>
 of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the
 domain objects in table on a new tab. Note that you will need to annotate the
 Action method with a @<A>GenericReturnType</A> annotation in which you need
 to define the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> type.</LI>
 <LI>A URI: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the contents of the
 URI on a new tab.</LI>
 <LI>A <A>DownloadStream</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will open a
 "Save as" dialog" so that the file can be down loaded.</LI>
 </UL>
 <H3>Action execution modes</H3> <A>ActionMethod</A>s can be annotated, so
 that the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> know how the <A>ActionMethod</A>
 needs to be invoked after the user has clicked on the corresponding menu
 item.
 <UL>
 <LI>@<A>ExecutionMode</A>(<A>ExecutionModeType.EXECUTE_METHOD_DIRECTLY</A>
 ): executes the method directly without user intervention</LI>
 <LI>@<A>ExecutionMode</A>(
 <A>ExecutionModeType.EXECUTE_METHOD_AFTER_CONFORMATION</A>): the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> opens a confirmation dialog. The method is
 executed after the user has confirmed by the user. The method is NOT executed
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