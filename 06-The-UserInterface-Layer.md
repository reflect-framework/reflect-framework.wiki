<div id="content">
 <h1 id="TheUserInterfaceLayer">The UserInterface Layer</h1> 
 <p><a id="Reference_UserInterfaceLayer"></a> The <a href="06-The-UserInterface-Layer">UserInterfaceLayer</a> is also know as presentation layer (although I think that 'presentation layer' is a poor name, because it is responsible for so much more). The <a href="06-The-UserInterface-Layer">UserInterfaceLayer</a> contains the <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a>. </p>
 <p> The <a>UserInterfaceContainer</a> is an <a href="01-The-Reflect-Framework#dependency-injection-container">DependencyInjectionContainer</a> that represents the <a href="06-The-UserInterface-Layer">UserInterfaceLayer</a> and holds and manages the <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a>. </p> 
 <p> Note that this layer is the top layer, which means it may know all the objects in the lower layers but not visa versa! See <a href="01-The-Reflect-Framework#architecture-of-an-reflect-application">ReflectArchitecture</a> </p> 
 <p> The <a href="01-The-Reflect-Framework">ReflectFramework</a> has multiple user interface implementations. See the <a href="09-Reflect-Application-Projects-(Getting-started)">ReflectApplicationProjects</a> section to learn what types of user interfaces are available, or download all the sources of the <a href="01-The-Reflect-Framework">ReflectFramework</a> projects and see the class hierarchy of the <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a> class to find all the different user interface implementations. </p> 
 <h2 id="TheUserInterfaceLayer_UserInterfaceController">User Interface Controller</h2> 
 <p><a id="Reference_UserInterfaceController"></a> </p>
 <p> The <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a> is responsible for showing information to the user (or other systems) and processing the information from the user using the objects in the lower layers (see <a href="01-The-Reflect-Framework#architecture-of-an-reflect-application">ReflectArchitecture</a>). </p> 
 <p> The <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a> provides a basic interface for handling communication with other systems (e.g. a <a href="https://simple.wikipedia.org/wiki/SOAP_(protocol)">SOAP</a> or <a href="https://en.wikipedia.org/wiki/Representational_state_transfer">RESTFULL interface</a>) or with a person or other system via a <a href="https://en.wikipedia.org/wiki/Command-line_interface">command line interface</a>. </p> 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceController">Graphical User Interface Controller</h2>
 <p><a id="Reference_GraphicalUserinterfaceController"></a> </p>
 <p> The <a href="06-The-UserInterface-Layer#graphical-user-interface-controller">GraphicalUserinterfaceController</a> extends the <a href="06-The-UserInterface-Layer#user-interface-controller">UserInterfaceController</a> and adds functionality needed for a <a href="https://en.wikipedia.org/wiki/Graphical_user_interface">Graphical User Interface</a>. The <a href="06-The-UserInterface-Layer#graphical-user-interface-controller">GraphicalUserinterfaceController</a> creates and manipulates a <a href="06-The-UserInterface-Layer#graphical-user-interface-main-window">MainWindow</a> for a person to interact with. </p> 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceMainWindow">Graphical User Interface Main Window</h2>
 <p><a id="Reference_MainWindow"></a> TODO PICTURE MAIN WINDOW </p>
 <p> The <a href="06-The-UserInterface-Layer#graphical-user-interface-main-window">MainWindow</a> contains all the <a>ReflectGuiComponent</a>s needed for a <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication</a>: </p> 
 <ul> 
  <li><a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a></li> 
  <li><a>MainMenu</a></li> 
  <li><a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a>s</li> 
 </ul> 
 <p></p> 
 <p> </p>
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceApplicationBar">Graphical User Interface Application Bar</h2>
 <p><a id="Reference_ApplicationBar"></a> TODO PICTURE <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> </p>
 <p> A <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> is a <a>ReflectGuiComponent</a>. It is located at the top over the whole width of the application.It provides content and actions related to the current screen. It’s used for branding, screen titles, navigation, and actions. </p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceApplicationBar_Principles">Principles</h3> 
 <ul> 
  <li>Persistent: Top app bars appear at the top of each screen in an app, and can disappear upon scroll when the <a>ReflectDisplayHeight.SMALL</a>.</li> 
  <li>Guiding: Top app bars provide a reliable way to guide users through an app.</li> 
  <li>Consistent: Top app bars have a consistent position and content to increase familiarity.</li> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceApplicationBar_Anatomy">Anatomy</h3> 
 <p> The recommended placement of elements in a top app bar for left-to-right languages is: </p> 
 <ul> 
  <li>Place navigation on the far left</li> 
  <li>Place any titles to the right of navigation</li> 
  <li>Place contextual actions to the right of navigation</li> 
  <li>Place an overflow menu (if used) to the far right</li> 
 </ul> 
 <p></p> 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceMainMenu">Graphical User Interface Main Menu</h2>
 <p><a id="Reference_MainMenu"></a> TODO PICTURE MAIN MENU </p>
 <p> The <a>MainMenu</a> is displayed on a panel on the left hand side of the user interface. Sometimes this panel is hidden but it can always be made visible again using the menu icon on the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a>. The <a>MainMenu</a> provides the user access to the <a href="02-The-Domain-Layer#domain-objects">DomainObject</a>s so that the user can work on them. The <a>MainMenu</a> contains all <a href="07-Action-Methods">ActionMethod</a>s of <a href="03-The-Service-Layer#service-objects">ServiceObject</a>s that either have no method parameter or have an <a href="08-Object-behavior#parameterfactory-annotation">ParameterFactory</a>. </p> 
 <p> <a href="07-Action-Methods">ActionMethod</a>s of <a href="03-The-Service-Layer#service-objects">ServiceObject</a>s that take a <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> as a parameter and have no <a href="08-Object-behavior#parameterfactory-annotation">ParameterFactory</a> are displayed in <a href="07-Action-Methods#domain-object-menu">FormMenu</a>s and propertyMenus. </p> Each 
 <a href="03-The-Service-Layer#service-objects">ServiceObject</a> is always displayed as a sub menu 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceTabs">Graphical User Interface Tabs</h2>
 <p><a id="Reference_Tab"></a> TODO PICTURE Tabs </p>
 <p> A <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a> is a <a>ReflectGuiComponent</a> on which some kind of information is displayed. This is often a <a href="06-The-UserInterface-Layer#form-tab">FormTab</a> or a <a href="06-The-UserInterface-Layer#table-tab">TableTab</a> that show the results or parameter of a <a href="07-Action-Methods">ActionMethod</a>. A graphical user interface of a <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication</a> can have multiple tabs at the same time (see <a href="https://en.wikipedia.org/wiki/Tab_(GUI)">tabbed document interface (TDI)</a>). Only one <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a> wil be displayed at a time. Each <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a> will have a TabHeader that is displayed in the TabHeaderBar. You can select another <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a> by clicking on one of the other TabHeaders or the TabSelectionButton </p> 
 <p> A <a>GraphicalUserInterfaceApplication</a> can contain multiple types of tabs: </p>
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceTabs_TableTab">Table Tab</h3>
 <p><a id="Reference_TableTab"></a> A <a href="06-The-UserInterface-Layer#table-tab">TableTab</a> is a <a>ReflectGuiComponent</a>. It shows the user a table or grid of values which could be <a href="02-The-Domain-Layer#domain-objects">DomainObject</a>. These values (an array, list, set or queue) is the result of a <a href="07-Action-Methods">ActionMethod</a>. <a href="06-The-UserInterface-Layer#table-tab">TableTab</a>s are normally used to select e <a href="02-The-Domain-Layer#domain-objects">DomainObject</a>, so that it can be viewed or manipulated with a <a href="06-The-UserInterface-Layer#form-tab">FormTab</a> </p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceTabs_FormTab">Form Tab</h3>
 <p><a id="Reference_FormTab"></a> A <a href="06-The-UserInterface-Layer#form-tab">FormTab</a> is a <a>ReflectGuiComponent</a>. It shows the user a <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> with <a href="06-The-UserInterface-Layer#property-panels">PropertyPanel</a>s. This <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> is either a <a href="07-Action-Methods">ActionMethod</a> result (read-only) or a <a href="07-Action-Methods">ActionMethod</a> parameter (can be edited by a user depending on the <a href="08-Object-behavior#execution-mode">ExecutionMode</a> annotation of the <a href="07-Action-Methods">ActionMethod</a>. </p>
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceTabs_PropertyPanels">Property Panels</h3> 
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
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceTabs_CustomizedTabs">Customized tabs</h3> 
 <p> The <a href="06-The-UserInterface-Layer#table-tab">TableTab</a> and <a href="06-The-UserInterface-Layer#form-tab">FormTab</a> are normally used to select a <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> and view or manipulate it. You can create your own <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a> and configure it to be used in your <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication</a> if you need a different representation of the <a href="02-The-Domain-Layer#domain-objects">DomainObject</a>s. Typical examples are: </p> 
 <ul> 
  <li>A <a href="https://en.wikipedia.org/wiki/Blog">Blog</a> where a list of Comments (<a href="02-The-Domain-Layer#domain-objects">DomainObject</a>s) are displayed in a alternative manner (See <a href="https://phraseapp.com/blog/posts/10-must-read-blogs-for-software-developer/">this blog example</a>)</li> 
  <li>A map that represents information from a MapInformation (<a href="02-The-Domain-Layer#domain-objects">DomainObject</a> (See this <a href="https://www.google.com/maps/place/Amsterdam/@52.3545653,4.7585408,11z/data=!3m1!4b1!4m5!3m4!1s0x47c63fb5949a7755:0x6600fd4cb7c0af8d!8m2!3d52.3679843!4d4.9035614">this map example</a>)</li> 
  <p></p> 
 </ul>
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules">Graphical User Interface Design Rules</h2>
 <p><a id="Reference_ReflectGraphicalDesignRules"></a> </p>
 <p> Big software companies like <a href="https://en.wikipedia.org/wiki/Google">Google</a>, <a href="https://en.wikipedia.org/wiki/Microsoft">Micro$oft</a>, <a href="https://en.wikipedia.org/wiki/Apple_Inc.">Apple</a> and <a href="https://en.wikipedia.org/wiki/Facebook">Facebook</a> spend a lot of research and effort in maximizing <a href="https://en.wikipedia.org/wiki/Usability">usability</a> and the <a href="https://en.wikipedia.org/wiki/User_experience">user experience</a> for their <a href="https://en.wikipedia.org/wiki/User_interface_design">graphical user interface design</a>s. These companies all have a set rules that say something about <a href="https://en.wikipedia.org/wiki/Usability">usability</a>, <a href="https://en.wikipedia.org/wiki/Graphic_design">graphical design</a> and <a href="https://en.wikipedia.org/wiki/Typography">typography</a>. All these companies use a <a href="https://en.wikipedia.org/wiki/Flat_design">flat design</a> style. </p> 
 <p> <a href="01-The-Reflect-Framework">ReflectFramework</a> applications also uses a set of set of <a href="https://en.wikipedia.org/wiki/User_interface_design">graphical user interface design</a> rules in order to make them consistent across all <a href="09-Reflect-Application-Projects-(Getting-started)">ReflectApplicationProjects</a>. </p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_GooglesMaterialDesign">Google's Material Design</h3> 
 <p><a id="Reference_MaterialDesign"></a> </p>
 <p> <a href="https://material.io/design/">Google's Material Design</a> is beautiful, simple, well accepted, and well defined. <a href="01-The-Reflect-Framework">ReflectFramework</a> applications follow the <a href="https://material.io/design/">Google's Material Design</a> as much as possible. For more information see <a href="https://material.io/design/">https://material.io/design/</a> </p> 
 <p></p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_ResponsiveDesign">Responsive Design</h3> 
 <p><a id="Reference_ReflectResponsiveDesign"></a> </p>
 <p> <a href="01-The-Reflect-Framework">ReflectFramework</a> applications have a <a href="https://en.wikipedia.org/wiki/Responsive_web_design">responsive design</a>: a graphical user interface that optimizes its layout and its <a href="https://en.wikipedia.org/wiki/List_of_graphical_user_interface_elements">components</a>, for a variety of devices and screen sizes, in order to maximize <a href="https://en.wikipedia.org/wiki/Usability">usability</a> and <a href="https://en.wikipedia.org/wiki/User_experience">user experience</a>. </p> 
 <p> The size of the <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication</a> could normal be anywhere between a small smart phone in portrait orientation until a desktop monitor in landscape orientation. </p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_DifferentDisplayWidths">Different display widths</h3> The layout and components vary depending on the 
 <a>ReflectDisplayWidth</a>: 
 <ul> 
  <li><a>ReflectDisplayWidth.SMALL</a>:</li> 
  <ul> 
   <li>The application title in the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> is only visible when the <a>MainMenu</a> is displayed (overlapping the tab headers because there is no space to show both of them at the same time).</li> 
   <li>The <a href="07-Action-Methods">ActionMethod</a>s of the active <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a> are displayed as OverflowMenu after clicking the Overflow icon on the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> (because there is no space to show the <a href="07-Action-Methods">ActionMethod</a>s in the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a>).</li> 
   <li>The <a>MainMenu</a> is displayed as a <a href="https://material.io/design/components/navigation-drawer.html">navigation drawer</a> (overlapping the content area (tab panels) because there is no space to show both of them at the same time).</li> 
   <li><a>Grid</a>s only have one column that show the <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> <a href="08-Object-behavior#title">TitleModel</a> because there is no space to show more columns</li> 
   <li><a href="06-The-UserInterface-Layer#form-tab">FormTab</a>s show all <a href="06-The-UserInterface-Layer#property-panels">PropertyPanel</a>'s underneath each other</li> 
  </ul> 
  <li><a>ReflectDisplayWidth.MEDIUM</a>:</li> 
  <ul> 
   <li>The application title in the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> is only visible when the <a>MainMenu</a> is displayed (overlapping the tab headers because there is no space to show both of them at the same time).</li> 
   <li>The <a href="07-Action-Methods">ActionMethod</a>s of the active <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a> are displayed as OverflowMenu after clicking the OverflowMenu icon on the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> (because there is no space to show the <a href="07-Action-Methods">ActionMethod</a>s in the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a>).</li> 
   <li>The <a>MainMenu</a> is displayed as a <a href="https://material.io/design/components/navigation-drawer.html">navigation drawer</a> (overlapping the content area (tab panels) because there is no space to show both of them at the same time).</li> 
   <li><a>Grid</a>s only can have a few columns, depending on the available width</li> 
   <li><a href="06-The-UserInterface-Layer#form-tab">FormTab</a>s could have more <a href="06-The-UserInterface-Layer#property-panels">PropertyPanel</a>'s next to each other, depending on the available width.</li> 
  </ul> 
  <li><a>ReflectDisplayWidth.LARGE</a>:</li> 
  <ul> 
   <li>The application title is visible in the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> when the <a>MainMenu</a> is displayed.</li> 
   <li>The <a href="07-Action-Methods">ActionMethod</a>s of the active <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a> are displayed on the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> or in a OverflowMenu after clicking the OverflowMenu icon on the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> (if there is no space to show all the <a href="07-Action-Methods">ActionMethod</a>s in the <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a>).</li> 
   <li>The <a>MainMenu</a> is displayed on the left when it is not hidden (shifting the content area (tab panels) to the right so that both are visible)</li> 
   <li><a>Grid</a>s only can have multiple columns, depending on the available width</li> 
   <li><a href="06-The-UserInterface-Layer#form-tab">FormTab</a>s could have more <a href="06-The-UserInterface-Layer#property-panels">PropertyPanel</a>'s next to each other, depending on the available width</li> 
  </ul> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_DifferentDisplayHeights">Different display heights</h3> The layout and components vary depending on the 
 <a>ReflectDisplayHeight</a>: 
 <ul> 
  <li><a>ReflectDisplayHeight.SMALL</a>:</li> 
  <ul> 
   <li>The <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> can scroll out of sight to make more space for the <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a>s</li> 
  </ul> 
  <li><a>ReflectDisplayHeight.MEDIUM</a>:</li> 
  <ul> 
   <li>The <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> is always visible on top</li> 
  </ul> 
  <li><a>ReflectDisplayHeight.LARGE</a>:</li> 
  <ul> 
   <li>The <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> is always visible on top and may have more height</li> 
   <li>The <a href="07-Action-Methods">ActionMethod</a>s of the active <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a> can either be displayed on the higher <a href="06-The-UserInterface-Layer#graphical-user-interface-application-bar">ApplicationBar</a> or on a ToolBar on the top of the <a href="06-The-UserInterface-Layer#graphical-user-interface-tabs">Tab</a></li> 
  </ul> 
 </ul> 
 <p></p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_Colors">Colors</h3> 
 <p><a id="Reference_ReflectColors"></a> <a href="01-The-Reflect-Framework">ReflectFramework</a> applications with a graphical user interface use 3 main colors: </p>
 <ul> 
  <li>PrimaryBackgroundColor: A color that is prominent visible, e.g.: the background color of the application tool bar</li> 
  <li>AccentBackGroundColor: A color that is used for thinks that need attention (i.e. important buttons or controls that have focus)</li> 
  <li>ContentBackgroundColor: A color used for the background of the content. This color should preferably either be very light (e.g. White) or very dark (e.g.Black)</li> 
 </ul> 
 <p> <a href="https://material.io/design/">Google's Material Design</a> recommends to use colors from color palettes that they recommend. See <a href="https://material.io/design/color/the-color-system.html#color-usage-palettes">Google's Material Design Palettes</a> for more information. </p> 
 <p> Each color can be derived into a <a href="06-The-UserInterface-Layer#colors">ReflectColorSet</a>. </p>
 <p><a id="Reference_ReflectColorSet"></a> A <a href="06-The-UserInterface-Layer#colors">ReflectColorSet</a> is a group of background and foreground colors, based on a given background color and a predefined set of rules. </p> 
 <p></p> 
 <p> You can override the default colors by extending the <a href="06-The-UserInterface-Layer#graphical-user-interface-controller">GraphicalUserinterfaceController</a> and overriding the <a href="06-The-UserInterface-Layer#graphical-user-interface-controller">GraphicalUserinterfaceController.getColors()</a> method. You then must return this <a href="06-The-UserInterface-Layer#graphical-user-interface-controller">GraphicalUserinterfaceController</a> by overriding the <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication.getUserInterfaceControllerClass()</a> </p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>