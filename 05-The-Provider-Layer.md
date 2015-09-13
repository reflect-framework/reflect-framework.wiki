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
 <LI>Authorization (see <A href="05-The-Provider-Layer#authorization-provider">AuthorizationProvider</A>)</LI>
 <LI>Validation (see <A href="05-The-Provider-Layer#validation-provider">ValidationProvider</A>)</LI>
 <LI>Multi language (see <A href="05-The-Provider-Layer#language-provider">LanguageProvider</A>)</LI>
 <LI>Notifications (see <A href="05-The-Provider-Layer#notification-provider">NotificationProvider</A>)</LI>
 <LI>File path information (see <A href="05-The-Provider-Layer#path-provider">PathProvider</A>)</LI>
 <LI>Object meta information (see <A href="05-The-Provider-Layer#reflection-provider">ReflectionProvider</A>)</LI>
 <LI>Version information (see <A href="05-The-Provider-Layer#about-provider">AboutProvider</A>)</LI>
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
 the <A href="05-The-Provider-Layer#provider-objects">Provider</A>Objects (see the <A href="01-The-Introspect-Framework#constructor-injection">ConstructionInjection</A> section.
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
 
 The <A href="05-The-Provider-Layer#authorization-provider">AuthorizationProvider</A> facilitates this with methods:
 <UL>
 <LI> <A href="05-The-Provider-Layer#authorization-provider">AuthorizationProvider.getCurrentUserName()</A></LI>
 <LI> <A href="05-The-Provider-Layer#authorization-provider">AuthorizationProvider.userInRole(String userRole)</A></LI>
 </UL>
 
 <H3>Types of AuthorizationProvider</H3>
 
 There can be different types of <A href="05-The-Provider-Layer#authorization-provider">AuthorizationProvider</A>
 implementations, depending on the authorization mechanism you prefer. In
 example: you could write an implementation that uses:
 <UL>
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
 
 An example of a basic hard coded validation
 
 
```
 public class AcmeAuthorizationProvider implements AuthorizationProvider {
 
 	private final List<User> users;
 	private User currentUser;
 
 	public AcmeAuthorizationProvider() {
 		users = new ArrayList<>();
 		users.add(new User("carla", "pasword1", "salesmanager"));
 		users.add(new User("john", "pasword2", "customer"));
 	}
 
 	public void login(String userName, String password)
 			throws InvalidNameOrPasswordException {
 		for (User user : users) {
 			if (user.isValid(userName, password)) {
 				currentUser = user;
 				return;
 			}
 		}
 		throw new InvalidNameOrPasswordException();
 	}
 
 	@Override
 	public String getCurrentUserName() {
 		return currentUser == null ? "" : currentUser.getName();
 	}
 
 	@Override
 	public boolean userInRole(String role) {
 		return currentUser == null ? false : currentUser.inRole(role);
 	}
 
 }
 
 
```
 
 <H3>Registering an AuthorizationProvider</H3>
 <P>
 The <A href="05-The-Provider-Layer#authorization-provider">AuthorizationProvider</A> is registered to the framework with the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getAuthorizationProviderClass()</A> method. By
 default it returns the <A>DefaultAuthorizationProvider</A>, which always
 returns true on the <A>.userInRole(String)</A> method. You can register
 another <A href="05-The-Provider-Layer#authorization-provider">AuthorizationProvider</A> implementation by overriding the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getAuthorizationProviderClass()</A> method.
 </P>
 
 <H3>Using an AuthorizationProvider</H3>
 <P>
 The <A href="05-The-Provider-Layer#authorization-provider">AuthorizationProvider</A> is used by the @Hidden and @Disabled
 annotations (see <A href="08-Object-behavior">ObjectBehavior</A>). If you want to use the
 <A href="05-The-Provider-Layer#authorization-provider">AuthorizationProvider</A> in your code you need to inject it into your
 object (see <A href="01-The-Introspect-Framework#constructor-injection">ConstructionInjection</A>)
 </P>
 <A name="Validation Provider"><H2>Validation Provider</H2></A>
 <P>
 

 <P>
 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> sometimes let’s the user edit an
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> before it is passed as an <A href="07-Action-Methods">ActionMethod</A> parameter
 (depending on how the ActionMethod is annotated, see <A href="08-Object-behavior#execution-mode">ExecutionMode</A> ).
 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> then validates the edited
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> using the <A href="05-The-Provider-Layer#validation-provider">ValidationProvider</A> before the
 <A href="07-Action-Methods">ActionMethod</A> is called.The <A href="05-The-Provider-Layer#validation-provider">ValidationProvider</A> will use
 ValidationAnnotationsTODO_LINK and ValidationMethods_TODO_LINK that are
 located in the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></P>s them selves so that they can be
 validated.
 </P>
 
 <H3>ValidationProvider implementation</H3>
 <P>
 There are many validation libraries and frameworks available. The
 IntrospectFramework complies with the JSR303 by using the <A href="http://bval.apache.org/">Apache Bean Validator (BVal)</A> library,
 combined with <A href="08-Object-behavior#validation-methods">ValidationMethod</A>s. You are free to implement or extend
 your own implementation and register it to your <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> by
 overriding the <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getValidationProviderClass()</A> method
 </P>
 
 <A name="Language Provider"><H2>Language Provider</H2></A>
 <P>
 

 <P>
 The <A href="05-The-Provider-Layer#language-provider">LanguageProvider</A> makes multilingual support possible. The
 <A href="01-The-Introspect-Framework">IntrospectFramework</A> supports the English language by default because
 it uses the ClassNames, <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>Names and
 <A href="07-Action-Methods">ActionMethod</A>names that are used in the code as part of the <A href="http://martinfowler.com/bliki/UbiquitousLanguage.html">Ubiquitous
 Language</A></P> (it does not make sense to mix an other language into your
 code).
 </P>
 <H3>Language property files</H3>
 <P>
 Texts for other languages are stored in property files. The name of these files need
 to be: &lt;application
 configuration folder&gt;/language_&lt;language_code&gt;.properties
 </P>
 Where:
 <UL>
 <LI>
 &lt;application configuration folder&gt; These files need to be located at
 the configuration folder of the application. See PathProvider for more
 information</LI>
 <LI>&lt;Language_code&gt; two letter language code (see java <A>Locale</A>)</LI>
 </UL>
 
 <P>
 The language property files comply to the Java <A href="https://en.wikipedia.org/wiki/.properties">.properties</A> standard and
 thus contain key value pairs.
 <UL>
 <LI>
 The key is an reference to part of the code. Keys have the following format:
 &lt;packageName&gt;.&lt;classname&gt; or
 &lt;packageName&gt;.&lt;classname&gt;.&lt;propertyName&gt; or
 &lt;packageName&gt;.&lt;classname&gt;.&lt;actionMethodName&gt;, followed by
 .displayname or.description (see examples below)</LI>
 <LI>The value is the translated text. Special characters are supported with
 Unicode (&#92;u<number> e.g. &#92;u20AC=€). There are several free tools
 available to edit .properties file with good Unicode support.</LI>
 </UL>
 </P>
 <P>
 Examples of key value lines in property files:
 <UL>
 <LI>
 com.acme.order.ShoppingCart.displayname=Winkel wagen</LI>
 <LI>com.acme.product.ProductService.displayname=Producten</LI>
 </UL></P>
 
 <H3>Getting the translated text</H3>
 <P>
 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will call the <A href="05-The-Provider-Layer#language-provider">LanguageProvider</A> to
 try and get the appropriate text from the language property files (depending
 on the selected language in the graphical user interface). If it can’t find
 this value it will display the default values (in English)
 </P>
 <P>
 An other way to get a translated text is to inject the
 <A href="05-The-Provider-Layer#language-provider">LanguageProvider</A> into the object that needs it and use it in your
 code (see <A href="01-The-Introspect-Framework#constructor-injection">ConstructionInjection</A>)
 </P>
 <UL>
 <LI>TODO CODE EXAMPLE OF VALIDATION TEXTS OR EXCEPTION TEXTS</LI>
 <LI>TODO EXPLAIN HOW THE LANGUAGE IS SELECTED</LI>
 <LI>TODO HOW TO SET DEFAULT TEXT OTHER THAN DEFAULT</LI>
 <LI>TODO EXPLAIN HOW TO GENERATE OR UPDATE LANGUAGE PROPERTY FILES WITH A
 SPECIAL INTROSPECT APPLICATION</LI>
 </UL>
 
 <A name="Notification Provider"><H2>Notification Provider</H2></A>
 <P>
 

 <UL>
 <LI>TODO What it does</LI>
 <LI>TODO How you can use it (or explain who uses it)</LI>
 <LI>TODO Code example</LI>
 <LI>TODO How to register a custom ... provider</LI>
 </UL>
 
 </P>
 <A name="Path Provider"><H2>Path Provider</H2></A>
 <P>
 

 <P></P>
 The PathProvider provides the locations of files that are needed within an
 IntrospectApplication.
 </P>
 <P>
 The actual file location depends on the type of introspectApplication used.
 </P>
 <UL>
 <LI>TODO explain interface</LI>
 <LI>TODO explain the different file locations for swing, android, vaadin</LI>
 </UL>
 The <A href="05-The-Provider-Layer#path-provider">PathProvider</A> is used by the user interfaceController and can also
 be used in other objects: TODO Code example file path to database in
 <A href="04-The-Infrastructure-Layer#infrastructure-objects">InfrastructureObject</A>
 
 <P>
 You can provide your own implementation of the <A href="05-The-Provider-Layer#path-provider">PathProvider</A>. You can register
 your customizer <A href="05-The-Provider-Layer#path-provider">PathProvider</A> implementation by overriding the
 <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getPathProviderClass()</A> method.
 </P>
 
 <A name="Reflection Provider"><H2>Reflection Provider</H2></A>
 <P>
 

 The <A href="05-The-Provider-Layer#reflection-provider">ReflectionProvider</A> provides information on objects (
 <A>ClassInfo</A>), properties (<A>PropertyInfo</A>) of <A href="07-Action-Methods">ActionMethod</A>
 (<A>ActionMethodInfo</A>) using <A href="https://en.wikipedia.org/wiki/Reflection_(computer_programming)">reflection</A>. The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> uses this information to
 know how the user interface should look like and behave.
 
 You can use the <A href="05-The-Provider-Layer#reflection-provider">ReflectionProvider</A> in your code when you need meta
 information (See <A href="01-The-Introspect-Framework#constructor-injection">ConstructionInjection</A>)
 
 TODO Code example
 </P>
 <A name="About Provider"><H2>About Provider</H2></A>
 <P>
 

 The <A href="05-The-Provider-Layer#about-provider">AboutProvider</A> provides the following information on all objects
 used in an <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A>:
 <UL>
 <LI>The class name</LI>
 <LI>The package name (jar,war,etc...)</LI>
 <LI>The version of the jar file (from the meta info file)</LI>
 <LI>The authors of the jar file (from the meta info file)</LI>
 </UL>
 This about information can be displayed on a graphical user interface.
 </P>
 
 

---
<A href="04-The-Infrastructure-Layer"><Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home"><Home></A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="06-The-UserInterface-Layer">Next></A>