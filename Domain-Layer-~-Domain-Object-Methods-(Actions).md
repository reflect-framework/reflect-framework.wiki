[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Domain-Layer-~-Property-Types)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Service-Layer)
***
An action is a method that is intended to be invoked by a user - though it may also be invoked programmatically from within another method or another object.<br><br>For example:<br>
* An Order class may have an action method addOrderLine(OrderLine orderLine)
* An OrderService May have an action method findOrdersOfCustommer(Customer customer)<br>By default, any public instance method that you add to a class (whether it is a domain class or a service) will be treated as a user action, provided that it complies with the following:<br>
* The method has no or one parameter. If it has a parameter it needs to be of a type that is recognized by the Introspect framework
* Its return type (if any) are types recognized by the Introspect framework.<br>A method will also not be treated as an action if it represents a property or another recognized method. Note also that static methods are ignored by the Introspect framework.<br><br>If you have a method that you don't want to be made available as a user-action you should either:<br>
* Give it a non-public (private) access modifier
* Mark it with the VisibleInForm and/or VisibleInTable attribute with value false
* Mark it with the Enabled attribute with value false<br>You can specify certain things about both the behavior and presentation of actions by adding specific attributes or methods. See [object behavior]<br><br><br><br>

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Domain-Layer-~-Property-Types)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Service-Layer)