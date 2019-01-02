<div id="content">
 <h1 id="TheUserInterfaceLayer">The UserInterface Layer</h1> 
 <p><a id="Reference_UserInterfaceLayer"></a> The <a href="06-The-UserInterface-Layer">UserInterfaceLayer</a> is also know as presentation layer (although I think that 'presentation layer' is a poor name, because it is responsible for so much more). The <a href="06-The-UserInterface-Layer">UserInterfaceLayer</a> contains the <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a>, which is responsible for showing information to the user and processing the information from the user using the objects in the lower layers (see <a href="01-The-Reflect-Framework#architecture-of-an-reflect-application">ReflectArchitecture</a>). </p>
 <p> The <a>UserInterfaceContainer</a> is an <a href="01-The-Reflect-Framework#dependency-injection-container">DependencyInjectionContainer</a> that represents the <a href="06-The-UserInterface-Layer">UserInterfaceLayer</a> and holds and manages the <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a>. </p> Note that this layer is the top layer, which means it may know all the objects in the lower layers but not visa versa! See 
 <a href="01-The-Reflect-Framework#architecture-of-an-reflect-application">ReflectArchitecture</a> 
 <h2 id="TheUserInterfaceLayer_UserInterfaceController">User Interface Controller</h2> 
 <p><a id="Reference_UserInterfaceController"></a> </p>
 <p> The <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a> is responsible for showing information to the user (or other systems) and processing the information from the user using the objects in the lower layers (see <a href="01-The-Reflect-Framework#architecture-of-an-reflect-application">ReflectArchitecture</a>). </p> 
 <p> See the <a href="09-Reflect-Application-Projects-(Getting-started)">ReflectApplicationProjects</a> section to learn what types of user interfaces are available, or download all the sources of the <a href="01-The-Reflect-Framework">ReflectFramework</a> projects and see the class hierarchy of the <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a> class to find all the different user interface implementations. </p> 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceController">Graphical User Interface Controller</h2>
 <p><a id="Reference_GraphicalUserinterfaceController"></a> </p>
 <p> The <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a> provides a basic interface which is fine for handling communication with other systems (e.g. a <a href="https://simple.wikipedia.org/wiki/SOAP_(protocol)">SOAP</a> or <a href="https://en.wikipedia.org/wiki/Representational_state_transfer">RESTFULL interface</a> ) or with a person or other system via a <a href="https://en.wikipedia.org/wiki/Command-line_interface">command line interface</a>. </p> 
 <p> The <a href="06-The-UserInterface-Layer#graphical-user-interface-controller">GraphicalUserinterfaceController</a> extends the <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a> and adds functionality needed for a <a herf="https://en.wikipedia.org/wiki/Graphical_user_interface">Graphical User Interface</a>. The <a href="06-The-UserInterface-Layer#graphical-user-interface-controller">GraphicalUserinterfaceController</a> creates and manipulates a <a href="06-The-UserInterface-Layer#graphical-user-interface-main-window">MainWindow</a> for a person to interact with. </p>
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceMainWindow">Graphical User Interface Main Window</h2>
 <p><a id="Reference_MainWindow"></a> TODO PICTURE MAIN WINDOW </p>
 <p> The <a href="06-The-UserInterface-Layer#graphical-user-interface-main-window">MainWindow</a> contains all the <a>ReflectGuiComponent</a>s needed for a <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication</a>: </p> 
 <ul> 
  <li><a href="06-The-UserInterface-Layer#application-bar">ApplicationBar</a></li> 
  <li><a>MainMenu</a></li> 
  <li><a href="06-The-UserInterface-Layer#tab">Tab</a>s</li> 
 </ul> 
 <p></p> 
 <p> </p>
 <h2 id="TheUserInterfaceLayer_ApplicationBar">Application Bar</h2>
 <p><a id="Reference_ApplicationBar"></a> </p>
 <p> A <a href="06-The-UserInterface-Layer#application-bar">ApplicationBar</a> is a <a>ReflectGuiComponent</a>. It is located at the top over the whole width of the application.It provides content and actions related to the current screen. It’s used for branding, screen titles, navigation, and actions. </p> 
 <h3 id="TheUserInterfaceLayer_ApplicationBar_Principles">Principles</h3> 
 <ul> 
  <li>Persistent: Top app bars appear at the top of each screen in an app, and can disappear upon scroll when the <a>ReflectDisplayHeight.SMALL</a>.</li> 
  <li>Guiding: Top app bars provide a reliable way to guide users through an app.</li> 
  <li>Consistent: Top app bars have a consistent position and content to increase familiarity.</li> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_ApplicationBar_Anatomy">Anatomy</h3> 
 <p> The recommended placement of elements in a top app bar for left-to-right languages is: </p> 
 <ul> 
  <li>Place navigation on the far left</li> 
  <li>Place any titles to the right of navigation</li> 
  <li>Place contextual actions to the right of navigation</li> 
  <li>Place an overflow menu (if used) to the far right</li> 
 </ul> 
 <p></p> 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_MainMenu">Main Menu</h2>
 <p><a id="Reference_MainMenu"></a> TODO PICTURE MAIN MENU </p>
 <p> The <a>MainMenu</a> is displayed on a panel on the left hand side of the user interface. Sometimes this panel is hidden but it can always be made visible again using the menu icon on the <a href="06-The-UserInterface-Layer#application-bar">ApplicationBar</a>. The <a>MainMenu</a> provides the user access to the <a href="02-The-Domain-Layer#domain-objects">DomainObject</a>s so that the user can work on them. The <a>MainMenu</a> contains all <a href="07-Action-Methods">ActionMethod</a>s of <a href="03-The-Service-Layer#service-objects">ServiceObject</a>s that either have no method parameter or have an <a href="08-Object-behavior#parameterfactory-annotation">ParameterFactory</a>. </p> 
 <p> <a href="07-Action-Methods">ActionMethod</a>s of <a href="03-The-Service-Layer#service-objects">ServiceObject</a>s that take a <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> as a parameter and have no <a href="08-Object-behavior#parameterfactory-annotation">ParameterFactory</a> are displayed in <a href="07-Action-Methods#domain-object-menu">FormMenu</a>s and propertyMenus. </p> Each 
 <a href="03-The-Service-Layer#service-objects">ServiceObject</a> is always displayed as a sub menu 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_Tab">Tab</h2>
 <p><a id="Reference_Tab"></a> </p>
 <p> A <a href="06-The-UserInterface-Layer#tab">Tab</a> is a <a>ReflectGuiComponent</a> on which some kind of information is displayed. This is often a <a href="06-The-UserInterface-Layer#form-tab">FormTab</a> or a <a href="06-The-UserInterface-Layer#table-tab">TableTab</a> that show the results or parameter of a <a href="07-Action-Methods">ActionMethod</a>. A graphical user interface of a <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication</a> can have multiple tabs at the same time (see <a href="https://en.wikipedia.org/wiki/Tab_(GUI)">tabbed document interface (TDI)</a>). Only one <a href="06-The-UserInterface-Layer#tab">Tab</a> wil be displayed at a time. Each <a href="06-The-UserInterface-Layer#tab">Tab</a> will have a TabHeader that is displayed in the TabHeaderBar. You can select another <a href="06-The-UserInterface-Layer#tab">Tab</a> by clicking on one of the other TabHeaders or the TabSelectionButton </p> 
 <p> A <a>GraphicalUserInterfaceApplication</a> can contain multiple types of tabs: </p>
 <h3 id="TheUserInterfaceLayer_Tab_TableTab">Table Tab</h3>
 <p><a id="Reference_TableTab"></a> A <a href="06-The-UserInterface-Layer#table-tab">TableTab</a> is a <a>ReflectGuiComponent</a>. It shows the user a table or grid of values which could be <a href="02-The-Domain-Layer#domain-objects">DomainObject</a>. These values (an array, list, set or queue) is the result of a <a href="07-Action-Methods">ActionMethod</a>. <a href="06-The-UserInterface-Layer#table-tab">TableTab</a>s are normally used to select e <a href="02-The-Domain-Layer#domain-objects">DomainObject</a>, so that it can be viewed or manipulated with a <a href="06-The-UserInterface-Layer#form-tab">FormTab</a> </p> 
 <h3 id="TheUserInterfaceLayer_Tab_FormTab">Form Tab</h3>
 <p><a id="Reference_FormTab"></a> A <a href="06-The-UserInterface-Layer#form-tab">FormTab</a> is a <a>ReflectGuiComponent</a>. It shows the user a <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> with <a href="06-The-UserInterface-Layer#property-panels">PropertyPanel</a>s. This <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> is either a <a href="07-Action-Methods">ActionMethod</a> result (read-only) or a <a href="07-Action-Methods">ActionMethod</a> parameter (can be edited by a user depending on the <a href="08-Object-behavior#execution-mode">ExecutionMode</a> annotation of the <a href="07-Action-Methods">ActionMethod</a>. </p>
 <h3 id="TheUserInterfaceLayer_Tab_PropertyPanels">Property Panels</h3> 
 <p><a id="Reference_PropertyPanel"></a> A <a href="06-The-UserInterface-Layer#form-tab">FormTab</a> has one or more <a href="06-The-UserInterface-Layer#property-panels">PropertyPanel</a>s. Each <a href="06-The-UserInterface-Layer#property-panels">PropertyPanel</a> represents a <a href="02-The-Domain-Layer#properties">DomainObjectProperty</a> and contains: </p>
 <ul> 
  <li>a <a>PropertyLabel</a></li> 
  <li>a <a>PropertyField</a></li> 
  <li>a <a>PropertyActionMethodMenu</a></li> 
  <li><a>PropertyValidationLabel</a> if any</li> 
 </ul> 
 <p> A <a href="06-The-UserInterface-Layer#property-panels">PropertyPanel</a> usually extends some kind of <a href="https://en.wikipedia.org/wiki/List_of_graphical_user_interface_elements">user interface element (also known as component or element)</a>. The type of the user interface element depends on the framework used (e.g. JavaFx Component, Vaadin Component or Android Component). </p> 
 <p> The PropertyPanelFactory will create a PropertyPanel, by passing all necessary information as <a>Constructor</a> <a>Parameter</a>s. </p> 
 <p></p> 
 <p></p> 
 <h3 id="TheUserInterfaceLayer_Tab_CustomizedTabs">Customized tabs</h3> 
 <p> The <a href="06-The-UserInterface-Layer#table-tab">TableTab</a> and <a href="06-The-UserInterface-Layer#form-tab">FormTab</a> are normally used to select a <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> and view or manipulate it. You can create your own <a href="06-The-UserInterface-Layer#tab">Tab</a> and configure it to be used in your <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication</a> if you need a different representation of the <a href="02-The-Domain-Layer#domain-objects">DomainObject</a>s. Typical examples are: </p> 
 <ul> 
  <li>A <a href="https://en.wikipedia.org/wiki/Blog">Blog</a> where a list of Comments (<a href="02-The-Domain-Layer#domain-objects">DomainObject</a>s) are displayed in a alternative manner (See <a href="https://phraseapp.com/blog/posts/10-must-read-blogs-for-software-developer/">this blog example</a>)</li> 
  <li>A map that represents information from a MapInformation (<a href="02-The-Domain-Layer#domain-objects">DomainObject</a> (See this <a href="https://www.google.com/maps/place/Amsterdam/@52.3545653,4.7585408,11z/data=!3m1!4b1!4m5!3m4!1s0x47c63fb5949a7755:0x6600fd4cb7c0af8d!8m2!3d52.3679843!4d4.9035614">this map example</a>)</li> 
  <p></p> 
 </ul>
 <p></p> 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules">Graphical User Interface Design Rules</h2>
 <a>ReflectGraphicalDesignRules</a> 
 <p></p> 
</div>