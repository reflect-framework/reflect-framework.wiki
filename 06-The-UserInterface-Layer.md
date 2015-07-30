<A name="The UserInterface Layer"><H1>The UserInterface Layer</H1></A>
 

 
 The <A href="06-The-UserInterface-Layer">UserInterfaceLayer</A> is also know as presentation layer (although I
 think that 'presentation layer' is a poor name, because it is responsible for
 so much more). The <A href="06-The-UserInterface-Layer">UserInterfaceLayer</A> contains the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A>, which is responsible for showing information to the user and processing the information from the user using the objects in the lower layers (see <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>).
 <P>
 The <A>UserInterfaceContainer</A> is an <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A> that
 represents the <A href="06-The-UserInterface-Layer">UserInterfaceLayer</A> and holds and manages the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A>.
 </P>

 Note that this layer is the top layer, which means it may know all the
 objects in the lower layers but not visa versa! See
 <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>
 
 <A name="UserInterfaceController"><H2>UserInterfaceController</H2></A> 

 <P>
 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> is responsible for showing information to
 the user and processing the information from the user using the objects in
 the lower layers (see <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>).
 </P>
 <P>
 An user interface could be any type of user interface, in example:
 </P>
 <H3>
 Command line interface</H3>
 <UL>
 <LI><A href="http://en.wikipedia.org/wiki/Command-line_interface">Command
 line interface</A> is a text-based user interface where the user (or
 client) issues commands in the form of successive lines of text (command
 lines).</LI>
 <LI>The user can be a person or another computer application (using a shell).</LI>
 <LI>See <A>IntrospectApplicationForCommandLine</A>.</LI>
 </UL>
 
 <H3>Desktop interface</H3>
 <UL>
 <LI>A desktop interface is a <A href="http://en.wikipedia.org/wiki/Graphical_user_interface"> graphical user
 interface</A> for a computer with an <A href="https://en.wikipedia.org/wiki/Desktop_environment">desktop
 environment</A></LI>
 <LI>The user is likely to be a person</LI>
 <LI>Introspect has an desktop implementation based on <A href="">Swing</A>. See <A>IntrospectApplicationForSwing</A></LI>
 </UL>
 
 <H3>Mobile interface</H3>
 <UL>
 <LI>
 A mobile interface is a <A href="http://en.wikipedia.org/wiki/Graphical_user_interface"> graphical user
 interface</A> for mobile devices such as smart phones and tablets.</LI>
 <LI>The user is likely to be a person</LI>
 <LI>Introspect will have a mobile implementation using Android. See
 <A>IntrospectApplicationForAndroid</A></LI>
 </UL>
 
 <H3>Web interface</H3>
 <UL>
 <LI>
 A <A href="https://en.wikipedia.org/wiki/Web_application">web application</A>
 is a <A href="http://en.wikipedia.org/wiki/Graphical_user_interface">graphical user
 interface</A> for <A href="https://en.wikipedia.org/wiki/Web_browser">web
 browsers</A></LI>
 <LI>The user is likely to be a person</LI>
 <LI>
 Introspect will have a mobile implementation using Vaadin. See
 <A>IntrospectApplicationForVaadin</A></LI>
 </UL>
 
 <H3>SOAP interface</H3>
 <UL>
 <LI>The SOAP interface is a <A href="https://en.wikipedia.org/wiki/Web_service">web service</A> that allows other computer
 applications to interact via the  <A href="http://en.wikipedia.org/wiki/SOAP">Simple Object Access Protocol (SOAP)</A></LI>
 <LI>The user is likely to be another computer application</LI>
 <LI>Introspect might have a SOAP implementation in the future</LI>
 </UL>
 
 <H3>RESTfull XML interface</H3>
 <UL>
 <LI>The RESTfull XML interface is a <A href="https://en.wikipedia.org/wiki/Web_service">web service</A> that allows other computer
 applications to interact using <A href="http://en.wikipedia.org/wiki/Representational_state_transfer">Representational State Transfer (RESTfull)</A>
 with <A href="https://en.wikipedia.org/wiki/XML">XML</A></LI>
 <LI>The user is likely to be another computer application</LI>
 <LI>Introspect might have a RESTfull XML implementation in the future</LI>
 </UL>
 
  <H3>RESTfull JSON interface</H3>
 <UL>
 <LI>The RESTfull SJON interface is a <A href="https://en.wikipedia.org/wiki/Web_service">web service</A> that allows other computer
 applications to interact using <A href="http://en.wikipedia.org/wiki/Representational_state_transfer">Representational State Transfer (RESTfull)</A>
 with <A href="https://en.wikipedia.org/wiki/JSON">JSON</A></LI>
 <LI>The user is likely to be another computer application</LI>
 <LI>Introspect might have a RESTfull XML implementation in the future</LI>
 </UL>
 
 <H3>JUnit interface</H3> 
 <UL>
 <LI>The JUnit interface is an interface to test objects in the lower layers (see <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>), using the <A href="https://en.wikipedia.org/wiki/JUnit">JUnit test framework</A></LI>
 <LI>The user is the JUnit test framework</LI>
 <LI>See <A>IntrospectApplicationForJUnit</A>.</LI>
 </UL>
  
 Please see the class hierarchy of the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> class to find all the different user interface
 implementations. See the <A href="09-Getting-Started">IntrospectGettingStarted</A> section with specific instructions for each type of <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A>
 
 

---
<A href="05-The-Provider-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="07-Action-Methods">Next&gt;</A>