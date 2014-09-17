[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-The-Introspect-class)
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
* Inbound external interface modules (eg web service handlers) should not contain business logic. 
These multi layer architecture design principles try to prevent [spaghetti code](http://en.wikipedia.org/wiki/Spaghetti_code), which is hard to extend, hard to trouble shoot, hard to test, and hard to keep [bug](http://en.wikipedia.org/wiki/Software_bug) free.<br><br>
There are many different opinions on how a multi layered architecture [should look like](https://www.google.nl/search?q=layered+architecture&tbm=isch). It really doesn’t matter what it should look like, as long as your multi layered architecture complies with the design principles above. Below you will find one representation of a multi tier application, to explain how a application with the introspect application could (/should) look like. <br><br><br><br><br>Red objects are provided by the Introspect framework<br>Yellow objects need to be written or included by the developer.<br><br>The Introspect Framework has 2 additional objects that do not fit in any of these layers.<br>
* IntrospectFramework object, which is basically a dependency injection container that creates, links and holds references to all the objects above
* IntrospectApplication object, provides all the information needed to initialize the Introspect Framework object<br>Please read Eric Evans brilliant book Domain Driven Design. In his book he explains (among other things) the well accepted concept of domain objects being the core layer of an application and the functions of the other layers (in Eric Evans words): <br><br>
### User Interface Layer 
Also known as presentation layer.<br>Responsible for showing information to the user and interpreting the user’s commands. The external actor might sometimes be another computer system rather than a human user.<br>
### Service Layer 
Also known as application layer.<br>Defines the jobs the software is supposed to do and directs the expressive domain objects to work out problems. The tasks this layer is responsible for are meaningful to the business or necessary for interaction with the application layers of other systems. This layer is kept thin (see Martin Fowlers article on [Anemic](http://martinfowler.com/bliki/AnemicDomainModel.html)[Domain Model](http://martinfowler.com/bliki/AnemicDomainModel.html) on why the service layer should be thin). It does not contain business rules or knowledge, but only coordinates tasks and delegates work to collaborations of domain objects in the next layer down. It does not have state reflecting the<br>business situation, but it can have state that reflects the progress of a task for the user or the program.<br>
### Domain Layer 
Also known as business layer, business logic layer, domain model layer.<br>Responsible for representing concepts of the business, information about the business situation, and business rules. State that reflects the business situation is controlled and used here, even though the technical details of storing it are delegated to the infrastructure. This layer is the<br>heart of business software.<br>
### Infrastructure Layer
Also known as [data access layer](http://en.wikipedia.org/wiki/Data_access_layer), [persistence layer](http://en.wikipedia.org/wiki/Persistence_layer), logging, networking, and other services which are required to support the service or domain layer.<br>Provide generic technical capabilities that support the higher layers: message sending for the application, persistence for the domain, drawing widgets for the UI, etc. The infrastructure layer may also support the pattern of interactions between the four layers through an architectural framework.<br> <br>

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-The-Introspect-class)