[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts-~-Service-Objects)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts-~-Back-end-Service-Object)
***
<br>
### Front End Service Object Naming 
Front end service objects are normally named to the domain object that they service (i.e. CustomerService).<br>
### Front End Service Object Construction
The principle of “naked objects” is that any ['Plain Old Java Object'](http://en.wikipedia.org/wiki/Plain_Old_Java_Object) (POJO) can function as a domain object. In other words: a service class does not have to inherit from any special class, nor implement any particular interface, nor have any specific attributes.<br><br>Extending service classes is allowed.<br>The service class must have a public [default constructor](http://en.wikipedia.org/wiki/Default_constructor) (with no arguments). This allows easy instantiation within the framework.<br>
### Front End Service Object Presentation
The Introspect Interface will display the public methods as menu items.<br>

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts-~-Service-Objects)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts-~-Back-end-Service-Object)