<A name="The Domain Layer"><H1>The Domain Layer</H1></A>
 

 The Domain layer is the hart of any Introspect application. The domain layer
 represents concepts of the business, information about the business
 situation, and business rules. State that reflects the business situation is
 controlled and used here.<BR>
 <BR>
 Because there is many debate on the naming within a layered architecture,
 the domain layer is sometimes also called:
 <UL>
 <LI><A href="http://en.wikipedia.org/wiki/Business_logic">Business</A>  layer</LI>
 <LI><A href="http://en.wikipedia.org/wiki/Business_logic">Business logic</A> layer</LI>
 <LI><A href="http://en.wikipedia.org/wiki/Domain_model">Domain model</A> layer</LI>
 </UL>
 The domain layer is basically where all the domain objects are. <BR>
 <BR>
 Note that this layer is a middle layer: the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s have no
 knowledge of the objects in the higher layers (<A href="06-The-UserInterface-Layer">UserInterfaceLayer</A> or
 <A href="03-The-Service-Layer">ServiceLayer</A>). The <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s may know the objects in the
 lower <A href="04-The-Infrastructure-Layer">InfrastructureLayer</A> but not visa versa!
 
 <A name="Domain Objects"><H2>Domain Objects</H2></A> 
 

 Domain objects represent entities; the nouns of the domain. If your
 application domain is a sales application it&#8217;s likely that your domain model
 contains domain objects such as: customers, products and orders.
 
 Domain objects are created by a developer or are reused from an existing application that needs to be
 re-written. They can be created from scratch or generated from a schema (in example from a <A href="http://en.wikipedia.org/wiki/Database_schema">database schema</A>, <A href="http://nl.wikipedia.org/wiki/XML_Schema">XML schema</A> or
 <A href="http://en.wikipedia.org/wiki/Web_Services_Description_Language">web service</A>)<BR>
 <BR>
 Domain objects contain:
 <UL>
 <LI><A href="http://en.wikipedia.org/wiki/Property_(programming)">Properties</A>:
 that represent specific information within a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></LI>
 <LI>Methods: that either represent <A href="02-The-Domain-Layer#action-methods">ActionMethod</A>s or define <A href="07-Object-behavior">ObjectBehavior</A></LI>
 <LI>Annotations: that define <A href="07-Object-behavior">ObjectBehavior</A></LI>
 </UL>
 
 <H3>Naming</H3>
 Domain objects names are nouns, such as customer, product and order. They basically describe the things that are important in your application.
 
 <H3>Construction</H3>
 The principle of &#8220;naked objects&#8221; is that any <A href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">'Plain Old Java Object' (POJO)</A> can function as a domain object. In other words: a domain class does not have to inherit from any special class, nor implement any particular interface, nor have any specific attributes.
 TODO domain objects are created by ....
 TODO adding references to <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s or <A>Provider</A> objects

 <H3>Presentation</H3>
 An Introspect Interface can display domain objects in 3 ways:<BR>
 <UL>
 <LI>Domain object as form:<BR><IMG src="ObjectAsForm.png"></LI>
 <LI>Domain object as a field in a form:<BR><IMG src="ObjectAsField.png"></LI>
 <LI>Domain object as a row in a table:<BR><IMG src="ObjectAsTable.png"></LI>
 </UL>
 <BR>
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
 
 
 Properties are a special type of class members and are an intermediate
 between <A href="http://en.wikipedia.org/wiki/Mutator_method">getter and
 setter methods</A> and a <A href="http://en.wikipedia.org/wiki/Field_(computer_science)">field</A>. The
 following 3 chapters will explain this in more detail.
 
 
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
 <A>Provider</A>.</LI>
 <LI>Fields are commonly defined at the beginning of the class</LI>
 </UL>
 
 <H3>Property types</H3>
 Property types can be divided into 3 groups:
 <UL>
 <LI>Value property: A char, string, boolean, number, date, or other <A href="null">primitive data type</A>. The <A>UserInterfaceController</A> will display
 these types as as a <A href="http://en.wikipedia.org/wiki/Text_box">textbox</A>. Assuming that the
 user is allowed to modify that property, they may enter the value by typing
 in text, which will be validated and formatted according to the value type.
 Certainly value types may provide alternative mechanisms for user input, such
 as a calendar-selector for a date field.</LI>
 <LI>Reference Property: A 'reference property' is one where the type is
 another <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>. Reference properties are thus sometimes
 referred to as 'associations'. The <A>UserInterfaceController</A> will
 display a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> property as a <A href="http://en.wikipedia.org/wiki/Combo_box">combo-box</A>, containing the
 referenced object (as an icon and title). The button of the combo-box will
 open a <A href="http://en.wikipedia.org/wiki/Context_menu">context menu</A>,
 that contains <A href="02-The-Domain-Layer#action-methods">ActionMethod</A>s to manipulate the property value.</LI>
 <LI>Collection Property: A 'collection property' is a property that returns
 an collection of either value properties (<A href="null">primitive data type</A>) or reference properties (<A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s).
 The <A>UserInterfaceController</A> will display these types as a table. If
 the user clicks on a row a <A href="http://en.wikipedia.org/wiki/Context_menu">context menu</A> opens,
 containing <A href="02-The-Domain-Layer#action-methods">ActionMethod</A>s to manipulate the property value. Note that
 you will need to annotate the getter method with a @<A>GenericReturnType</A>
 annotation in which you need to define the property type. Collections must be
 initialized (collection properties should never return null). Collection
 properties should not contain large collections. If you have a big collection associated with a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>
 it is better to return the collection from an <A href="02-The-Domain-Layer#action-methods">ActionMethod</A> in the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>, so that
 the table is displayed on a new tab.</LI>
 </UL>
 
 <H3>Property behavior</H3>
 You can specify certain things about both the behavior and presentation of
 properties by adding specific attributes or methods. See chapter
 <A href="07-Object-behavior">ObjectBehavior</A>.
 
<A name="Action Methods"><H2>Action Methods</H2></A> 
 

 An action is a method in a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or <A href="03-The-Service-Layer#service-objects">ServiceObject</A> is
 displayed by the <A>UserInterfaceController</A> as a menu item. An Action method is
 invoked by the <A>UserInterfaceController</A> when the user clicks on the
 menu item. <BR>
 Examples of action methods:
 <UL>
 <LI>A <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> Order may have an action method addOrderLine(OrderLine
 orderLine)</LI>
 <LI>A <A href="03-The-Service-Layer#service-objects">ServiceObject</A> OrderService may have an action method findOrdersOfCustommer(Customer
 customer) that returns a list of Customers</LI>
 </UL>
 Any method in a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or <A href="03-The-Service-Layer#service-objects">ServiceObject</A> can be an
 Action method, provided that it complies with the following:
 <UL>
 <LI>The method has no parameter or a single <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> parameter</LI>
 <LI>Its return type (if any) are types recognized by the Introspect framework
 (see below)</LI>
 <LI>The method is not a getter method or a setter method (see <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>)</LI>
 <LI>The method is public (not private)</LI>
 <LI>The method is NOT static</LI>
 </UL>
 
 <H3>Action method parameter</H3> An action method either has no parameter or
 a single parameter (must be a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> type). If not, the
 Introspect Framework recognized a method as an Action method. <H3>Action
 method return value</H3> The <A>UserInterfaceController</A> renders the
 output of a method, depending on type of the action method return value:
 <UL>
 <LI>No return value (void method): The <A>UserInterfaceController</A> will
 display a short message when the method has been executed</LI>
 <LI><A href="null">A
 primitive data type</A>: The <A>UserInterfaceController</A> will display a
 message dialog that displays the return value after the method is been
 executed</LI>
 <LI>A <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>: The <A>UserInterfaceController</A> displays the
 domain object in a form on a new tab.</LI>
 <LI>A <A href="http://en.wikipedia.org/wiki/Java_collections_framework">collection</A>
 of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s: The <A>UserInterfaceController</A> displays the
 domain objects in table on a new tab. Note that you will need to annotate the
 Action method with a @<A>GenericReturnType</A> annotation in which you need
 to define the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> type.</LI>
 <LI>A URI: The <A>UserInterfaceController</A> displays the contents of the
 URI on a new tab.</LI>
 <LI>A <A>DownloadStream</A>: The <A>UserInterfaceController</A> will open a
 "Save as" dialog" so that the file can be down loaded.</LI>
 </UL>
 
 <H3>Action behavior</H3> You can specify certain things about both the
 behavior and presentation of actions methods, such as their display name,
 icon, visibility, enabled state, etc with help of annotations or behavior
 methods. See chapter on <A href="07-Object-behavior">ObjectBehavior</A>.
 
 <H3>Action execution modes</H3> TODO
 
 TODO: Domain objects and Action Methods on properties (to manipulate properties of type domainobject or collections) e.g. customer.moveToNewAddress(Address newAddress) or shoppingCart.addLineItem(LineItem item) 
 TODO: Service objects and Action Methods: customerService.findCustomer(SearchCriteria), productSalesService.bestSellingProducts()   
See CQRS https://msdn.microsoft.com/en-us/library/ms978509.aspx   or   https://msdn.microsoft.com/en-us/library/ms954638.aspx) DomainLayer
 
  IntrospectArchitecture
 
 
 

---
<A href="01-The-Introspect-Framework">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="03-The-Service-Layer">Next&gt;</A>