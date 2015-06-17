<A name="The Provider Layer"><H1>The Provider Layer</H1></A>
 

 The <A href="05-The-Provider-Layer">ProviderLayer</A> is part if the <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>. <BR>
 
 The <A href="05-The-Provider-Layer">ProviderLayer</A> contains <A href="05-The-Provider-Layer#provider-objects">Provider</A> objects provide generic
 technical capabilities to support the higher layers (see
 <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>)<BR>
 The <A href="05-The-Provider-Layer">ProviderLayer</A> is implemented by the <A>ProviderContainer</A><BR>
 <P>
 Note that this layer is the bottom layer (see <A href="01-The-Introspect-Framework#-architecture-of-an-introspect-application">IntrospectArchitecture</A>
 ), which means that objects in the upper layers may know the objects in this
 layer but not visa versa!
 </P>
 
 <A name="Provider Objects"><H2>Provider Objects</H2></A> 

 <A href="05-The-Provider-Layer#provider-objects">Provider</A>:
 <UL>
 <LI>Providers are part of the <A>Introspect</A> framework.</LI>
 <LI>Providers are utility classes (for responsibilities such as
 authorization, validation, multi language etc.), that may be used by any
 class within an application. They therefore should be located in the bottom
 layer (as part of the <A href="05-The-Provider-Layer">ProviderLayer</A>). See the class hierarchy of <A href="05-The-Provider-Layer#provider-objects">Provider</A> to
 discover all providers</LI>
 <LI>Providers are an abstract interface between the infrastructure layer and
 the layers above</LI>
 <LI>Providers may have multiple implementations (depending on what type of
 application you are writing). Which implementation of each provider needs to
 be used within an application is defined in the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A>
 class</LI>
 </UL>
 
 

---
<A href="04-The-Infrastructure-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="06-The-UserInterface-Layer">Next&gt;</A>