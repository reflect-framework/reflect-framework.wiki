<div id="content">
 <h1 id="TheUserInterfaceLayer">The UserInterface Layer</h1> 
 <p><a id="Reference_UserInterfaceLayer"></a> The <a href="06-The-UserInterface-Layer">UserInterfaceLayer</a> is also know as presentation layer (although I think that 'presentation layer' is a poor name, because it is responsible for so much more). The <a href="06-The-UserInterface-Layer">UserInterfaceLayer</a> contains the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a>, which is responsible for showing information to the user and processing the information from the user using the objects in the lower layers (see <a href="01-The-Introspect-Framework#TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">IntrospectArchitecture</a>). </p>
 <p> The <a>UserInterfaceContainer</a> is an <a href="01-The-Introspect-Framework#TheIntrospectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a> that represents the <a href="06-The-UserInterface-Layer">UserInterfaceLayer</a> and holds and manages the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a>. </p> Note that this layer is the top layer, which means it may know all the objects in the lower layers but not visa versa! See 
 <a href="01-The-Introspect-Framework#TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">IntrospectArchitecture</a> 
 <h2 id="TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</h2> 
 <p><a id="Reference_UserInterfaceController"></a> </p>
 <p> The <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> is responsible for showing information to the user and processing the information from the user using the objects in the lower layers (see <a href="01-The-Introspect-Framework#TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">IntrospectArchitecture</a>). </p> 
 <p> See the <a href="09-Introspect-Application-Projects">IntrospectApplicationProjects</a> section to learn what types of user interfaces are available, or download all the sources of the <a href="01-The-Introspect-Framework">IntrospectFramework</a> projects and see the class hierarchy of the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> class to find all the different user interface implementations. </p> TODO make reference to IntrospectProjectsDemosAndDownloads and move the sub parts to the javadoc IntrospectApplication inplementations, containting a description of the type of application, How to download a demo, How to create a new project 
 <p> An user interface could be any type of user interface, in example: </p> 
 <h3 id="TheUserInterfaceLayer_UserInterfaceController_CommandLineInterface"> Command line interface</h3> 
 <ul> 
  <li><a href="http://en.wikipedia.org/wiki/Command-line_interface">Command line interface</a> is a text-based user interface where the user (or client) issues commands in the form of successive lines of text (command lines).</li> 
  <li>The user can be a person or another computer application (using a shell). </li> 
  <li>See <a>IntrospectApplicationForCommandLine</a>.</li> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_UserInterfaceController_DesktopInterface">Desktop interface</h3> 
 <ul> 
  <li>A desktop interface is a <a href="http://en.wikipedia.org/wiki/Graphical_user_interface"> graphical user interface</a> for a computer with an <a href="https://en.wikipedia.org/wiki/Desktop_environment">desktop environment</a></li> 
  <li>The user is likely to be a person</li> 
  <li>Introspect has an desktop implementation based on <a href="">Swing</a>. See <a>IntrospectApplicationForSwing</a></li> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_UserInterfaceController_MobileInterface">Mobile interface</h3> 
 <ul> 
  <li> A mobile interface is a <a href="http://en.wikipedia.org/wiki/Graphical_user_interface"> graphical user interface</a> for mobile devices such as smart phones and tablets.</li> 
  <li>The user is likely to be a person</li> 
  <li>Introspect will have a mobile implementation using Android. See <a>IntrospectApplicationForAndroid</a></li> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_UserInterfaceController_WebInterface">Web interface</h3> 
 <ul> 
  <li> A <a href="https://en.wikipedia.org/wiki/Web_application">web application</a> is a <a href="http://en.wikipedia.org/wiki/Graphical_user_interface">graphical user interface</a> for <a href="https://en.wikipedia.org/wiki/Web_browser">web browsers</a></li> 
  <li>The user is likely to be a person</li> 
  <li> Introspect will have a mobile implementation using Vaadin. See <a>IntrospectApplicationForVaadin</a></li> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_UserInterfaceController_SOAPInterface">SOAP interface</h3> 
 <ul> 
  <li>The SOAP interface is a <a href="https://en.wikipedia.org/wiki/Web_service">web service</a> that allows other computer applications to interact via the <a href="http://en.wikipedia.org/wiki/SOAP">Simple Object Access Protocol (SOAP)</a></li> 
  <li>The user is likely to be another computer application</li> 
  <li>Introspect might have a SOAP implementation in the future</li> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_UserInterfaceController_RESTfullXMLInterface">RESTfull XML interface</h3> 
 <ul> 
  <li>The RESTfull XML interface is a <a href="https://en.wikipedia.org/wiki/Web_service">web service</a> that allows other computer applications to interact using <a href="http://en.wikipedia.org/wiki/Representational_state_transfer">Representational State Transfer (RESTfull)</a> with <a href="https://en.wikipedia.org/wiki/XML">XML</a></li> 
  <li>The user is likely to be another computer application</li> 
  <li>Introspect might have a RESTfull XML implementation in the future</li> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_UserInterfaceController_RESTfullJSONInterface">RESTfull JSON interface</h3> 
 <ul> 
  <li>The RESTfull SJON interface is a <a href="https://en.wikipedia.org/wiki/Web_service">web service</a> that allows other computer applications to interact using <a href="http://en.wikipedia.org/wiki/Representational_state_transfer">Representational State Transfer (RESTfull)</a> with <a href="https://en.wikipedia.org/wiki/JSON">JSON</a></li> 
  <li>The user is likely to be another computer application</li> 
  <li>Introspect might have a RESTfull XML implementation in the future</li> 
 </ul> 
 <h3 id="TheUserInterfaceLayer_UserInterfaceController_JUnitInterface">JUnit interface</h3> 
 <ul> 
  <li>The JUnit interface is an interface to test objects in the lower layers (see <a href="01-The-Introspect-Framework#TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">IntrospectArchitecture</a>), using the <a href="https://en.wikipedia.org/wiki/JUnit">JUnit test framework</a></li> 
  <li>The user is the JUnit test framework</li> 
  <li>See <a>IntrospectApplicationForJUnit</a>.</li> 
 </ul> 
 <p></p> 
 <p></p> 
</div>