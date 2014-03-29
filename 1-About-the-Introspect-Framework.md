# The Introspect Framework
Introspect is a light weight [Java](http://en.wikipedia.org/wiki/Java_(programming_language)) [Application Framework](http://en.wikipedia.org/wiki/Application_framework). 
It provides a framework with basic functionalities that to develop applications for the desktop (based on [Swing](http://en.wikipedia.org/wiki/Swing_(Java))), mobile devices (based on [Android](http://en.wikipedia.org/wiki/Android_(operating_system))), the web (based on [Vaadin](http://en.wikipedia.org/wiki/Vaadin)) and [command line](http://en.wikipedia.org/wiki/Command-line_interface).

## Core Values
Introspect is designed around the following core values:
* Based on the [Naked Objects Design Pattern](http://en.wikipedia.org/wiki/Naked_objects)
  * All [business logic](http://en.wikipedia.org/wiki/Business_logic) should be encapsulated onto the [domain objects](http://en.wikipedia.org/wiki/Business_object_(computer_science)). This principle is not unique to naked objects: it is just a strong commitment to [encapsulation](http://en.wikipedia.org/wiki/Information_hiding).
  * The [user interface](http://en.wikipedia.org/wiki/User_interface) should be a direct representation of the domain objects, with all user actions consisting, explicitly, of creating or retrieving domain objects and/or invoking [methods](http://en.wikipedia.org/wiki/Method_(computer_science)) on those objects. This principle is also not unique to naked objects: it is just a specific interpretation of an [object-oriented user interface (OOUI)](http://en.wikipedia.org/wiki/Object-oriented_user_interface).
  * The user interface should be created 100% automatically from the definition of the domain objects. Introspect uses [reflection](http://en.wikipedia.org/wiki/Reflection_(computer_science)) instead of code generation.


[Back to index](https://github.com/ntenhoeve/Introspect-Framework/wiki)