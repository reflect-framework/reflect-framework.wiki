[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/About-the-Introspect-Framework-~-Why-develop-yet-another-application-framework)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/About-the-Introspect-Framework-~-Introspect-Licence)
***
Introspect is designed around the following core values:<br>
### Based on the Naked Objects Design Pattern
See the Wiki page on the [Naked Objects Design Pattern](http://en.wikipedia.org/wiki/Naked_objects):<br>
* All [business logic](http://en.wikipedia.org/wiki/Business_logic) should be encapsulated onto the [domain objects](http://en.wikipedia.org/wiki/Business_object_(computer_science)). This principle is not unique to naked objects: it is just a strong commitment to [encapsulation](http://en.wikipedia.org/wiki/Information_hiding).
* The [user interface](http://en.wikipedia.org/wiki/User_interface) should be a direct representation of the domain objects, with all user actions consisting, explicitly, of creating or retrieving domain objects and/or invoking [methods](http://en.wikipedia.org/wiki/Method_(computer_science)) on those objects. This principle is also not unique to naked objects: it is just a specific interpretation of an [object-oriented user interface (OOUI)](http://en.wikipedia.org/wiki/Object-oriented_user_interface).
* The user interface should be created 100% automatically from the definition of the domain objects. Introspect uses [reflection](http://en.wikipedia.org/wiki/Reflection_(computer_science)) instead of code generation.
### Provide a good structure for applications

* Enforce [separation of concerns](http://en.wikipedia.org/wiki/Separation_of_concerns) (see [Architecture of an introspect application](https://github.com/ntenhoeve/Introspect-Framework/wiki/Contents-~-Architecture-of-an-introspect-application)).
* Facilitate [domain driven design](http://en.wikipedia.org/wiki/Domain-driven_design).
* FrontEndServiceObjects+BackEndServiceObjects or ServiceObjects+InfrastructureObjects. 
* The Introspect Framework should not create a [vendor lock-in](http://en.wikipedia.org/wiki/Vendor_lock-in) (not that there is such a thing as an Introspect Framework Vendor, since it is open source). Domain classes, service classes and infrastructure classes should have no (are almost no) dependencies with the IntrospectFramework so that the IntrospectFramework could easily (within a few hours) be replaced with another dependency injection framework (like [Spring](http://en.wikipedia.org/wiki/Spring_Framework), [Guice](http://en.wikipedia.org/wiki/Google_Guice) or [Pico container](http://picocontainer.codehaus.org/)). 
* The introspect framework exists of one static [Introspect] class and a few basic interfaces ([providers]) that can have multiple different implementations.
* The Introspect framework should only be a few kilobytes in size.
* How the framework is [initialized].
* How the domain objects and service objects [behave] (how the domain needs to handled by Introspect framework)
* No dependencies with an [Integrated Development](http://en.wikipedia.org/wiki/Integrated_development_environment)[Environment](http://en.wikipedia.org/wiki/Integrated_development_environment) or [build tool](http://en.wikipedia.org/wiki/Build_automation).
### Lightweight

### Simple to configure 
The Introspect framework has no configuration files (see [“Code or configuration files”](http://www.martinfowler.com/articles/injection.html) chapter in Martin Fowlers article for the arguments why).<br><br>There are 2 things that need to be configured:<br><br>Furthermore the Introspect framework prefers “Configure by Exception”. This means that the Introspect framework uses reasonable defaults wherever possible. These default values can be overridden by the developer.<br>
### No dependencies with tools


***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/About-the-Introspect-Framework-~-Why-develop-yet-another-application-framework)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/About-the-Introspect-Framework-~-Introspect-Licence)