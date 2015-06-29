<A name="The UserInterface Layer"><H1>The UserInterface Layer</H1></A>
 

 
 The <A href="06-The-UserInterface-Layer">UserInterfaceLayer</A> is also know as presentation layer (although I
 think that 'presentation layer' is a poor name, because it is responsible for
 so much more). The <A href="06-The-UserInterface-Layer">UserInterfaceLayer</A> contains the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A>, which is responsible for displaying and
 controlling the user interface<BR>
 <P>
 The <A>UserInterfaceContainer</A> is an <A href="01-The-Introspect-Framework#dependency-injection">IntrospectContainer</A> that
 represents the <A href="06-The-UserInterface-Layer">UserInterfaceLayer</A> and holds and manages the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A>.
 </P>

 Note that this layer is the top layer, which means it may know all the
 objects in the lower layers but not visa versa! See
 <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>
 
 <A name="UserInterfaceController"><H2>UserInterfaceController</H2></A> 

 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> is responsible for displaying and
 controlling the user interface. An user interface could be any type of user
 interface, in example:
 <UL>
 <LI><A href="http://en.wikipedia.org/wiki/Command-line_interface">Command
 line User interface</A></LI>
 <LI><A href="http://en.wikipedia.org/wiki/Graphical_user_interface">
 Graphical User interface</A> for a computer using <A href="">Swing</A></LI>
 <LI><A href="http://en.wikipedia.org/wiki/Graphical_user_interface">
 Graphical User interface</A> for a mobile device using <A href="http://en.wikipedia.org/wiki/Android_(operating_system)">Android</A></LI>
 <LI><A href="http://en.wikipedia.org/wiki/Graphical_user_interface">
 Graphical User interface</A> for a web bowser using <A href="http://en.wikipedia.org/wiki/Vaadin">Vaandin</A></LI>
 <LI>A inter-application interface with a <A href="http://en.wikipedia.org/wiki/SOAP">SOAP</A> Service using ...</LI>
 <LI>A inter-application interface with a <A href="http://en.wikipedia.org/wiki/Representational_state_transfer">restfull</A> Service using ...</LI>
 </UL>
 
 Please see the class hierarchy to find all the different user interface
 implementations.<BR> &lt;T&gt;
 
 
 

---
<A href="05-The-Provider-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="07-Object-behavior">Next&gt;</A>