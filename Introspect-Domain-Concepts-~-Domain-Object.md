[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts-~-Domain-Object-Properties)
***
Domain objects represent entities, the nouns of the domain. If your application domain is a sales application it’s likely that your domain model contains domain objects such as: customers, products and orders.<br><br>You can specify certain things about both the behaviour and presentation of domain objects by adding specific attributes or methods (see chapter [Adding object behaviour]). <br>
### Domain Object Naming 
Domain objects names are nouns, such as customer, product and order. They basically describe the things that are in your application domain.<br>
### Domain Object Construction
The principle of “naked objects” is that any ['Plain Old Java Object'](http://en.wikipedia.org/wiki/Plain_Old_Java_Object) (POJO) can function as a domain object. In other words: a domain class does not have to inherit from any special class, nor implement any particular interface, nor have any specific attributes.<br><br>Extending domain classes is allowed.<br>The domain class must have a public [default constructor](http://en.wikipedia.org/wiki/Default_constructor) (with no arguments). This allows easy instantiation within the framework.<br>
### Domain Object Presentation
An Introspect Interface can display domain objects in 3 ways:<br><br><br><br><br><br><br><br>As a form<br><br>As a field in a form<br><br>As a row in a table<br>

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts-~-Domain-Object-Properties)