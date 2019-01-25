<div id="content">
 <h1 id="ActionMethods">Action Methods</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_info_actionmethod_actionmethod.java"></a> </p>
 <p> An <a href="#ActionMethods">ActionMethod</a> is a method in a <a href="#TheDomainLayer_DomainObjects">DomainObject</a> or <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a> that is displayed by the <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> as a menu item. An <a href="#ActionMethods">ActionMethod</a> is invoked by the <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> when the user clicks on the menu item. </p> 
 <h2 id="ActionMethods_ActionMethodsForDomainObjects">Action Methods for Domain Objects</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod.java"></a> </p> 
 <p> <a href="#TheDomainLayer_DomainObjects">DomainObject</a>s may have <a href="#ActionMethods">ActionMethod</a>s that to do something with or for the given <a href="#TheDomainLayer_DomainObjects">DomainObject</a>. In example: an ShoppingCart object may have an ActionMethod such as checkout(). </p> 
 <h3 id="ActionMethods_ActionMethodsForDomainObjects_DomainObjectMenu">Domain Object Menu</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_formmenu.java"></a> TODO PICTURE Domain object MENU and table row context menu </p> 
 <p> <a href="#ActionMethods">ActionMethod</a>s of <a href="#TheDomainLayer_DomainObjects">DomainObject</a>s are displayed as menu items in the <a href="#ActionMethods_ActionMethodsForDomainObjects_DomainObjectMenu">FormMenu</a>. </p> 
 <p> The <a href="#ActionMethods_ActionMethodsForDomainObjects_DomainObjectMenu">FormMenu</a> is displayed on the <a href="https://en.wikipedia.org/wiki/Toolbar">toolbar</a> of a <a href="ReferenceName_reflect_reflect-for-vaadin_src_main_java_nth_reflect_ui_vaadin_tab_form_formtab.java">FormTab</a> (that displays a <a href="#TheDomainLayer_DomainObjects">DomainObject</a>) or as a <a href="">context menu</a> when the user clicks on a row of a <a href="ReferenceName_reflect_reflect-for-swing_src_main_java_nth_reflect_fw_ui_swing_tab_table_tabletab.java">TableTab</a>. The <a href="#ActionMethods_ActionMethodsForDomainObjects_DomainObjectMenu">FormMenu</a> allows a user to perform an action on or with a <a href="#TheDomainLayer_DomainObjects">DomainObject</a>. An <a href="#ActionMethods_ActionMethodsForDomainObjects_DomainObjectMenu">FormMenu</a> contains all the <a href="#ActionMethods">ActionMethod</a>s of the <a href="#TheDomainLayer_DomainObjects">DomainObject</a> and all <a href="#ActionMethods">ActionMethod</a> s of <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a>s that take the <a href="#TheDomainLayer_DomainObjects">DomainObject</a> as a parameter. Each <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a> is displayed as a sub menu. </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ActionMethods_ActionMethodsForDomainObjectProperties">Action Methods for Domain Object Properties</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectpropertyactionmethod.java"></a> </p> 
 <p> <a href="#TheDomainLayer_DomainObjects">DomainObject</a>s may have <a href="#ActionMethods">ActionMethod</a>s that do something with the value of a <a href="#TheDomainLayer_Properties">DomainObjectProperty</a> (e.g. manipulate it). </p> 
 <p> The name of the ActionMethod for a <a href="#TheDomainLayer_Properties">DomainObjectProperty</a> must begin with the action name, followed by its property name </p> Examples: 
 <ul> 
  <li>A ShoppingCar object may have an property lineItems that has a <a href="#ActionMethods_ActionMethodsForDomainObjectProperties">DomainObjectPropertyActionMethod</a>s such as addLineItems(LineItem lineItem) or removeLineItem(LineItem lineItem) or removeAllLineItems().</li> 
  <li>A Customer object may have an property address that has a PropertyActionMethod such as moveToNewAddress(Address new Address)</li> 
 </ul> 
 <a href="#ActionMethods">ActionMethod</a>s of 
 <a href="#TheDomainLayer_DomainObjects">DomainObject</a>s are displayed as menu items in the PropertyMenu. 
 <h3 id="ActionMethods_ActionMethodsForDomainObjectProperties_DomainObjectPropertyMenu">Domain Object Property Menu</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectpropertymenu.java"></a> TODO PICTURE property context MENU and field table row context menu </p> 
 <p> The <a href="#ActionMethods_ActionMethodsForDomainObjectProperties_DomainObjectPropertyMenu">DomainObjectPropertyMenu</a> is displayed as a <a href="https://en.wikipedia.org/wiki/Context_menu">context menu</a> in a <a href="ReferenceName_reflect_reflect-for-vaadin_src_main_java_nth_reflect_ui_vaadin_tab_form_formtab.java">FormTab</a> when the menu button of a referenceProperty or a row of a collectionproperty is clicked. The propertyMenu allows a user to manipulate a <a href="#TheDomainLayer_Properties">DomainObjectProperty</a>. It contains all <a href="#ActionMethods_ActionMethodsForDomainObjectProperties">DomainObjectPropertyActionMethod</a>s of and all <a href="#ActionMethods">ActionMethod</a>s of <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a>s that take the <a href="#TheDomainLayer_DomainObjects">DomainObject</a> as a parameter. Each <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a> is displayed as a sub menu. </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ActionMethods_ActionMethodsForServiceObjects">Action Methods for Service Objects</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_serviceobjectactionmethod.java"></a> </p> 
 <p> <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a>s exist because they always have one ore more <a href="#ActionMethods">ActionMethod</a>s. ActionMethods of serviceObjects can appear as menu items in the <a href="#ActionMethods_ActionMethodsForServiceObjects_MainMenu">MainMenu</a>, <a href="#ActionMethods_ActionMethodsForDomainObjects_DomainObjectMenu">FormMenu</a>, or <a href="#ActionMethods_ActionMethodsForDomainObjectProperties_DomainObjectPropertyMenu">DomainObjectPropertyMenu</a> </p> 
 <p> In Example: a CustomerService object may have an <a href="#ActionMethods">ActionMethod</a> such as findCustomer(CustomerSearchArgument searchArgument) that is displayed in the <a href="#ActionMethods_ActionMethodsForServiceObjects_MainMenu">MainMenu</a>. </p> 
 <h3 id="ActionMethods_ActionMethodsForServiceObjects_MainMenu">Main menu</h3> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_mainmenu_mainmenu.java"></a> TODO PICTURE MAIN MENU </p> 
 <p> The <a href="#ActionMethods_ActionMethodsForServiceObjects_MainMenu">MainMenu</a> is displayed on a panel on the left hand side of the user interface. Sometimes this panel is hidden but it can always be made visible again using the menu icon on the <a href="#TheUserInterfaceLayer_GraphicalUserInterfaceApplicationBar">ApplicationBar</a>. The <a href="#ActionMethods_ActionMethodsForServiceObjects_MainMenu">MainMenu</a> provides the user access to the <a href="#TheDomainLayer_DomainObjects">DomainObject</a>s so that the user can work on them. The <a href="#ActionMethods_ActionMethodsForServiceObjects_MainMenu">MainMenu</a> contains all <a href="#ActionMethods">ActionMethod</a>s of <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a>s that either have no method parameter or have an <a href="#ObjectBehavior_ParameterRandomGenerator_ParameterFactoryAnnotation">ParameterFactory</a>. </p> 
 <p> <a href="#ActionMethods">ActionMethod</a>s of <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a>s that take a <a href="#TheDomainLayer_DomainObjects">DomainObject</a> as a parameter and have no <a href="#ObjectBehavior_ParameterRandomGenerator_ParameterFactoryAnnotation">ParameterFactory</a> are displayed in <a href="#ActionMethods_ActionMethodsForDomainObjects_DomainObjectMenu">FormMenu</a>s and propertyMenus. </p> Each 
 <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a> is always displayed as a sub menu 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ActionMethods_ActionMethodsConvention">Action Methods Convention</h2> 
 <p> Any method in a <a href="#TheDomainLayer_DomainObjects">DomainObject</a> or <a href="#TheServiceLayer_ServiceObjects">ServiceObject</a> can be an Action method, provided that it complies with the following convention: </p> 
 <ul> 
  <li>The method has no parameter or a single <a href="#TheDomainLayer_DomainObjects">DomainObject</a> parameter</li> 
  <li>Its return type (if any) are types recognized by the <a href="#TheReflectFramework">ReflectFramework</a> (see below)</li> 
  <li>The method is not a getter method or a setter method (see <a href="#TheDomainLayer_Properties">DomainObjectProperty</a>)</li> 
  <li>The method is not a <a href="#ObjectBehavior_BehavioralMethods">BehavioralMethod</a></li> 
  <li>The method is public (not private)</li> 
  <li>The method is NOT static</li> 
 </ul> 
 <h2 id="ActionMethods_ActionMethodNames">Action method names</h2> 
 <p> The name of an <a href="#ActionMethods">ActionMethod</a> should describe the action and match the <a href="http://martinfowler.com/bliki/UbiquitousLanguage.html">Ubiquitous Language</a> (in terms understood by both users and developers). Keep in mind that the goal of a user is almost never to create, update or delete objects. Method names like: createPerson(Person person), updatePerson(Person person) and removePerson(Person person) should therefore be avoided where possible. Method names like addNewBorn(BirthCirtificate birthCirtificate), addMarriage(Marriage marriage), deceased(DeathCertificate deathCertificate) would be better method names. </p> 
 <h2 id="ActionMethods_ActionMethodParameter">Action method parameter</h2> 
 <p> An action method either has no parameter or a single <a href="#TheDomainLayer_DomainObjects">DomainObject</a> as a parameter. If not, the <a href="#TheReflectFramework">ReflectFramework</a> will not recognize a method as an <a href="#ActionMethods">ActionMethod</a>. </p> 
 <h2 id="ActionMethods_ActionMethodReturnValue">Action method return value</h2> 
 <p> The <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> renders the output of a method, depending on the type of the action method return value: </p> 
 <ul> 
  <li>No return value (void method): The <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> will display a short message when the method has been executed</li> 
  <li><a href="https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html">A primitive data type</a>: The <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> will display a message dialog that displays the return value after the method is been executed</li> 
  <li>A <a href="#TheDomainLayer_DomainObjects">DomainObject</a>: The <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> displays the <a href="#TheDomainLayer_DomainObjects">DomainObject</a> in a form on a new tab.</li> 
  <li>A <a href="http://en.wikipedia.org/wiki/Java_collections_framework">collection</a> of <a href="#TheDomainLayer_DomainObjects">DomainObject</a>s: The <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> displays the <a href="#TheDomainLayer_DomainObjects">DomainObject</a>s in table on a new tab.</li> 
  <li>A URI: The <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> displays the contents of the URI on a new tab.</li> 
  <li>A <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_downloadstream.java">DownloadStream</a>: The <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> will open a &quot;Save as&quot; dialog&quot; so that the file can be down loaded.</li> 
 </ul> 
 <p></p> 
 <h2 id="ActionMethods_ActionExecutionModes">Action execution modes</h2> 
 <p> <a href="#ActionMethods">ActionMethod</a>s can be annotated, so that the <a href="#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> knows how the <a href="#ActionMethods">ActionMethod</a> needs to be invoked after the user has clicked on the corresponding menu item. For more information see <a href="#ObjectBehavior_ExecutionMode">ExecutionMode</a> </p> 
 <h2 id="ActionMethods_ActionBehavior">Action behavior</h2> 
 <p> You can specify certain things about both the behavior and presentation of actions methods, such as their display name, icon, visibility, enabled state, etc with help of annotations or behavior methods. See the sections on <a href="#ObjectBehavior">ObjectBehavior</a>. </p> 
 <p></p> 
</div>