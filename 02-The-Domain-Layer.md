<A name="The Domain Layer"><H1>The Domain Layer</H1></A>
 

 The Domain layer is the hart of any Introspect application. The domain layer
 represents concepts of the business, information about the business
 situation, and business rules. State that reflects the business situation is
 controlled and used here.<BR>
 <BR>
 Because there is many debate on the naming within a layered architecture, the
 domain layer is sometimes also called:
 <UL>
 <LI><A href="http://en.wikipedia.org/wiki/Business_logic">Business</A> layer</LI>
 <LI><A href="http://en.wikipedia.org/wiki/Business_logic">Business logic</A>
 layer</LI>
 <LI><A href="http://en.wikipedia.org/wiki/Domain_model">Domain model</A>
 layer</LI>
 </UL>
 <P>
 The domain layer is basically where all the domain objects are. The <A>DomainContainer</A> is an <A href="01-The-Introspect-Framework#dependency-injection">IntrospectContainer</A> that
 that can be used to create and hold <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>'s that need dependency injection.
 </P>
 Note that the <A href="02-The-Domain-Layer">DomainLayer</A> is a middle layer (see
 <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>):
 <UL>
 <LI>
 The <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s have NO references to objects in the upper
 <A href="06-The-UserInterface-Layer">UserInterfaceLayer</A> nor <A href="03-The-Service-Layer">ServiceLayer</A></LI>
 <LI>The <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s may have references to the objects in the lower
 <A href="04-The-Infrastructure-Layer">InfrastructureLayer</A> or <A href="05-The-Provider-Layer">ProviderLayer</A>, but not visa versa!</LI>
 </UL>
 
 <A name="Domain Objects"><H2>Domain Objects</H2></A> 

 <P>
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s represent entities; the nouns of the domain. If your
 application domain is a sales application it&#8217;s likely that your domain model
 contains <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s such as: customers, products and orders.
 </P>
 <P>
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s are created by a developer or are reused from an
 existing application that needs to be re-written. They can be created from
 scratch or generated from a schema (in example from a <A href="http://en.wikipedia.org/wiki/Database_schema">database schema</A>, <A href="http://nl.wikipedia.org/wiki/XML_Schema">XML schema</A> or <A href="http://en.wikipedia.org/wiki/Web_Services_Description_Language">web
 service</A>)
 </P>
 
 <H3>Naming</H3>
 <P>
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s names are nouns, such as customer, product and order.
 They basically describe the things that are important in your application.
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s names need to match the <A href="http://martinfowler.com/bliki/UbiquitousLanguage.html">Ubiquitous
 Language</A> (in terms understood by both users and developers).
 </P>
 
 <H3>Construction</H3>
 <P>
 The principle of &#8220;naked objects&#8221; is that any <A href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">'Plain Old Java
 Object' (POJO)</A> can function as a domain object. In other words: a domain
 class does not have to inherit from any special class, nor implement any
 particular interface, nor have any specific attributes.
 </P>

 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s can be created by different objects e.g.:
 <UL>
 <LI>By a <A href="03-The-Service-Layer#action-methods">ServiceObjectActionMethod</A> such as
 customerService.createNewCustomer()
 <LI>By a <A href="02-The-Domain-Layer#action-methods">DomainObjectActionMethod</A></LI></LI>
 <LI>By a <A>DomainContainer</A> such as
 domainContainer.getObject(Customer.class)</LI>
 <LI>By a <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A> method such as
 orderRepository.allOpenOrders() or
 shoppingCartFactory.createForCustomer(Customer customer).</LI>
 </UL>
 <BR>
 There are 2 ways to create new <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s:
 <UL>
 <LI>Creating a new <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> with the new keyword:<BR>
 In example: Order order=new OrderLine()</LI>
 <LI>Creating a domain object using Dependency Injection:<BR>
 Sometimes you want a new <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> to have references to other
 objects (being other <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s, <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s or
 <A href="05-The-Provider-Layer#provider-objects">Provider</A>Objects). In example: A Customer object needs a references to
 a ShoppingCartFactory object. The Customer object can therefore be created by
 the <A>DomainContainer</A> with Customer customer=(Customer)
 domainContainer.getObject(Customer.class). The ShopingCart object will
 automatically be injected as a constructor parameter of the Customer class.
 In order to create <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s using dependency injection you need
 to:</LI>
 <UL>
 <LI>Add the reference object as a parameter in the constructor and link it to
 a private field, so that it can be used throughout the class. TODO what
 happens see above</LI>
 <LI>Override the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getDomainClasses()</A> method and
 return a list of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s that need to be created using
 Dependency Injection</LI>
 <LI>The object that creates the Customer objects needs to have a reference to
 the <A>DomainContainer</A>. A CustomerService object can get a reference to
 the <A>DomainContainer</A> when it is created by the
 <A>ServiceContainer</A> (which is done by the <A href="01-The-Introspect-Framework">IntrospectFramework</A>)</LI></UL></UL>
 
 
 <H3>Presentation</H3>
 <P>
 An <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> can display domain objects in 3 ways:<BR>
 <UL>
 <LI>Domain object as form:<BR>
 <IMG src="ObjectAsForm.png"></LI>
 <LI>Domain object as a field in a form:<BR>
 <IMG src="ObjectAsField.png"></LI>
 <LI>Domain object as a row in a table:<BR>
 <IMG src="ObjectAsTable.png"></LI>
 </UL>
 </P>
 
 <H3>Domain object members</H3>
 <P>
 Domain objects contain:
 <UL>
 <LI>Getter and setter methods (and possible fields): that define <A href="http://en.wikipedia.org/wiki/Property_(programming)">properties</A></LI>
 <LI><A href="02-The-Domain-Layer#action-methods">DomainObjectActionMethod</A>s: that define user actions</LI>
 <LI>Methods: that define <A href="07-Object-behavior">ObjectBehavior</A></LI>
 <LI>Annotations: that define <A href="07-Object-behavior">ObjectBehavior</A></LI>
 </UL>
 These members are discussed in more detail in the following paragraphs.
 </P>
 
 <A name="Properties"><H2>Properties</H2></A> 

 Domain objects have <A href="http://en.wikipedia.org/wiki/State_(computer_science)">state</A>. This
 means the domain objects contain information that may change over time. This
 information is represented by <A href="http://en.wikipedia.org/wiki/Property_(programming)">properties</A>.
  Here is an example of a domain class customer that has the following
 properties:
 <UL>
 <LI>givenName</LI>
 <LI>familyName</LI>
 <LI>fullName</LI>
 <LI>male</LI>
 </UL>
 
 
 
```
 public class Customer {
 	private String givenName;
 	private String familyName;
 	private boolean male;
 
 	public String getGivenName() {
 		return givenName;
 	}
 
 	public void setGivenName(String givenName) {
 		this.givenName = givenName;
 	}
 
 	public String getFamilyName() {
 		return familyName;
 	}
 
 	public void setFamilyName(String familyName) {
 		this.familyName = familyName;
 	}
 
 	public String getFullName() {
 		return new TitleBuilder().append(givenName).append(familyName)
 				.toString();
 	}
 
 	public boolean isMale() {
 		return male;
 	}
 
 	public void setMale(boolean male) {
 		this.male = male;
 	}
 }
 
```
 
 <P>
 Properties are a special type of class members and are an intermediate
 between <A href="http://en.wikipedia.org/wiki/Mutator_method">getter and
 setter methods</A> and a <A href="http://en.wikipedia.org/wiki/Field_(computer_science)">field</A>. The
 following 3 chapters will explain this in more detail.
 <P>
 
 <H3>Getter methods</H3>
 <UL>
 <LI>A property always has a getter method, so that other objects can read its
 value</LI>
 <LI>The getter method name starts with get, followed by the property name in
 <A href="http://en.wikipedia.org/wiki/CamelCase">CamelCase</A> when the
 property type is NOT a boolean (See the getGivenName() method in the example
 above)</LI>
 <LI>The getter method name starts with is, followed by the property name in
 <A href="http://en.wikipedia.org/wiki/CamelCase">CamelCase</A> when the
 property type IS a boolean (See the isMale() method in the example above)</LI>
 <LI>The getter methods are always public (accessible by other objects)</LI>
 </UL>
 <H3>Setter methods</H3>
 <UL>
 <LI>A property might have a setter method, so that other objects can change
 its value. The property is read-only when it does not have a setter method</LI>
 <LI>The setter method name starts with set, followed by the property name in
 <A href="http://en.wikipedia.org/wiki/CamelCase">CamelCase</A> (See the
 setFamilyName() method in the example above)</LI>
 <LI>The setter methods are always public (accessible by other objects)</LI>
 <LI>The setter methods are commonly placed after the corresponding getter
 method</LI>
 </UL>
 <H3>Fields</H3>
 <UL>
 <LI>Properties can use <A href="http://en.wikipedia.org/wiki/Field_%28computer_science%29">fields</A>
 to hold information in the domain object. These fields need to be private
 (not accessible by other objects) to ensure <A href="http://en.wikipedia.org/wiki/Encapsulation_(computer_science)">
 encapsulation</A> (See private fields givenName, familyName and male in the
 example above)</LI>
 <LI>A property does not need to have a field. The value can be a computation
 of fields of other properties (such as the fullName property in the example
 above), or maybe even a value from an <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A> or a
 <A href="05-The-Provider-Layer#provider-objects">Provider</A>.</LI>
 <LI>Fields are commonly defined at the beginning of the class</LI>
 </UL>
 
 <H3>Property types</H3>
 Property types can be divided into 3 groups:
 <UL>
 <LI>Value property: A char, string, boolean, number, date, or other <A href="null">primitive data type</A>. The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will display
 these types as as a <A href="http://en.wikipedia.org/wiki/Text_box">textbox</A>. Assuming that the
 user is allowed to modify that property, they may enter the value by typing
 in text, which will be validated and formatted according to the value type.
 Certainly value types may provide alternative mechanisms for user input, such
 as a calendar-selector for a date field.</LI>
 <LI>Enumeration property: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will display
 these types as as a <A href="http://en.wikipedia.org/wiki/Combo_box">combo-box</A>, containing the
 different enumeration values as text.</LI>
 <LI>Reference Property: A 'reference property' or 'entity' is one where the
 type is another <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>. Reference properties are thus sometimes
 referred to as 'associations'. The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will
 display a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> property as a <A href="http://en.wikipedia.org/wiki/Text_box">textbox</A>, containing the
 referenced object (as an icon and title) and a menu button. The menu button
 will open a <A href="http://en.wikipedia.org/wiki/Context_menu">context
 menu</A>, that contains <A>ActionMethod</A>s to manipulate the property
 value.</LI>
 <LI>Collection Property: A 'collection property' is a property that returns
 an collection of either value properties (<A href="null">primitive data type</A>) or reference properties (<A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s).
 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will display these types as a table. If
 the user clicks on a row a <A href="http://en.wikipedia.org/wiki/Context_menu">context menu</A> opens,
 containing <A>ActionMethod</A>s to manipulate the property value. Note that
 you will need to annotate the getter method with a @<A>GenericReturnType</A>
 annotation in which you need to define the property type. Collections must be
 initialized (collection properties should never return null). Collection
 properties should not contain large collections. If you have a big collection
 associated with a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> it is better to return the collection
 from an <A>ActionMethod</A> in the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>, so that the table
 is displayed on a new tab.</LI>
 </UL>
 
 <H3>Property behavior</H3>
 You can specify certain things about both the behavior and presentation of
 properties by adding specific attributes or methods. See chapter
 <A href="07-Object-behavior">ObjectBehavior</A>. nilsth

 </P></P>
 
 <A name="Action Methods"><H2>Action Methods</H2></A> 

 <P>
 An action is a method in a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or <A href="03-The-Service-Layer#service-objects">ServiceObject</A> that is
 displayed by the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> as a menu item. An Action
 method is invoked by the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> when the user clicks
 on the menu item.
 </P>
 <H3>Action Methods for Domain Objects</H3>
 <P>
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s may have <A>ActionMethod</A>s that to do something with
 or for the given <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>.
 </P>
 <UL>
 <LI>These <A>ActionMethod</A>s are displayed as menu options in a form tab
 that represents the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>.</LI>
 <LI>Example: an ShoppingCar object may have an <A>ActionMethod</A> such as
 checkout().</LI>
 </UL>
 <H3>Action Methods for Domain Object Properties</H3>
 <P>
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s may have <A>ActionMethod</A>s to do something with the
 value of a property (e.g. manipulate it).
 <UL>
 <LI>These <A>ActionMethod</A>s are displayed as menu options of a
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> in a form tab that represents the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>.</LI>
 <LI>The name of the <A>ActionMethod</A> for a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>
 must begin with the name of the property, followed with a description of what
 is does.</LI>
 </UL>
 Examples:
 <UL>
 <LI>A ShoppingCar object may have <A>ActionMethod</A> such as
 lineItemsAdd(LineItem lineItem) or lineItemsRemove(LineItem lineItem) or
 lineItemsRemoveAll().</LI>
 <LI>A Customer object may have <A>ActionMethod</A> such as
 adressMoveToNewAddress(Address new Address).</LI>
 </UL>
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
  DomainLayer
 
  IntrospectArchitecture
 
 
 

---
<A href="01-The-Introspect-Framework">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="03-The-Service-Layer">Next&gt;</A>