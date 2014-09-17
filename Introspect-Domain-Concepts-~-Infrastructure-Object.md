[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts-~-Service-Objects)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Adding-object-behaviour)
***
The principle of “naked objects” is that any 'Plain Old Java Object' (POJO) can function as a domain object. In other words: a service class does not have to inherit from any special class, nor implement any particular interface, nor have any specific attributes.<br><br>Extending service classes is allowed.<br><br>The service class must have a public default constructor (with no arguments). This allows easy instantiation within the framework. <br>
### Infrastructure Object Naming 
Back end service objects are normally named to ….<br><br>Examples:<br><br>GoogleMapsHttpClient<br>MailClient<br>CustomerReporitory<br><br><br>
### Infrastructure Object Construction
<br>The principle of “naked objects” is that any ['Plain Old Java Object'](http://en.wikipedia.org/wiki/Plain_Old_Java_Object) (POJO) can function as a domain object. In other words: a service class does not have to inherit from any special class, nor implement any particular interface, nor have any specific attributes.<br><br>Extending service classes is allowed.<br>The service class must have a public [default constructor](http://en.wikipedia.org/wiki/Default_constructor) (with no arguments). This allows easy instantiation within the framework.<br>
### Infrastructure Object Presentation
The methods of infrastructure object are not visible to the  link. <br><br>

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Domain-Concepts-~-Service-Objects)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Adding-object-behaviour)