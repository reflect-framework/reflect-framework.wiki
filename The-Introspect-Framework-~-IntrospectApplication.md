[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/The-Introspect-Framework-~-IntrospectFramework)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/The-Introspect-Framework-~-Initializing-the-framework)
***
An Introspect Application class basically provides all the information needed (configuration) to start the [Introspect][Framework] class.<br><br>The Introspect Framework favours configuration by code over configuration by configuration files (see [“Code or configuration files”](http://www.martinfowler.com/articles/injection.html) chapter in Martin Fowlers article for the arguments why). Configuring the Introspect Framework configuration is done by implementing the IntrospectApplication interface. If you favour to use configuration files, it should not be difficult to write an application class that implement the IntrospectApplication interface which gets the information from a configuration file.<br><br>An IntrospectApplication class serves several purposes:<br><br>
* It provides the name, description and an optional icon of the application. See section [Object][Behavior]
* It provides the classes that are used in the different layers of the application. The [IntrospectFramework](https://github.com/ntenhoeve/Introspect-Framework/wiki/Contents-~-IntrospectFramework) class needs these classes so that it knows what objects need to be created. See section [initia][lizing the introspect framework]. Classes that need to be provided by the IntrospectApplication are:
* [The user interface cla][s][s]
* [Service classes]
* [Infrastructure classes]
* [Provider classes]
* In some cases the application class needs to extend a class of the user interface framework that is being used in the background:
* For mobile applications (Android) the application class needs to extend ....!!!
* For web applications (Vaadin) the application class needs to extend ....!!!<br><br>

***
[&lt;Previous](https://github.com/ntenhoeve/Introspect-Framework/wiki/The-Introspect-Framework-~-IntrospectFramework)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[&lt;Home&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Next&gt;](https://github.com/ntenhoeve/Introspect-Framework/wiki/The-Introspect-Framework-~-Initializing-the-framework)