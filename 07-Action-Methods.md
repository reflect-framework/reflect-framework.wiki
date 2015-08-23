<A name="Action Methods"><H1>Action Methods</H1></A> 

 <P>
 An <A href="07-Action-Methods">ActionMethod</A> is a method in a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A> that is displayed by the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> as a menu item. An <A href="07-Action-Methods">ActionMethod</A> is
 invoked by the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> when the user clicks on the
 menu item.
 </P>
 <A name="Action Methods for Domain Objects"><H2>Action Methods for Domain Objects</H2></A>
 <P>
 

 <P>
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s may have <A href="07-Action-Methods">ActionMethod</A>s that to do something
 with or for the given <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></P>. In example: an ShoppingCart
 object may have an ActionMethod such as checkout().
 </P>
 <H3>Domain Object Menu</H3>
 <P>
 

 TODO PICTURE Domain object MENU and table row context menu
 <P>
 <A href="07-Action-Methods">ActionMethod</A>s of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s are displayed as menu items in
 the <A href="07-Action-Methods#domain-object-menu">DomainObjectMenu</A></P>.
 </P>
 <P>
 The <A href="07-Action-Methods#domain-object-menu">DomainObjectMenu</A> is displayed on the <A href="https://en.wikipedia.org/wiki/Toolbar">toolbar</A> of a
 <A>FormView</A> (that displays a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>) or as a <A href="">context
 menu</A> when the user clicks on a row of a table view. The <A href="07-Action-Methods#domain-object-menu">DomainObjectMenu</A>
 allows a user to perform an action on or with a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>. An
 <A href="07-Action-Methods#domain-object-menu">DomainObjectMenu</A> contains all the <A href="07-Action-Methods">ActionMethod</A>s of the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> and all
 <A href="07-Action-Methods">ActionMethod</A> s of <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s that take the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> as a parameter. Each <A href="03-The-Service-Layer#service-objects">ServiceObject</A> is displayed
 as a sub menu.
 </P>
 
 
 <A name="Action Methods for Domain Object Properties"><H2>Action Methods for Domain Object Properties</H2></A>
 <P>
 

 <P>
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s may have <A href="07-Action-Methods">ActionMethod</A>s that do something with
 the value of a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A></P> (e.g. manipulate it).
 </P>
 <P>
 The name of the ActionMethod for a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> must begin
 with the action name, followed by its property name
 </P>
 Examples:
 <UL>
 <LI>A ShoppingCar object may have an property lineItems that has a
 <A href="07-Action-Methods#action-methods-for-domain-object-properties">DomainObjectPropertyActionMethod</A>s such as addLineItems(LineItem
 lineItem) or removeLineItem(LineItem lineItem) or removeAllLineItems().</LI>
 <LI>A Customer object may have an property address that has a
 PropertyActionMethod such as moveToNewAddress(Address new Address)</LI>
 </UL>
 <A href="07-Action-Methods">ActionMethod</A>s of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s are displayed as menu items in
 the PropertyMenu.
 
 <H3>Domain Object Property Menu</H3> 
 <P>
 

 TODO PICTURE property context MENU and field table row
 context menu
 <P>
 The <A href="07-Action-Methods#domain-object-property-menu">DomainObjectPropertyMenu</A> is displayed as a <A href="https://en.wikipedia.org/wiki/Context_menu">context menu</A> in a
 formview when the menu button of a referenceProperty or a row of a
 collectionproperty is clicked. The propertyMenu allows a user to manipulate a
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>. It contains all
 <A href="07-Action-Methods#action-methods-for-domain-object-properties">DomainObjectPropertyActionMethod</A>s of and all <A href="07-Action-Methods">ActionMethod</A>s of
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s that take the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> as a parameter.
 Each <A href="03-The-Service-Layer#service-objects">ServiceObject</A></P> is displayed as a sub menu.
 </P>
  
 
 <A name="Action Methods for Service Objects"><H2>Action Methods for Service Objects</H2></A>
 <P>
 

 <P>
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s exist because they always have one ore more
 <A href="07-Action-Methods">ActionMethod</A>s. ActionMethods of serviceObjects can appear as menu
 items in the <A href="07-Action-Methods#main-menu">MainMenu</A>, <A href="07-Action-Methods#domain-object-menu">DomainObjectMenu</A>, or
 <A href="07-Action-Methods#domain-object-property-menu">DomainObjectPropertyMenu</A></P>
 </P>
 <P>
 In Example: a CustomerService object may have an <A href="07-Action-Methods">ActionMethod</A> such as
 findCustomer(CustomerSearchArgument searchArgument) that is displayed in the
 <A href="07-Action-Methods#main-menu">MainMenu</A>.
 </P>
 <H3>Main menu</H3> 

 TODO PICTURE MAIN MENU
 <P>
 The <A href="07-Action-Methods#main-menu">MainMenu</A> is displayed on a panel on the left hand side of the user
 interface (sometimes this panel is hidden but it can always be made visible
 again using the main toolbar. The main menu provides the user access to the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s so that the user can work on them. The <A href="07-Action-Methods#main-menu">MainMenu</A> contains all
 <A href="07-Action-Methods">ActionMethod</A>s of <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s that either have no method parameter or have
 an <A>ParameterFactory</A>.
 </P>
 <P>
 <A href="07-Action-Methods">ActionMethod</A>s of <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s that take a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> as a parameter and
 have no <A>ParameterFactory</A> are displayed in <A href="07-Action-Methods#domain-object-menu">DomainObjectMenu</A>s and
 propertyMenus.
 </P>
 Each <A href="03-The-Service-Layer#service-objects">ServiceObject</A> is always displayed as a sub menu
 
 
 
 <A name="Action Methods Convention"><H2>Action Methods Convention</H2></A>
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
 <LI>The method is not a <A href="08-Object-behavior#behavioral-methods">BehavioralMethod</A></LI>
 <LI>The method is public (not private)</LI>
 <LI>The method is NOT static</LI>
 </UL>
 <A name="Action method names"><H2>Action method names</H2></A>
 <P>
 The name of an <A href="07-Action-Methods">ActionMethod</A> should describe the action and match the
 <A href="http://martinfowler.com/bliki/UbiquitousLanguage.html">Ubiquitous
 Language</A> (in terms understood by both users and developers). Keep in mind
 that the goal of a user is almost never to create, update or delete objects.
 Method names like: createPerson, updatePerson and removePerson should
 therefore be avoided where possible. Method names like registerNewBirth,
 registerMarriage, registerPersonDeceased would be better names.
 </P>
 <A name="Action method parameter"><H2>Action method parameter</H2></A>
 <P>
 An action method either has no parameter or a single <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> as
 a parameter. If not, the Introspect Framework will not recognize a method as
 an <A href="07-Action-Methods">ActionMethod</A>.
 </P>
 <A name="Action method return value"><H2>Action method return value</H2></A>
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
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s in table on a new tab.</LI>
 <LI>A URI: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the contents of the
 URI on a new tab.</LI>
 <LI>A <A>DownloadStream</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will open a
 &quot;Save as&quot; dialog&quot; so that the file can be down loaded.</LI>
 </UL>
 </P>
 <A name="Action execution modes"><H2>Action execution modes</H2></A>
 <P>
 <A href="07-Action-Methods">ActionMethod</A>s can be annotated, so that the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> knows how the <A href="07-Action-Methods">ActionMethod</A> needs to
 be invoked after the user has clicked on the corresponding menu item. For
 more information see <A href="08-Object-behavior#execution-mode">ExecutionMode</A>
 </P>
 
 <A name="Action behavior"><H2>Action behavior</H2></A>
 <P>
 You can specify certain things about both the behavior and presentation of
 actions methods, such as their display name, icon, visibility, enabled state,
 etc with help of annotations or behavior methods. See the sections on
 <A href="08-Object-behavior">ObjectBehavior</A>.
 </P>
 
 

---
<A href="06-The-UserInterface-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="08-Object-behavior">Next&gt;</A>