<div id="content">
 <h1 id="ActionMethods">Action Methods</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_serviceobjectactionmethod.java"></a> </p>
 <p> <a href="ReferenceName_ServiceObject">ServiceObject</a>s exist because they always have one ore more <a href="ReferenceName_ActionMethod">ActionMethod</a>s. ActionMethods of serviceObjects can appear as menu items in the <a href="ReferenceName_MainMenu">MainMenu</a>, <a href="ReferenceName_FormMenu">FormMenu</a>, or <a href="ReferenceName_DomainObjectPropertyMenu">DomainObjectPropertyMenu</a> </p> 
 <p> In Example: a CustomerService object may have an <a href="ReferenceName_ActionMethod">ActionMethod</a> such as findCustomer(CustomerSearchArgument searchArgument) that is displayed in the <a href="ReferenceName_MainMenu">MainMenu</a>. </p> 
 <h3 id="ActionMethods_MainMenu">Main menu</h3> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_mainmenu_mainmenu.java"></a> TODO PICTURE MAIN MENU </p> 
 <p> The <a href="ReferenceName_MainMenu">MainMenu</a> is displayed on a panel on the left hand side of the user interface. Sometimes this panel is hidden but it can always be made visible again using the menu icon on the <a href="ReferenceName_ApplicationBar">ApplicationBar</a>. The <a href="ReferenceName_MainMenu">MainMenu</a> provides the user access to the <a href="ReferenceName_DomainObject">DomainObject</a>s so that the user can work on them. The <a href="ReferenceName_MainMenu">MainMenu</a> contains all <a href="ReferenceName_ActionMethod">ActionMethod</a>s of <a href="ReferenceName_ServiceObject">ServiceObject</a>s that either have no method parameter or have an <a href="ReferenceName_ParameterFactory">ParameterFactory</a>. </p> 
 <p> <a href="ReferenceName_ActionMethod">ActionMethod</a>s of <a href="ReferenceName_ServiceObject">ServiceObject</a>s that take a <a href="ReferenceName_DomainObject">DomainObject</a> as a parameter and have no <a href="ReferenceName_ParameterFactory">ParameterFactory</a> are displayed in <a href="ReferenceName_FormMenu">FormMenu</a>s and propertyMenus. </p> Each 
 <a href="ReferenceName_ServiceObject">ServiceObject</a> is always displayed as a sub menu 
 <p></p> 
 <p></p> 
</div>