[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/About-the-introspect-Framework-~-Why-develop-yet-another-application-framework)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/About-the-introspect-Framework-~-Introspect-Licence)
***
Introspect is designed around the following core values:<br>
### Based on the Naked Objects Design Pattern
See the Wiki page on the [Naked Objects Design Pattern](http://en.wikipedia.org/wiki/Naked_objects):<br>
* All [business logic](http://en.wikipedia.org/wiki/Business_logic) should be encapsulated onto the [domain objects](http://en.wikipedia.org/wiki/Business_object_(computer_science)). This principle is not unique to naked objects: it is just a strong commitment to [encapsulation](http://en.wikipedia.org/wiki/Information_hiding).All [business logic](http://en.wikipedia.org/wiki/Business_logic) should be encapsulated onto the [domain objects](http://en.wikipedia.org/wiki/Business_object_(computer_science)). This principle is not unique to naked objects: it is just a strong commitment to [encapsulation](http://en.wikipedia.org/wiki/Information_hiding).
* The [user interface](http://en.wikipedia.org/wiki/User_interface) should be a direct representation of the domain objects, with all user actions consisting, explicitly, of creating or retrieving domain objects and/or invoking [methods](http://en.wikipedia.org/wiki/Method_(computer_science)) on those objects. This principle is also not unique to naked objects: it is just a specific interpretation of an [object-oriented user interface (OOUI)](http://en.wikipedia.org/wiki/Object-oriented_user_interface).The [user interface](http://en.wikipedia.org/wiki/User_interface) should be a direct representation of the domain objects, with all user actions consisting, explicitly, of creating or retrieving domain objects and/or invoking [methods](http://en.wikipedia.org/wiki/Method_(computer_science)) on those objects. This principle is also not unique to naked objects: it is just a specific interpretation of an [object-oriented user interface (OOUI)](http://en.wikipedia.org/wiki/Object-oriented_user_interface).
* The user interface should be created 100% automatically from the definition of the domain objects. Introspect uses [reflection](http://en.wikipedia.org/wiki/Reflection_(computer_science)) instead of code generation.The user interface should be created 100% automatically from the definition of the domain objects. Introspect uses [reflection](http://en.wikipedia.org/wiki/Reflection_(computer_science)) instead of code generation.
### Provide a good structure for applications

* Enforce [separation of concerns](http://en.wikipedia.org/wiki/Separation_of_concerns)Enforce [separation of concerns](http://en.wikipedia.org/wiki/Separation_of_concerns)
* The introspect framework exists of one static [Introspect] class and a few basic interfaces ([providers]) that can have multiple different implementations.The introspect framework exists of one static [Introspect] class and a few basic interfaces ([providers]) that can have multiple different implementations.
* The Introspect framework should only be a few kilobytes in size.The Introspect framework should only be a few kilobytes in size.
* No configuration files: There are 2 things that need to be configured. Both are configured in the code of the application:No configuration files: There are 2 things that need to be configured. Both are configured in the code of the application:
* How the framework is [initialized].How the framework is [initialized].
* How the domain objects and service objects [behave] (how the domain needs to handled by Introspect framework)How the domain objects and service objects [behave] (how the domain needs to handled by Introspect framework)
* No dependencies with an [Integrated Development](http://en.wikipedia.org/wiki/Integrated_development_environment)[Environment](http://en.wikipedia.org/wiki/Integrated_development_environment) or [build tool](http://en.wikipedia.org/wiki/Build_automation).No dependencies with an [Integrated Development](http://en.wikipedia.org/wiki/Integrated_development_environment)[Environment](http://en.wikipedia.org/wiki/Integrated_development_environment) or [build tool](http://en.wikipedia.org/wiki/Build_automation).
### Lightweight

### Simple to configure 

* Configure by exception: Reasonable defaults wherever possibleConfigure by exception: Reasonable defaults wherever possible
### No dependencies with tools
<br>

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/About-the-introspect-Framework-~-Why-develop-yet-another-application-framework)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/About-the-introspect-Framework-~-Introspect-Licence)