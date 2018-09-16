<div id="content">
 <h1 id="GraphicalDesignRules">Graphical Design Rules</h1> 
 <p><a id="Reference_ReflectGraphicalDesignRules"></a> </p>
 <p> Big software companies like <a href="https://en.wikipedia.org/wiki/Google">Google</a>, <a href="https://en.wikipedia.org/wiki/Microsoft">Micro$oft</a>, <a href="https://en.wikipedia.org/wiki/Apple_Inc.">Apple</a> and <a href="https://en.wikipedia.org/wiki/Facebook">Facebook</a> spend a lot of research and effort in maximizing <a href="https://en.wikipedia.org/wiki/Usability">usability</a> and the <a href="https://en.wikipedia.org/wiki/User_experience">user experience</a> for their <a href="https://en.wikipedia.org/wiki/User_interface_design">graphical user interface design</a>s. These companies all have a set rules that say something about <a href="https://en.wikipedia.org/wiki/Usability">usability</a>, <a href="https://en.wikipedia.org/wiki/Graphic_design">graphical design</a> and <a href="https://en.wikipedia.org/wiki/Typography">typography</a>. All these companies use a <a href="https://en.wikipedia.org/wiki/Flat_design">flat design</a> style. </p> 
 <p> <a href="01-The-Reflect-Framework">ReflectFramework</a> applications also uses a set of set of <a href="https://en.wikipedia.org/wiki/User_interface_design">graphical user interface design</a> rules in order to make them consistent across all <a href="10-Reflect-Application-Projects-(Getting-started)">ReflectApplicationProjects</a>. </p> 
 <h2 id="GraphicalDesignRules_GooglesMaterialDesign">Google's Material Design</h2> 
 <p><a id="Reference_MaterialDesign"></a> </p>
 <p> <a href="https://material.io/design/">Google's Material Design</a> is beautiful, simple, well accepted, and well defined. <a href="01-The-Reflect-Framework">ReflectFramework</a> applications follow the <a href="https://material.io/design/">Google's Material Design</a> as much as possible. For more information see <a href="https://material.io/design/">https://material.io/design/</a> </p> 
 <p></p> 
 <h2 id="GraphicalDesignRules_ResponsiveDesign">Responsive Design</h2> 
 <p><a id="Reference_ReflectResponsiveDesign"></a> </p>
 <p> <a href="01-The-Reflect-Framework">ReflectFramework</a> applications have a <a href="https://en.wikipedia.org/wiki/Responsive_web_design">responsive design</a>: a graphical user interface that optimizes its layout and its <a href="https://en.wikipedia.org/wiki/List_of_graphical_user_interface_elements">components</a>, for a variety of devices and screen sizes, in order to maximize <a href="https://en.wikipedia.org/wiki/Usability">usability</a> and <a href="https://en.wikipedia.org/wiki/User_experience">user experience</a>. </p> 
 <p> The size of the <a href="01-The-Reflect-Framework#the-reflect-application">ReflectApplication</a> could normal be anywhere between a small smart phone in portrait orientation until a desktop monitor in landscape orientation. </p> 
 <h3 id="GraphicalDesignRules_ResponsiveDesign_DifferentDisplayWidths">Different display widths</h3> The layout and components vary depending on the 
 <a>ReflectDisplayWidth</a>: 
 <ul> 
  <li>The ApplicationBar</li> 
  <ul> 
   <li><a>ReflectDisplayWidth.SMALL</a>:</li> 
   <ul> 
    <li>The application name is only visible when the <a href="07-Action-Methods#main-menu">MainMenu</a> is displayed (overlapping the tab headers because there is no space to show both of them at the same time).</li> 
    <li>The <a href="07-Action-Methods">ActionMethod</a>s of the active <a>View</a> are displayed as ContextMenu after clicking the ContextMenu icon on the ApplicationBar (because there is no space to show the <a href="07-Action-Methods">ActionMethod</a>s in the ApplicationBar).</li> 
    <li>The <a href="07-Action-Methods#main-menu">MainMenu</a> is displayed as a <a href="https://material.io/design/components/navigation-drawer.html">navigation drawer</a> (overlapping the content area (tab panels) because there is no space to show both of them at the same time).</li> 
    <li>Tables only have one column that show the <a href="02-The-Domain-Layer#domain-objects">DomainObject</a> <a href="08-Object-behavior#title">TitleModel</a> because there is no space to show more columns</li> 
    <li><a>FormView</a>s show all <a>PropertyPanel</a>'s underneath each other</li> 
   </ul> 
   <li><a>ReflectDisplayWidth.MEDIUM</a>:</li> 
   <ul> 
    <li>The application name is only visible when the <a href="07-Action-Methods#main-menu">MainMenu</a> is displayed (overlapping the tab headers because there is no space to show both of them at the same time).</li> 
    <li>The <a href="07-Action-Methods">ActionMethod</a>s of the active <a>View</a> are displayed as ContextMenu after clicking the ContextMenu icon on the ApplicationBar (because there is no space to show the <a href="07-Action-Methods">ActionMethod</a>s in the ApplicationBar).</li> 
    <li>The <a href="07-Action-Methods#main-menu">MainMenu</a> is displayed as a <a href="https://material.io/design/components/navigation-drawer.html">navigation drawer</a> (overlapping the content area (tab panels) because there is no space to show both of them at the same time).</li> 
    <li>Tables only can have a few columns</li> 
    <li><a>FormView</a>s could have more <a>PropertyPanel</a>'s next to each other</li> 
   </ul> 
  </ul> 
  <li><a>ReflectDisplayWidth.LARGE</a>:</li> 
  <ul> 
   <li>The application name is visible when the <a href="07-Action-Methods#main-menu">MainMenu</a> is displayed.</li> 
   <li>The <a href="07-Action-Methods">ActionMethod</a>s of the active <a>View</a> are displayed on the application bar or in a ContextMenu after clicking the ContextMenu icon on the ApplicationBar (if there is no space to show all the <a href="07-Action-Methods">ActionMethod</a>s in the ApplicationBar).</li> 
   <li>The <a href="07-Action-Methods#main-menu">MainMenu</a> is displayed on the left when it is not hidden (shifting the content area (tab panels) to the right so that both are visible)</li> 
   <li>Tables only can have multiple columns</li> 
   <li><a>FormView</a>s could have more <a>PropertyPanel</a>'s next to each other</li> 
  </ul> 
  <h3 id="GraphicalDesignRules_ResponsiveDesign_DifferentDisplayHeights">Different display heights</h3> The layout and components vary depending on the 
  <a>ReflectDisplayHeight</a>: 
  <ul> 
   <li>The ApplicationBar</li> 
   <ul> 
    <li><a>ReflectDisplayHeight.SMALL</a>:</li> 
    <ul> 
     <li>The ApplicationBar can scroll out of sight to make more space for the <a>View</a>s</li> 
    </ul> 
    <li><a>ReflectDisplayHeight.MEDIUM</a>:</li> 
    <ul> 
     <li>The ApplicationBar is always visible on top</li> 
    </ul> 
    <li><a>ReflectDisplayHeight.LARGE</a>:</li> 
    <ul> 
     <li>The ApplicationBar is always visible on top and may have more height</li> 
     <li>The <a href="07-Action-Methods">ActionMethod</a>s of the active <a>View</a> can either be displayed on the higher ApplicationBar or on a ToolBar on the top of the View.</li> 
    </ul> 
   </ul> 
  </ul> 
 </ul>
 <p></p> 
 <h2 id="GraphicalDesignRules_Colors">Colors</h2> 
 <p><a id="Reference_ReflectColors"></a> <a href="01-The-Reflect-Framework">ReflectFramework</a> applications with a graphical user interface use 3 main colors: </p>
 <ul> 
  <li>PrimaryBackgroundColor: A color that is prominent visible, e.g.: the background color of the application tool bar</li> 
  <li>AccentBackGroundColor: A color that is used for thinks that need attention (i.e. important buttons or controls that have focus</li> 
  <li>ContentBackgroundColor: A color used for the background of the content. This color should preferably either be very light (e.g. White) or very dark (e.g.Black)</li> 
 </ul> 
 <p> <a href="https://material.io/design/">Google's Material Design</a> recommends to use colors from color palettes that they recommend. See <a href="https://material.io/design/color/the-color-system.html#color-usage-palettes">Google's Material Design Palettes</a> for more information. </p> 
 <p> Each color can be derived into a <a href="09-Graphical-Design-Rules#colors">ReflectColorSet</a>. </p>
 <p><a id="Reference_ReflectColorSet"></a> A <a href="09-Graphical-Design-Rules#colors">ReflectColorSet</a> is a group of background and foreground colors, based on a given background color and a predefined set of rules. </p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>