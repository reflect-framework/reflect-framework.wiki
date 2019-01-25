<div id="content">
 <h1 id="TheUserInterfaceLayer">The UserInterface Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_userinterfacelayer.java"></a> The <a href="ReferenceName_theuserinterfacelayer">UserInterfaceLayer</a> is also know as presentation layer (although I think that 'presentation layer' is a poor name, because it is responsible for so much more). The <a href="ReferenceName_theuserinterfacelayer">UserInterfaceLayer</a> contains the <a href="ReferenceName_theuserinterfacelayer_userinterfacecontroller">UserInterfaceController</a>. </p>
 <p> The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_userinterfacecontainer.java">UserInterfaceContainer</a> is an <a href="ReferenceName_thereflectframework_dependencyinjectioncontainer">DependencyInjectionContainer</a> that represents the <a href="ReferenceName_theuserinterfacelayer">UserInterfaceLayer</a> and holds and manages the <a href="ReferenceName_theuserinterfacelayer_userinterfacecontroller">UserInterfaceController</a>. </p> 
 <p> Note that this layer is the top layer, which means it may know all the objects in the lower layers but not visa versa! See <a href="ReferenceName_thereflectframework_architectureofanreflectapplication">ReflectArchitecture</a> </p> 
 <p> The <a href="ReferenceName_thereflectframework">ReflectFramework</a> has multiple user interface implementations. See the <a href="ReferenceName_reflectapplicationprojectsgettingstarted">ReflectApplicationProjects</a> section to learn what types of user interfaces are available, or download all the sources of the <a href="ReferenceName_thereflectframework">ReflectFramework</a> projects and see the class hierarchy of the <a href="ReferenceName_theuserinterfacelayer_userinterfacecontroller">UserInterfaceController</a> class to find all the different user interface implementations. </p> 
 <h2 id="TheUserInterfaceLayer_UserInterfaceController">User Interface Controller</h2> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_userinterfacecontroller.java"></a> </p> 
 <p> The <a href="ReferenceName_theuserinterfacelayer_userinterfacecontroller">UserInterfaceController</a> is responsible for showing information to the user (or other systems) and processing the information from the user using the objects in the lower layers (see <a href="ReferenceName_thereflectframework_architectureofanreflectapplication">ReflectArchitecture</a>). </p> 
 <p> The <a href="ReferenceName_theuserinterfacelayer_userinterfacecontroller">UserInterfaceController</a> provides a basic interface for handling communication with other systems (e.g. a <a href="https://simple.wikipedia.org/wiki/SOAP_(protocol)">SOAP</a> or <a href="https://en.wikipedia.org/wiki/Representational_state_transfer">RESTFULL interface</a>) or with a person or other system via a <a href="https://en.wikipedia.org/wiki/Command-line_interface">command line interface</a>. </p> 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceController">Graphical User Interface Controller</h2> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_graphicaluserinterfacecontroller.java"></a> </p> 
 <p> The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacecontroller">GraphicalUserinterfaceController</a> extends the <a href="ReferenceName_theuserinterfacelayer_userinterfacecontroller">UserInterfaceController</a> and adds functionality needed for a <a href="https://en.wikipedia.org/wiki/Graphical_user_interface">Graphical User Interface</a>. The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacecontroller">GraphicalUserinterfaceController</a> creates and manipulates a <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainwindow">MainWindow</a> for a person to interact with. </p> 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceMainWindow">Graphical User Interface Main Window</h2> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_mainwindow_mainwindow.java"></a> TODO PICTURE MAIN WINDOW </p> 
 <p> The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainwindow">MainWindow</a> contains all the <a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_reflectguicomponent.java">ReflectGuiComponent</a>s needed for a <a href="ReferenceName_thereflectframework_thereflectapplication">ReflectApplication</a>: </p> 
 <ul> 
  <li><a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a></li> 
  <li><a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a></li> 
  <li><a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacetabs">Tab</a>s</li> 
 </ul> 
 <p></p> 
 <p> </p> 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceApplicationBar">Graphical User Interface Application Bar</h2> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_applicationbar_applicationbar.java"></a> TODO PICTURE <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> </p> 
 <p> A <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> is a <a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_reflectguicomponent.java">ReflectGuiComponent</a>. It is located at the top over the whole width of the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainwindow">MainWindow</a>. It provides content and actions related to the current screen. It’s used for branding, screen titles, navigation, and actions. </p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceApplicationBar_Principles">Principles</h3> 
 <ul> 
  <li>Persistent: Top app bars appear at the top of each screen in an app, and can disappear upon scroll when the <a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectdisplayheight.java">ReflectDisplayHeight.SMALL</a>.</li> 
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
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_mainmenu_mainmenu.java"></a> TODO PICTURE MAIN MENU </p> 
 <p> The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a> is displayed on a panel on the left hand side of the user interface. Sometimes this panel is hidden but it can always be made visible again using the menu icon on the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a>. The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a> provides the user access to the <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestdomainobject.java">DomainObject</a>s so that the user can work on them. The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a> contains all <a href="ReferenceName_actionmethods">ActionMethod</a>s of <a href="ReferenceName_theservicelayer_serviceobjects">ServiceObject</a>s that either have no method parameter or have an <a href="ReferenceName_objectbehavior_parameterrandomgenerator_parameterfactoryannotation">ParameterFactory</a>. </p> 
 <p> <a href="ReferenceName_actionmethods">ActionMethod</a>s of <a href="ReferenceName_theservicelayer_serviceobjects">ServiceObject</a>s that take a <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestdomainobject.java">DomainObject</a> as a parameter and have no <a href="ReferenceName_objectbehavior_parameterrandomgenerator_parameterfactoryannotation">ParameterFactory</a> are displayed in <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_formmenu.java">FormMenu</a>s and propertyMenus. </p> Each 
 <a href="ReferenceName_theservicelayer_serviceobjects">ServiceObject</a> is always displayed as a sub menu 
 <p></p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceTabs">Graphical User Interface Tabs</h2> 
 <p> <a id="ReferenceName_reflect_reflect-for-swing_src_main_java_nth_reflect_fw_ui_swing_tab_tab.java"></a> Specific implementation for <a href="ReferenceName_nth.reflect.fw.gui.component.tab.Tab">nth.reflect.fw.gui.component.tab.Tab</a> for Swing </p> 
 <h2 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules">Graphical User Interface Design Rules</h2> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectgraphicaldesignrules.java"></a> </p> 
 <p> Big software companies like <a href="https://en.wikipedia.org/wiki/Google">Google</a>, <a href="https://en.wikipedia.org/wiki/Microsoft">Micro$oft</a>, <a href="https://en.wikipedia.org/wiki/Apple_Inc.">Apple</a> and <a href="https://en.wikipedia.org/wiki/Facebook">Facebook</a> spend a lot of research and effort in maximizing <a href="https://en.wikipedia.org/wiki/Usability">usability</a> and the <a href="https://en.wikipedia.org/wiki/User_experience">user experience</a> for their <a href="https://en.wikipedia.org/wiki/User_interface_design">graphical user interface design</a>s. These companies all have a set rules that say something about <a href="https://en.wikipedia.org/wiki/Usability">usability</a>, <a href="https://en.wikipedia.org/wiki/Graphic_design">graphical design</a> and <a href="https://en.wikipedia.org/wiki/Typography">typography</a>. All these companies use a <a href="https://en.wikipedia.org/wiki/Flat_design">flat design</a> style. </p> 
 <p> <a href="ReferenceName_thereflectframework">ReflectFramework</a> applications also uses a set of set of <a href="https://en.wikipedia.org/wiki/User_interface_design">graphical user interface design</a> rules in order to make them consistent across all <a href="ReferenceName_reflectapplicationprojectsgettingstarted">ReflectApplicationProjects</a>. </p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_GooglesMaterialDesign">Google's Material Design</h3> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_materialdesign.java"></a> </p> 
 <p> <a href="https://material.io/design/">Google's Material Design</a> is beautiful, simple, well accepted, and well defined. <a href="ReferenceName_thereflectframework">ReflectFramework</a> applications follow the <a href="https://material.io/design/">Google's Material Design</a> as much as possible. For more information see <a href="https://material.io/design/">https://material.io/design/</a> </p> 
 <p></p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_ResponsiveDesign">Responsive Design</h3> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectresponsivedesign.java"></a> </p> 
 <p> <a href="ReferenceName_thereflectframework">ReflectFramework</a> applications have a <a href="https://en.wikipedia.org/wiki/Responsive_web_design">responsive design</a>: a graphical user interface that optimizes its layout and its <a href="https://en.wikipedia.org/wiki/List_of_graphical_user_interface_elements">components</a>, for a variety of devices and screen sizes, in order to maximize <a href="https://en.wikipedia.org/wiki/Usability">usability</a> and <a href="https://en.wikipedia.org/wiki/User_experience">user experience</a>. </p> 
 <p> The size of the <a href="ReferenceName_thereflectframework_thereflectapplication">ReflectApplication</a> could normal be anywhere between a small smart phone in portrait orientation until a desktop monitor in landscape orientation. </p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_DifferentDisplayWidths">Different display widths</h3> The layout and components vary depending on the 
 <a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectdisplaywidth.java">ReflectDisplayWidth</a>: 
 <ul> 
  <li><a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectdisplaywidth.java">ReflectDisplayWidth.SMALL</a>:</li> 
  <ul> 
   <li>The application title in the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> is only visible when the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a> is displayed (overlapping the tab headers because there is no space to show both of them at the same time).</li> 
   <li>The <a href="ReferenceName_actionmethods">ActionMethod</a>s of the active <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacetabs">Tab</a> are displayed as OverflowMenu after clicking the Overflow icon on the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> (because there is no space to show the <a href="ReferenceName_actionmethods">ActionMethod</a>s in the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a>).</li> 
   <li>The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a> is displayed as a <a href="https://material.io/design/components/navigation-drawer.html">navigation drawer</a> (overlapping the content area (tab panels) because there is no space to show both of them at the same time).</li> 
   <li><a href="ReferenceName_reflect_reflect-for-swing_src_main_java_nth_reflect_fw_ui_swing_properygrid_propertygrid.java">Grid</a>s only have one column that show the <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestdomainobject.java">DomainObject</a> <a href="ReferenceName_objectbehavior_title">TitleModel</a> because there is no space to show more columns</li> 
   <li><a href="ReferenceName_reflect_reflect-for-swing_src_main_java_nth_reflect_fw_ui_swing_tab_form_formtab.java">FormTab</a>s show all <a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_tab_form_propertypanel_propertypanel.java">PropertyPanel</a>'s underneath each other</li> 
  </ul> 
  <li><a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectdisplaywidth.java">ReflectDisplayWidth.MEDIUM</a>:</li> 
  <ul> 
   <li>The application title in the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> is only visible when the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a> is displayed (overlapping the tab headers because there is no space to show both of them at the same time).</li> 
   <li>The <a href="ReferenceName_actionmethods">ActionMethod</a>s of the active <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacetabs">Tab</a> are displayed as OverflowMenu after clicking the OverflowMenu icon on the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> (because there is no space to show the <a href="ReferenceName_actionmethods">ActionMethod</a>s in the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a>).</li> 
   <li>The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a> is displayed as a <a href="https://material.io/design/components/navigation-drawer.html">navigation drawer</a> (overlapping the content area (tab panels) because there is no space to show both of them at the same time).</li> 
   <li><a href="ReferenceName_reflect_reflect-for-swing_src_main_java_nth_reflect_fw_ui_swing_properygrid_propertygrid.java">Grid</a>s only can have a few columns, depending on the available width</li> 
   <li><a href="ReferenceName_reflect_reflect-for-swing_src_main_java_nth_reflect_fw_ui_swing_tab_form_formtab.java">FormTab</a>s could have more <a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_tab_form_propertypanel_propertypanel.java">PropertyPanel</a>'s next to each other, depending on the available width.</li> 
  </ul> 
  <li><a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectdisplaywidth.java">ReflectDisplayWidth.LARGE</a>:</li> 
  <ul> 
   <li>The application title is visible in the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> when the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a> is displayed.</li> 
   <li>The <a href="ReferenceName_actionmethods">ActionMethod</a>s of the active <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacetabs">Tab</a> are displayed on the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> or in a OverflowMenu after clicking the OverflowMenu icon on the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> (if there is no space to show all the <a href="ReferenceName_actionmethods">ActionMethod</a>s in the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a>).</li> 
   <li>The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacemainmenu">MainMenu</a> is displayed on the left when it is not hidden (shifting the content area (tab panels) to the right so that both are visible)</li> 
   <li><a href="ReferenceName_reflect_reflect-for-swing_src_main_java_nth_reflect_fw_ui_swing_properygrid_propertygrid.java">Grid</a>s only can have multiple columns, depending on the available width</li> 
   <li><a href="ReferenceName_reflect_reflect-for-swing_src_main_java_nth_reflect_fw_ui_swing_tab_form_formtab.java">FormTab</a>s could have more <a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_tab_form_propertypanel_propertypanel.java">PropertyPanel</a>'s next to each other, depending on the available width</li> 
  </ul> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_DifferentDisplayHeights">Different display heights</h3> The layout and components vary depending on the 
 <a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectdisplayheight.java">ReflectDisplayHeight</a>: 
 <ul> 
  <li><a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectdisplayheight.java">ReflectDisplayHeight.SMALL</a>:</li> 
  <ul> 
   <li>The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> can scroll out of sight to make more space for the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacetabs">Tab</a>s</li> 
  </ul> 
  <li><a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectdisplayheight.java">ReflectDisplayHeight.MEDIUM</a>:</li> 
  <ul> 
   <li>The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> is always visible on top</li> 
  </ul> 
  <li><a href="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectdisplayheight.java">ReflectDisplayHeight.LARGE</a>:</li> 
  <ul> 
   <li>The <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> is always visible on top and may have more height</li> 
   <li>The <a href="ReferenceName_actionmethods">ActionMethod</a>s of the active <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacetabs">Tab</a> can either be displayed on the higher <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfaceapplicationbar">ApplicationBar</a> or on a ToolBar on the top of the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacetabs">Tab</a></li> 
  </ul> 
 </ul> 
 <p></p> 
 <h3 id="TheUserInterfaceLayer_GraphicalUserInterfaceDesignRules_Colors">Colors</h3> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectcolors.java"></a> <a href="ReferenceName_thereflectframework">ReflectFramework</a> applications with a graphical user interface use 3 main colors: </p> 
 <ul> 
  <li>PrimaryBackgroundColor: A color that is prominent visible, e.g.: the background color of the application tool bar</li> 
  <li>AccentBackGroundColor: A color that is used for thinks that need attention (i.e. important buttons or controls that have focus)</li> 
  <li>ContentBackgroundColor: A color used for the background of the content. This color should preferably either be very light (e.g. White) or very dark (e.g.Black)</li> 
 </ul> 
 <p> <a href="https://material.io/design/">Google's Material Design</a> recommends to use colors from color palettes that they recommend. See <a href="https://material.io/design/color/the-color-system.html#color-usage-palettes">Google's Material Design Palettes</a> for more information. </p> 
 <p> Each color can be derived into a <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacedesignrules_colors">ReflectColorSet</a>. </p> 
 <p> <a id="ReferenceName_reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_style_reflectcolorset.java"></a> A <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacedesignrules_colors">ReflectColorSet</a> is a group of background and foreground colors, based on a given background color and a predefined set of rules. </p> 
 <p></p> 
 <p> You can override the default colors by extending the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacecontroller">GraphicalUserinterfaceController</a> and overriding the <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacecontroller">GraphicalUserinterfaceController.getColors()</a> method. You then must return this <a href="ReferenceName_theuserinterfacelayer_graphicaluserinterfacecontroller">GraphicalUserinterfaceController</a> by overriding the <a href="ReferenceName_thereflectframework_thereflectapplication">ReflectApplication.getUserInterfaceControllerClass()</a> </p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>