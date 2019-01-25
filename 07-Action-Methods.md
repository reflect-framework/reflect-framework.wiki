<div id="content">
 <h1 id="ActionMethods">Action Methods</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectpropertyactionmethod.java"></a> </p>
 <p> <a href="ReferenceName_reflectinfrastructureprojects">DomainObject</a>s may have <a href="ReferenceName_objectbehavior_validation">ActionMethod</a>s that do something with the value of a <a href="ReferenceName_objectbehavior_validation_validationmethods">DomainObjectProperty</a> (e.g. manipulate it). </p> 
 <p> The name of the ActionMethod for a <a href="ReferenceName_objectbehavior_validation_validationmethods">DomainObjectProperty</a> must begin with the action name, followed by its property name </p> Examples: 
 <ul> 
  <li>A ShoppingCar object may have an property lineItems that has a <a href="ReferenceName_objectbehavior_validation">DomainObjectPropertyActionMethod</a>s such as addLineItems(LineItem lineItem) or removeLineItem(LineItem lineItem) or removeAllLineItems().</li> 
  <li>A Customer object may have an property address that has a PropertyActionMethod such as moveToNewAddress(Address new Address)</li> 
 </ul> 
 <a href="ReferenceName_objectbehavior_validation">ActionMethod</a>s of 
 <a href="ReferenceName_reflectinfrastructureprojects">DomainObject</a>s are displayed as menu items in the PropertyMenu. 
 <h3 id="ActionMethods_DomainObjectPropertyMenu">Domain Object Property Menu</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectpropertymenu.java"></a> TODO PICTURE property context MENU and field table row context menu </p> 
 <p> The <a href="ReferenceName_actionmethods_domainobjectpropertymenu">DomainObjectPropertyMenu</a> is displayed as a <a href="https://en.wikipedia.org/wiki/Context_menu">context menu</a> in a <a href="ReferenceName_objectbehavior_fieldmode">FormTab</a> when the menu button of a referenceProperty or a row of a collectionproperty is clicked. The propertyMenu allows a user to manipulate a <a href="ReferenceName_objectbehavior_validation_validationmethods">DomainObjectProperty</a>. It contains all <a href="ReferenceName_objectbehavior_validation">DomainObjectPropertyActionMethod</a>s of and all <a href="ReferenceName_objectbehavior_validation">ActionMethod</a>s of <a href="ReferenceName_reflectinfrastructureprojects">ServiceObject</a>s that take the <a href="ReferenceName_reflectinfrastructureprojects">DomainObject</a> as a parameter. Each <a href="ReferenceName_reflectinfrastructureprojects">ServiceObject</a> is displayed as a sub menu. </p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>