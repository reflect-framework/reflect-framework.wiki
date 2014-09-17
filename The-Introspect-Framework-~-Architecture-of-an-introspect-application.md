[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/The-Introspect-Framework-~-Introspect-Licence)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/The-Introspect-Framework-~-IntrospectFramework)
***
The Introspect Framework helps you to create a [multi layer](http://en.wikipedia.org/wiki/Multilayered_architecture)[ed](http://en.wikipedia.org/wiki/Multilayered_architecture)[architecture](http://en.wikipedia.org/wiki/Multilayered_architecture) for your application. A multi layer architecture has several [design principles](http://martinfowler.com/bliki/LayeringPrinciples.html):<br>
* Separation of concerns (separate responsibilities within the application into different layers).
* Low coupling between layers, high cohesion within them.
* User interface modules should contain no business logic.
* Layers should be testable individual. 
* Business logic layers contain no user interface and don't refer to user interface modules.
* No circular references between layers. 
* Business layer only uses abstractions of technological services. 
* Lower layers should not depend on upper layers. 
* Layers should be shy about their internals. 
* Layers may share infrastructural aspects (eg security) 
* Inbound external interface modules (eg web service handlers) should not contain business logic. <br>These multi layer architecture design principles try to prevent [spaghetti code](http://en.wikipedia.org/wiki/Spaghetti_code), which is hard to extend, hard to trouble shoot, hard to test, and hard to keep [bug](http://en.wikipedia.org/wiki/Software_bug) free.<br><br>There are many different opinions on how a multi layered architecture [should look like](https://www.google.nl/search?q=layered+architecture&tbm=isch). It really doesn’t matter what it should look like, as long as your multi layered architecture complies with the design principles above. Below you will find one representation of a multi tier application, to explain how a application with the introspect application could (/should) look like. <br><br><br><br><br>Red objects are provided by the Introspect framework<br>Yellow objects need to be written or included by the developer.<br><br>These layers are explained in the following chapters. Please read Eric Evans brilliant book Domain Driven Design. In his book he explains (among other things) the well accepted concept of domain objects being the core layer of an application and the functions of the other layers.<br><br><br>The Introspect Framework has 2 additional objects that do not fit in any of these layers.<br>
* IntrospectFramework object, which is basically a dependency injection container that creates, links and holds references to all the objects above
* IntrospectApplication object, provides all the information needed to initialize the Introspect Framework object

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/The-Introspect-Framework-~-Introspect-Licence)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/The-Introspect-Framework-~-IntrospectFramework)