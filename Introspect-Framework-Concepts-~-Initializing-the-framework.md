[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-The-Introspect-class)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-Providers)

***
The Introspect class needs to be initialized before it can be used. This is done once using the IntrospectInitializer interface. This interface basically provides the implementations of the different [provider] interfaces.  <br><br>You can choose to implement this interface your self, but to make things easy, you can also choose to use one of the default implementations of the IntrospectInitializer interface depending on the type of application you are writing:<br>
* A command line application (CommandLineIntrospectInitializer)A command line application (CommandLineIntrospectInitializer)
* A desktop application  (SwingIntrospectInitializer)A desktop application  (SwingIntrospectInitializer)
* A mobile application (AndroidIntrospectInitializer)A mobile application (AndroidIntrospectInitializer)
* A web application (VaadinIntrospectInitializer)A web application (VaadinIntrospectInitializer)
* A command line application (CommandLineUserInterfaceProvider)A command line application (CommandLineUserInterfaceProvider)
* A desktop application  (SwingUserInterfaceProvider)A desktop application  (SwingUserInterfaceProvider)
* A mobile application (AndroidUserInterface)A mobile application (AndroidUserInterface)
* A web application (VaadinUserInterface)A web application (VaadinUserInterface)<br>Steps to initialize the introspect framework/ your application.<br>
* Choose the IntrospectInitializer implementation you need.Choose the IntrospectInitializer implementation you need.
* [service objects].[service objects].
* Initialize the introspect framework with the Introspect.initialize(yourIntrospectInitializer)Initialize the introspect framework with the Introspect.initialize(yourIntrospectInitializer)<br>code example of a swing application<br>

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-The-Introspect-class)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/Introspect-Framework-Concepts-~-Providers)