<A name="The Domain Layer"><H1>The Domain Layer</H1></A> 

 The Domain layer is the heart of any Introspect application. The domain layer
 represents:
 <UL>
 <LI>The concepts of the business</LI>
 <LI>The business rules</LI>
 <LI>The state that reflects the business situation</LI>
 </UL>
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
 The domain layer is basically where all the domain objects are. The
 <A>DomainContainer</A> is an <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A> that can
 be used to create and hold <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>'s that need dependency
 injection.
 </P>
 Note that the <A href="02-The-Domain-Layer">DomainLayer</A> is a middle layer (see
 <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>):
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
 <LI>By a <A>ServiceObjectActionMethod</A> such as
 customerService.createNewCustomer()
 <LI>By a  

 The Domain layer is the heart of any Introspect application. The domain layer
 represents:
 <UL>
 <LI>The concepts of the business</LI>
 <LI>The business rules</LI>
 <LI>The state that reflects the business situation</LI>
 </UL>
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
 The domain layer is basically where all the domain objects are. The
 <A>DomainContainer</A> is an <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A> that can
 be used to create and hold <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>'s that need dependency
 injection.
 </P>
 Note that the <A href="02-The-Domain-Layer">DomainLayer</A> is a middle layer (see
 <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>):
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
 <LI>By a <A>ServiceObjectActionMethod</A> such as
 customerService.createNewCustomer()
 <LI>By a <A>DomainObjectActionMethod</A></LI></LI>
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
 <LI><A>DomainObjectActionMethod</A>s: that define user actions</LI>
 <LI>Methods: that define <A href="08-Object-behavior">ObjectBehavior</A></LI>
 <LI>Annotations: that define <A href="08-Object-behavior">ObjectBehavior</A></LI>
 </UL>
 These members are discussed in more detail in the following paragraphs.
 </P>
 
 <A name="Properties"><H2>Properties</H2></A> 

 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s have <A href="http://en.wikipedia.org/wiki/State_(computer_science)">state</A>. This
 means the domain objects contain information that may change over time. This
 information is represented by <A href="http://en.wikipedia.org/wiki/Property_(programming)">properties</A>.
  Here is an example of a domain class customer that has the following
 properties:
 <UL>
 <LI>givenName</LI>
 <LI>familyName</LI>
 <LI>fullName</LI>
 <LI>bonusMember</LI>
 </UL>
 
 
 
```
 public class Customer {
 	private String givenName;
 	private String familyName;
 	private boolean bonusMember;
 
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
 
 	public boolean isBonusMember() {
 		return bonusMember;
 	}
 
 	public void setBonusMember(boolean bonusMember) {
 		this.bonusMember = bonusMember;
 	}
 }
 
```
 
 <P>
 Properties are a special type of class members and are an intermediate
 between <A href="http://en.wikipedia.org/wiki/Mutator_method">getter and
 setter methods</A> and a <A href="http://en.wikipedia.org/wiki/Field_(computer_science)">field</A>. The
 following 3 sections will explain this in more detail.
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
 property type IS a boolean (See the isBonusMember() method in the example
 above)</LI>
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
 <LI>Value property: A char, string, boolean, number, date, or other <A href="null">primitive data types</A>. The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will display
 these types as a <A href="http://en.wikipedia.org/wiki/Text_box">textbox</A>.
 Assuming that the user is allowed to modify that property, they may enter the
 value by typing in text, which will be validated and formatted according to
 the value type. Certainly value types may provide alternative mechanisms for
 user input, such as a calendar-selector for a date field.</LI>
 <LI>Enumeration property: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will display
 these types as as a <A href="http://en.wikipedia.org/wiki/Combo_box">combo-box</A>, containing the
 different enumeration values as text.</LI>
 <LI>Reference Property: A 'reference property' or 'entity' is one where the
 type is another <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>. Reference properties are thus sometimes
 referred to as 'associations'. The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will
 display a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> property as a <A href="http://en.wikipedia.org/wiki/Text_box">textbox</A>, containing the
 referenced object (as an icon and title) and a menu button. The menu button
 will open a <A href="http://en.wikipedia.org/wiki/Context_menu">context
 menu</A>, that contains <A href="07-Action-Methods">ActionMethod</A>s to manipulate the property
 value.</LI>
 <LI>Collection Property: A 'collection property' is a property that returns
 an collection of either value properties (<A href="null">primitive data type</A>) or reference properties (<A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s).
 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will display these types as a table. If
 the user clicks on a row a <A href="http://en.wikipedia.org/wiki/Context_menu">context menu</A> opens,
 containing <A href="07-Action-Methods">ActionMethod</A>s to manipulate the property value.
 Collections must be initialized (collection properties should never return
 null). Collection properties should not contain large collections. If you
 have a big collection associated with a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> it is better to
 return the collection from an <A href="07-Action-Methods">ActionMethod</A> in the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>, so that the table is displayed on a new tab.</LI>
 </UL>
 
 <H3>Property behavior</H3>
 You can specify certain things about both the behavior and presentation of
 properties by adding specific attributes or methods. See section
 <A href="08-Object-behavior">ObjectBehavior</A>.

 </P></P>
 
 <A name="Action Methods"><H2>Action Methods</H2></A> 
 <P>
 Domain objects can contain action methods (see <A>DomainObjectActionMethod</A> section)
 </P> IntrospectArchitecture
 
 
 

---
<A href="01-The-Introspect-Framework">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="03-The-Service-Layer">Next&gt;</A>