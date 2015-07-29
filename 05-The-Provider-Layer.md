<A name="The Provider Layer"><H1>The Provider Layer</H1></A>
 

 <P>The <A href="05-The-Provider-Layer">ProviderLayer</A> contains <A href="05-The-Provider-Layer#provider-objects">Provider</A> objects that provide generic
 <A href="01-The-Introspect-Framework">IntrospectFramework</A> capabilities (<A href="cross cutting concerns">cross cutting concerns</A>) to support the higher layers (see
 <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>)</P>
 <P>The <A>ProviderContainer</A> is an <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A> that
 represents the <A href="05-The-Provider-Layer">ProviderLayer</A> and holds and manages
 <A href="05-The-Provider-Layer#provider-objects">Provider</A>Objects.</P>
 
 <P>
 Note that this layer is the bottom layer (see <A href="01-The-Introspect-Framework#architecture-of-an-introspect-application">IntrospectArchitecture</A>
 ), which means that objects in the upper layers may haved references to <A href="05-The-Provider-Layer#provider-objects">Provider</A>Objects, but not visa versa!
 </P>
 
 <A name="Provider Objects"><H2>Provider Objects</H2></A> 

 <A href="05-The-Provider-Layer#provider-objects">Provider</A>s are responsible for different <A href="cross cutting concerns">cross cutting concerns</A> within an
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> such as:
 <UL>
 <LI>Authorization (see <A>AuthorizationProvider</A>)</LI>
 <LI>Validation (see <A>ValidationProvider</A>)</LI>
 <LI>Multi language (see <A>LanguageProvider</A>)</LI>
 <LI>Notifications (see <A>NotificationProvider</A>)</LI>
 <LI>File path information (see <A>PathProvider</A>)</LI>
 <LI>Object meta information (see <A>ReflectionProvider</A>)</LI>
 <LI>Version information (see <A>AboutProvider</A>)</LI>
 </UL>
 <P>
 <A href="05-The-Provider-Layer#provider-objects">Provider</A>s may be used by any class within an application.
 </P>
 <P>
 Providers are interfaces and can have multiple implementations (depending on
 what type of application you are using/writing). Which implementation of each
 provider needs to be used within an application is defined in the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> class. You are free to implement your own
 <A href="05-The-Provider-Layer#provider-objects">Provider</A> implementation and register it by overwriting one of the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.get...ProviderClass()</A> methods
 </P>
 
 <H3>Provider Construction</H3>
 <P>
 <A href="05-The-Provider-Layer#provider-objects">Provider</A>'s are instantiated by the <A>ProviderContainer</A> (see
 <A href="01-The-Introspect-Framework#dependency-injection-container">DependencyInjectionContainer</A>) <A href="05-The-Provider-Layer#provider-objects">Provider</A>Objects can have
 references to other <A href="05-The-Provider-Layer#provider-objects">Provider</A>Objects. These objects are injected into
 the <A href="05-The-Provider-Layer#provider-objects">Provider</A>Objects (see the <A>ConstructionInjection</A> section.
 </P>
 <H3>Provider Presentation</H3>
 <P>
 The methods of <A href="05-The-Provider-Layer#provider-objects">Provider</A>Objects are not displayed by the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A>.
 </P>
   
 <A name="Authorization Provider"><H2>Authorization Provider</H2></A>
 <P>
 

 <P>
 <A href="null">Authorization</A></P>, means the ability to control what an individual user can
 see and do within an application, based upon their identity and the role(s)
 assigned to them.
 </P>
 
 The <A>AuthorizationProvider</A> facilitates this with methods:
 <UL>
 <LI> <A>AuthorizationProvider.getCurrentUserName()</A></LI>
 <LI> <A>AuthorizationProvider.userInRole(String userRole)</A></LI>
 </UL>
 
 <H3>Types of AuthorizationProvider</H3>
 
 There can be different types of <A>AuthorizationProvider</A>
 implementations, depending on the authorization mechanism you prefer. In
 example: you could write an implementation that uses:
 <UL>
 <LI>
 the <A>DefaultAuthorizationProvider</A> (always returns true on the
 <A>.userInRole(String)</A> method)</LI>
 <LI>hard coded authorization</LI>
 <LI>file based authorization</LI>
 <LI>database authorization</LI>
 <LI>web container authorization (e.g. <A href="https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html">Apache
 Tomcat Realm</A>)</LI>
 <LI><A href="https://nl.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol">LDAP</A></LI>
 <LI><A href="https://nl.wikipedia.org/wiki/Active_Directory">Active
 directory</A></LI>
 <LI>or other</LI>
 </UL>
 
 TODO add example of a hard coded <A>AuthorizationProvider</A>
 
 <H3>Registering an AuthorizationProvider</H3>
 <P>
 The <A>AuthorizationProvider</A> is registered to the framework with the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getAuthorizationProviderClass()</A> method. By
 default it returns the <A>DefaultAuthorizationProvider</A>, which always
 returns true on the <A>.userInRole(String)</A> method. You can register
 another <A>AuthorizationProvider</A> implementation by overriding the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getAuthorizationProviderClass()</A> method.
 </P>
 
 <H3>Using an AuthorizationProvider</H3>
 <P>
 You can get a reference to the <A>AuthorizationProvider</A> by adding a
 <A>AuthorizationProvider</A> parameter in the constructor of your
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>, <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>.
 The registered <A>AuthorizationProvider</A> will than be given to the
 constructor when the object in which you need it will be instantiated by the
 <A href="01-The-Introspect-Framework">IntrospectFramework</A>. You can then link the constructor parameter to a
 private field so you can use the <A>AuthorizationProvider</A> throughout the
 class. It is often used with behavioral enabled and visible methods (see
 chapter <A href="07-Object-behavior">ObjectBehavior</A>).
 </P>
 
 Code example
 
```
 public class OrderService {
 
 	private final AuthorizationProvider authorizationProvider;
 	private final AuthorizationProvider OrderRepository;
 
 	public OrderService(AuthorizationProvider authorizationProvider,
 			OrderRepository orderRepository) {
 		this.authorizationProvider = authorizationProvider;
 	}
 
 	public List&lt;Orders&gt; ordersWaitingForPayment() {
 		orderrepository.ordersWaitingForPayment();
 	}
 
 	public boolean ordersWaitingForPaymentVisible() {
 		return authorizationProvider.userInRole(UserRoles.SalesManager);
 	}
 }
 
 
```
 
 <P>
 Note that if an user is not authorized to change a
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or call an <A>ActionMethod</A> it is best to
 hide the method or property instead of disabling it. In general you do not
 want to confuse users with options that they are not allowed to use anyway.
 </P>
 
 <P>
 Note that <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s and <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>s are
 automatically created by the framework. DomainObjects that need dependency
 injection will need to be created using the <A>ServiceContainer</A> (see
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> chapter).
 </P>
 
 <A name="Validation Provider"><H2>Validation Provider</H2></A>
 <P>
 
 </P>
 <A name="Language Provider"><H2>Language Provider</H2></A>
 <P>
 
 </P>
 <A name="Notification Provider"><H2>Notification Provider</H2></A>
 <P>
 
 </P>
 <A name="Path Provider"><H2>Path Provider</H2></A>
 <P>
 
 </P>
 <A name="Reflection Provider"><H2>Reflection Provider</H2></A>
 <P>
 
 </P>
 <A name="About Provider"><H2>About Provider</H2></A>
 <P>
 
 </P>
 
 

---
<A href="04-The-Infrastructure-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="06-The-UserInterface-Layer">Next&gt;</A>