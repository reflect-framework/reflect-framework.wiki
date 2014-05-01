[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-Initializing-the-framework)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-DomainProvider)
***
Providers are interfaces for an specific [concern](http://en.wikipedia.org/wiki/Separation_of_concerns). The introspect framework distinguishes the following concerns/ provider interfaces:

* Managing the domain (DomainProvider)Managing the domain (DomainProvider)
* Managing validation (ValidationProvider)Managing validation (ValidationProvider)
* Managing the user interface (UserInterfaceProvider)Managing the user interface (UserInterfaceProvider)
* Managing authorization (AuthorizationProvider)Managing authorization (AuthorizationProvider)
* Managing paths (PathProvider)Managing paths (PathProvider)
* Managing multi languages (LanguageProvider)Managing multi languages (LanguageProvider)
Most providers have a default implementation. For example: the DomainProvider interface has a DefaultDomainProvider implementation. 

Depending on the type application that you are going to write, you need to use a specific provider implementation. For example there are different implementations of the UserInterfaceProvider for:

You could decide to write your own implementation of a [provider] interface (or extend an existing implementation) and plug it into the Introspect Framework using the [IntrospectInitializer].

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-Initializing-the-framework)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-DomainProvider)