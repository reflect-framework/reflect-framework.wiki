[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-LanguageProvider)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-Lifecycle-of-modules)
***
The Introspect Framework provides a basic implementation of [dependency injection](http://en.wikipedia.org/wiki/Dependency_injection) framework. <br><br>Please read Martin Fowlers [“Inversion of Control Containers and the Dependency Injection pattern”](http://www.martinfowler.com/articles/injection.html) article, to understand the advantages of a Dependency Injection<br><br>The introspect Framework was designed with the following considerations:<br>
* The Introspect Framework only supports constructor injection. See the [“Constructor versus Setter Injection”](http://www.martinfowler.com/articles/injection.html) chapter in Martin Fowlers article, to understand why we favour constructor injection.  
* 
* [Application Object]
* [Introspection][Framework][Object]
* [Provider][][Objects]
* [Front End Service Objects]
* [Back End Service Objects]
* Domain objects can not be injected: Service object know domain objects and not the other way around.<br><br>

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-LanguageProvider)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-Lifecycle-of-modules)