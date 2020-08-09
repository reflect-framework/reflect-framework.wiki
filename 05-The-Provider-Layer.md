<div id="content">
 <h1 id="TheProviderLayer">The Provider Layer</h1> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_providerlayer.java"></a> </p>
 <p> The <a href="05-The-Provider-Layer#TheProviderLayer">ProviderLayer</a> contains <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a> objects that provide generic <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a> capabilities (<a href="cross cutting concerns">cross cutting concerns</a>) to support the higher layers (see <a href="01-The-Reflect-Framework#TheReflectFramework_ArchitectureOfAnReflectApplication">ReflectArchitecture</a>) </p> 
 <p> The <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_providercontainer.java">ProviderContainer</a> is an <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a> that represents the <a href="05-The-Provider-Layer#TheProviderLayer">ProviderLayer</a> and holds and manages <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a> Objects. </p> 
 <p></p> 
 <p> Note that this layer is the bottom layer (see <a href="01-The-Reflect-Framework#TheReflectFramework_ArchitectureOfAnReflectApplication">ReflectArchitecture</a> ), which means that objects in the upper layers may have references to <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>Objects, but not visa versa! </p> 
 <h2 id="TheProviderLayer_Providers">Providers</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_provider.java"></a> <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>s are like <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a>s, but they provide access to objects that provide information for the <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a>, such as: </p> 
 <ul> 
  <li>Authorization (see <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider</a>)</li> 
  <li>Validation (see <a href="05-The-Provider-Layer#TheProviderLayer_ValidationProvider">ValidationProvider</a>)</li> 
  <li>Multiple languages (see <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a>)</li> 
  <li>Notifications (see <a href="05-The-Provider-Layer#TheProviderLayer_NotificationProvider">NotificationProvider</a>)</li> 
  <li>URL information (see <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider">UrlProvider</a>)</li> 
  <li>Object meta information (see <a href="05-The-Provider-Layer#TheProviderLayer_ReflectionProvider">ReflectionProvider</a>)</li> 
  <li>Version information (see <a href="05-The-Provider-Layer#TheProviderLayer_VersionProvider">VersionProvider</a>)</li> 
 </ul> 
 <p> <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>s may be used by any class within an application. </p> 
 <p> <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>s have a default implementation and each <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a> can use different implementations of these <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>s where needed. For more information see the <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a>.get...Service()} methods </p> 
 <p> You can easily change or add to the <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a> functionality by implementing or overriding the existing <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>s. </p> 
 <h3 id="TheProviderLayer_Providers_ReflectServiceObjectConstruction">Reflect Service Object Construction</h3> 
 <p> <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>'s are instantiated by the <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_providercontainer.java">ProviderContainer</a> (see <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a>) <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>s can have references to other <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>s. These objects are injected into the <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>s (see the <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer_ConstructorInjection">ConstructionInjection</a> section. </p> 
 <h3 id="TheProviderLayer_Providers_ProviderPresentation">Provider Presentation</h3> 
 <p> The methods of <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a>s are not displayed by the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a>. </p> 
 <h2 id="TheProviderLayer_AuthorizationProvider">Authorization Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_authorization_authorizationprovider.java"></a> </p> 
 <p> <a href="https://en.wikipedia.org/wiki/Authorization_(computer_access_control)">Authorization</a>, means the ability to control what an individual user can see and do within an application, based upon their identity and the role(s) assigned to them. </p> The 
 <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider</a> facilitates this with methods: 
 <ul> 
  <li> <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider.getCurrentUserName()</a></li> 
  <li> <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider.userInRole(String userRole)</a></li> 
 </ul> 
 <h3 id="TheProviderLayer_AuthorizationProvider_TypesOfAuthorizationProvider">Types of AuthorizationProvider</h3> There can be different types of 
 <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider</a> implementations, depending on the authorization mechanism you prefer. In example: you could write an implementation that uses: 
 <ul> 
  <li>hard coded authorization</li> 
  <li>file based authorization</li> 
  <li>database authorization</li> 
  <li>web container authorization (e.g. <a href="https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html">Apache Tomcat Realm</a>)</li> 
  <li><a href="https://nl.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol">LDAP</a></li> 
  <li><a href="https://nl.wikipedia.org/wiki/Active_Directory">Active directory</a></li> 
  <li>or other</li> 
 </ul> An example of a basic hard coded validation 
 <pre>
 public class AuthorizationProviderTestObject implements AuthorizationProvider {
 
 	private final List&lt;UserTestObject&gt; users;
 	private UserTestObject currentUser;
 
 	public AuthorizationProviderTestObject() {
 		users = new ArrayList&lt;&gt;();
 		users.add(new UserTestObject(&quot;carla&quot;, &quot;pasword1&quot;, &quot;salesmanager&quot;));
 		users.add(new UserTestObject(&quot;john&quot;, &quot;pasword2&quot;, &quot;customer&quot;));
 	}
 
 	public void login(String userName, String password)
 			throws InvalidNameOrPasswordException {
 		for (UserTestObject user : users) {
 			if (user.isValid(userName, password)) {
 				currentUser = user;
 				return;
 			}
 		}
 		throw new InvalidNameOrPasswordException();
 	}
 
 	@Override
 	public String getCurrentUserName() {
 		return currentUser == null ? &quot;&quot; : currentUser.getName();
 	}
 
 	@Override
 	public boolean userInRole(String role) {
 		return currentUser == null ? false : currentUser.inRole(role);
 	}
 
 }
 
 </pre> 
 <h3 id="TheProviderLayer_AuthorizationProvider_RegisteringAnAuthorizationProvider">Registering an AuthorizationProvider</h3> 
 <p> The <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider</a> is registered to the framework with the <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication.getAuthorizationProviderClass()</a> method. By default it returns the <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_authorization_defaultauthorizationprovider.java">DefaultAuthorizationProvider</a>, which always returns true on the <a href="ReferenceName_reflect-archetype-for-vaadin14_target_classes_archetype-resources_src_main_java___application-class-name__.java">userInRole(String)</a> method. You can register another <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider</a> implementation by overriding the <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication.getAuthorizationProviderClass()</a> method. </p> 
 <h3 id="TheProviderLayer_AuthorizationProvider_UsingAnAuthorizationProvider">Using an AuthorizationProvider</h3> 
 <p> The <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider</a> is used by the @Hidden and @Disabled annotations (see <a href="08-Object-behavior#ObjectBehavior">ObjectBehavior</a>). If you want to use the <a href="05-The-Provider-Layer#TheProviderLayer_AuthorizationProvider">AuthorizationProvider</a> in your code you need to inject it into your object (see <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer_ConstructorInjection">ConstructionInjection</a>) </p> 
 <p></p> 
 <p> </p> 
 <h2 id="TheProviderLayer_ValidationProvider">Validation Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_validation_validationprovider.java"></a> </p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_validation_validationmethodfactory.java"></a> The <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> sometimes let’s the user edit an <a href="07-Action-Methods#ActionMethods">ActionMethod</a> parameter (e.g. a primitive type or a <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>), depending on how the <a href="07-Action-Methods#ActionMethods">ActionMethod</a> is annotated, see <a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionMode</a>. The <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> then validates the edited <a href="07-Action-Methods#ActionMethods">ActionMethod</a> parameter using the <a href="05-The-Provider-Layer#TheProviderLayer_ValidationProvider">ValidationProvider</a> before the <a href="07-Action-Methods#ActionMethods">ActionMethod</a> is invoked. The <a href="05-The-Provider-Layer#TheProviderLayer_ValidationProvider">ValidationProvider</a> will use <a href="05-The-Provider-Layer#TheProviderLayer_ValidationProvider_ValidationAnnotations">ValidationAnnotation</a>s and <a href="05-The-Provider-Layer#TheProviderLayer_ValidationProvider_ValidationMethods">ValidationMethod</a>s. </p> 
 <p> </p> 
 <h3 id="TheProviderLayer_ValidationProvider_ValidationAnnotations">Validation annotations</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_validation_validationannotation.java"></a> A <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> can be validated by putting validation annotations before the getter method of a property. The <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a> uses the JSR303 compliant Apache BVal library for validation. Please read the Apache BVal documentation on how to annotate the getter methods of the properties. </p> 
 <p> </p> 
 <h3 id="TheProviderLayer_ValidationProvider_ValidationMethods">Validation methods</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_validation_validationmethod.java"></a> </p> 
 <p> <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s and <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>s can also be validated with <a href="05-The-Provider-Layer#TheProviderLayer_ValidationProvider_ValidationMethods">ValidationMethod</a>s located in the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> so that you can do more complicated validation using code. </p> 
 <p> ValidationMethods conventions: </p> 
 <ul> 
  <li>Syntax: public <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_validation_validationviolations.java">ValidationViolations</a> &lt;<a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>Name&gt;&lt;constraint name&gt;Validation.<br /> E.g. for a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> startDate: public <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_validation_validationviolations.java">ValidationViolations</a> startDateAfterTodayValidation()<br /> E.g. for business rule custommerUnique: public <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_validation_validationviolations.java">ValidationViolations</a> customerUniqueValidation()</li> 
  <li>Method may not have a method parameter</li> 
  <li>Method must return a ValidationViolation</li> 
  <li>Method must be public</li> 
  <li>Method may not be static</li> 
  <li>May not change the state of the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a></li> 
 </ul> TODO code example TODO EXPLAIN 
 <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_validation_validationviolations.java">ValidationViolations</a> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h3 id="TheProviderLayer_ValidationProvider_ValidationProviderImplementation">ValidationProvider implementation</h3> 
 <p> There are many validation libraries and frameworks available. The ReflectFramework complies with the JSR303 by using the <a href="http://bval.apache.org/">Apache Bean Validator (BVal)</a> library, combined with <a href="05-The-Provider-Layer#TheProviderLayer_ValidationProvider_ValidationMethods">ValidationMethod</a>s. You are free to implement or extend your own implementation and register it to your <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a> by overriding the <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication.getValidationProviderClass()</a> method </p> 
 <p> </p> 
 <p></p> 
 <p> </p> 
 <h2 id="TheProviderLayer_LanguageProvider">Language Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_language_languageprovider.java"></a> </p> 
 <p> The <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a> provides support multiple languages. </p> 
 <h3 id="TheProviderLayer_LanguageProvider_EnglishByDefault">English by default</h3> 
 <p> The <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a> supports the English language by default because it uses the Class names, <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> names and <a href="07-Action-Methods#ActionMethods">ActionMethod</a> names that are used in the code as part of the <a href="http://martinfowler.com/bliki/UbiquitousLanguage.html">Ubiquitous Language</a> (in terms understood by both users and software developers). For more information see <a href="08-Object-behavior#ObjectBehavior_DisplayName">TranslatedDisplayName</a>. </p> 
 <p> </p> 
 <p> </p> 
 <h3 id="TheProviderLayer_LanguageProvider_DisplayNameAnnotation">DisplayName Annotation</h3> 
 <p> In some cases the default English text is incorrect because the <a href="ReferenceName_Class">Class</a> name, <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> name or <a href="07-Action-Methods#ActionMethods">ActionMethod</a> name is incorrectly translated to the default English text by the <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a>. In this case you can correct this using a <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_DisplayNameAnnotation">DisplayName</a> annotation. </p> 
 <h3 id="TheProviderLayer_LanguageProvider_HowTextsAreTranslatedToOtherLanguages">How texts are translated to other languages</h3> 
 <p> The <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> will call the <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a> to try and get the appropriate text from the <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a>s (depending on the selected language). If it can’t find this value it will display the default values (in English) </p> 
 <p> </p> 
 <h3 id="TheProviderLayer_LanguageProvider_LanguagePropertyFiles">Language property files</h3> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_language_languagepropertyfile.java"></a> Texts for other languages are stored in property files. The name of these files need to be: &lt;application configuration folder&gt;/language_&lt;language_code&gt;.properties </p> 
 <p></p> 
 <ul> 
  <li>&lt;application configuration folder&gt; These files need to be located at the configuration folder of the application. These files are often stored in the src/main/resources folder. See <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider">UrlProvider</a> for more information</li> 
  <li>&lt;Language_code&gt; two letter language code (see java <a href="ReferenceName_Locale">Locale</a>)</li> 
 </ul> 
 <p> The language property files comply to the Java <a href="https://en.wikipedia.org/wiki/.properties">.properties</a> standard and thus contain key value pairs. </p> 
 <ul> 
  <li>The key is an unique reference to a text. The <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a> therefore uses the canonical name of the class of class member. Keys have the following format: &lt;packageName&gt;.&lt;classname&gt; or &lt;packageName&gt;.&lt;classname&gt;.&lt;propertyName&gt; or &lt;packageName&gt;.&lt;classname&gt;.&lt;actionMethodName&gt;, followed by .displayname or.description (see examples below)</li> 
  <li>The value is the translated text. Special characters are supported with Unicode (\u 
   <number>
     e.g. \u20AC=€). There are several free tools available to edit .properties file with good Unicode support. 
   </number></li> 
 </ul> 
 <p></p> 
 <p> Examples of key value lines in property files: </p> 
 <ul> 
  <li>com.acme.order.ShoppingCart.displayname=Winkel wagen</li> 
  <li>com.acme.product.ProductService.displayname=Producten</li> 
 </ul> 
 <p></p> 
 <p> </p> 
 <h3 id="TheProviderLayer_LanguageProvider_CreatingAndUpdatingLanguagePropertyFiles">Creating and updating <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a>s</h3> 
 <p> See the <a href="12-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a>:<a href="12-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWikiAndGitHubWeb">UpdateLanguageFiles</a> goal, to learn how you can create and update <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a>s </p> 
 <p> </p> 
 <h3 id="TheProviderLayer_LanguageProvider_UsingTranslationsInYourApplication">Using translations in your application</h3> 
 <p> There are multiple ways to use translatable texts in your application: </p> 
 <ul> 
  <li><p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_language_translatable_translatablestring.java"></a> A <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_UsingTranslationsInYourApplication">TranslatableString</a> will provide the translated text using the <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a> and then replace the place holders (e.g. %s) with the parameter values (if any). <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_UsingTranslationsInYourApplication">TranslatableString</a>s can best be created as a static <a href="ReferenceName_Field">Field</a>, so that the <a href="ReferenceName_ReflectUtilMavenPligin">ReflectUtilMavenPligin</a> can automatically find all <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_UsingTranslationsInYourApplication">TranslatableString</a>s in an application and and update <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a>s. </p></li> 
  <li><p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_language_translatable_translatableexception.java"></a> A <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_UsingTranslationsInYourApplication">TranslatableException</a> will show the translated error message using the <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a> and then replace the place holders (e.g. %s) with the parameter values (if any). <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_UsingTranslationsInYourApplication">TranslatableException</a>s need to define a <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_UsingTranslationsInYourApplication">TranslatableString</a>. <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_UsingTranslationsInYourApplication">TranslatableString</a>s are best created as a static <a href="ReferenceName_Field">Field</a>, so that the <a href="12-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a> can automatically find all <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_UsingTranslationsInYourApplication">TranslatableString</a>s in an application and and update <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a>s. </p></li> 
  <li>By inject the <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a> into the object that needs it and use it in your code (see <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer_ConstructorInjection">ConstructionInjection</a>)</li> 
 </ul> 
 <p></p> 
 <p> </p> 
 <h2 id="TheProviderLayer_NotificationProvider">Notification Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_notification_notificationprovider.java"></a> </p> 
 <ul> 
  <li>TODO What it does</li> 
  <li>TODO How you can use it (or explain who uses it)</li> 
  <li>TODO Code example</li> 
  <li>TODO How to register a custom ... provider</li> 
 </ul> 
 <p></p> 
 <p> </p> 
 <h2 id="TheProviderLayer_ReflectionProvider">Reflection Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_reflectionprovider.java"></a> The <a href="05-The-Provider-Layer#TheProviderLayer_ReflectionProvider">ReflectionProvider</a> provides information on objects ( <a href="ReferenceName_reflect-framework_src_test_java_nth_reflect_fw_layer5provider_reflection_info_classinfo_applicationclassinfotest.java">ApplicationClassInfoTest</a>, <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_info_classinfo_serviceclassinfo.java">ServiceClassInfo</a>, <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_info_classinfo_domainclassinfo.java">DomainClassInfo</a>), properties ( <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_info_property_propertyinfo.java">PropertyInfo</a>) of <a href="07-Action-Methods#ActionMethods">ActionMethod</a> ( <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_info_actionmethod_actionmethodinfo.java">ActionMethodInfo</a>) using <a href="https://en.wikipedia.org/wiki/Reflection_(computer_programming)">reflection</a>. The <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> uses this information to know how the user interface should look like and behave. You can use the <a href="05-The-Provider-Layer#TheProviderLayer_ReflectionProvider">ReflectionProvider</a> in your code when you need meta information (See <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer_ConstructorInjection">ConstructionInjection</a>) TODO Code example </p> 
 <p> </p> 
 <h2 id="TheProviderLayer_VersionProvider">Version Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_version_versionprovider.java"></a> The <a href="05-The-Provider-Layer#TheProviderLayer_VersionProvider">VersionProvider</a> provides the following information on all objects used in an <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a>: </p> 
 <ul> 
  <li>The class name</li> 
  <li>The package name (jar,war,etc...)</li> 
  <li>The version of the jar file (from the meta info file)</li> 
  <li>The authors of the jar file (from the meta info file)</li> 
 </ul> This about information can be displayed on a graphical user interface. 
 <p></p> 
 <p> </p> 
 <h2 id="TheProviderLayer_URLProvider">URL Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_urlprovider.java"></a> </p> 
 <p> The <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider">UrlProvider</a> is a <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a> that ensures you can use <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_reflecturl.java">ReflectUrl</a>'s. It knows <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_reflecturlstreamhandler.java">ReflectUrlStreamHandler</a>s that can convert a <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_reflecturl.java">ReflectUrl</a> to a normal <a href="ReferenceName_URL">URL</a>. The following paragraphs show examples of <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_reflecturlstreamhandler.java">ReflectUrlStreamHandler</a>s </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_urlstreamhandlers.java"></a> </p> 
 <h3 id="TheProviderLayer_URLProvider_ApplicationUrlStreamHandler">ApplicationUrlStreamHandler</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_application_applicationurlstreamhandler.java"></a> A <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ApplicationUrlStreamHandler">ApplicationUrlStreamHandler</a> handles a <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ApplicationUrlStreamHandler">ApplicationUrl</a>. </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_application_applicationurl.java"></a> </p> 
 <p> A <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ApplicationUrlStreamHandler">ApplicationUrl</a> is a <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_reflecturl.java">ReflectUrl</a> that helps to create a reference to the application folder e.g. to get a resource file. </p> 
 <p> The format of a <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ApplicationUrlStreamHandler">ApplicationUrl</a> is: reflect-application://&lt;relative path to resource&gt; </p> 
 <p> E.g.: reflect-application://images/sales.png (for a reference to the sales.png file in the application sub folder images) </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h3 id="TheProviderLayer_URLProvider_ClassResourceUrlStreamHandler">ClassResourceUrlStreamHandler</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurlstreamhandler.java"></a> A <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ClassResourceUrlStreamHandler">ClassResourceUrlStreamHandler</a> handles a <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ServiceMethodUrlStreamHandler">ClassResourceUrl</a>. </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurl.java"></a> </p> 
 <p> A <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ServiceMethodUrlStreamHandler">ClassResourceUrl</a> is a <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_reflecturl.java">ReflectUrl</a> that helps to create a reference to a class resource (See <a href="ReferenceName_Class">Class.getResource(String)</a>) </p> 
 <p> The format of a <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ServiceMethodUrlStreamHandler">ClassResourceUrl</a> is: reflect-class-resource://&lt;class path&gt;/&lt;resource name&gt; </p> 
 <p> E.g.: reflect-class-resource://com.acme.SalesApp/sales.png; (for a sales.png file in the com.acme package, next to the SalesApp class) </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h3 id="TheProviderLayer_URLProvider_FontIconUrlStreamHandler">FontIconUrlStreamHandler</h3> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_fonticon_fonticonurlstreamhandler.java"></a> The <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_FontIconUrlStreamHandler">FontIconUrlStreamHandler</a> resolves <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_FontIconUrlStreamHandler">FontIconUrl</a>s. </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_fonticon_fonticonurl.java"></a> </p> 
 <p> A <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_FontIconUrlStreamHandler">FontIconUrl</a> is a <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_reflecturl.java">ReflectUrl</a> that helps to create a reference to a <a href="08-Object-behavior#ObjectBehavior_FontIcon_FontIconAnnotation">FontIcon</a>. </p> 
 <p> The format of a <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_FontIconUrlStreamHandler">FontIconUrl</a> is: reflect-font-icon://&lt;font name&gt;/&lt;font fontIconUrl&gt;#&lt;uni code&gt; </p> 
 <p> E.g.: reflect-font-icon://FontAwesome/META-INF/resources/webjars/font-awesome/4.5.0/ fonts/fontawesome-webfont.ttf#F0C9 for a menu/navigation icon </p> 
 <p> <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_FontIconUrlStreamHandler">FontIconUrl</a>'s can be used in your code with e.g. FontAwesomeUrl.NAVIGATION </p> 
 <p></p> 
 <p></p> 
 <p> </p> 
 <h3 id="TheProviderLayer_URLProvider_ServiceMethodUrlStreamHandler">ServiceMethodUrlStreamHandler</h3> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_servicemethod_servicemethodurlstreamhandler.java"></a> A <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ServiceMethodUrlStreamHandler">ServiceMethodUrlStreamHandler</a> handles a <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_servicemethod_servicemethodurl.java">ServiceMethodUrl</a>. </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurl.java"></a> </p> 
 <p> A <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ServiceMethodUrlStreamHandler">ClassResourceUrl</a> is a <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_url_reflecturl.java">ReflectUrl</a> that helps to create a reference to a class resource (See <a href="ReferenceName_Class">Class.getResource(String)</a>) </p> 
 <p> The format of a <a href="05-The-Provider-Layer#TheProviderLayer_URLProvider_ServiceMethodUrlStreamHandler">ClassResourceUrl</a> is: reflect-class-resource://&lt;class path&gt;/&lt;resource name&gt; </p> 
 <p> E.g.: reflect-class-resource://com.acme.SalesApp/sales.png; (for a sales.png file in the com.acme package, next to the SalesApp class) </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p> </p> 
 <h2 id="TheProviderLayer_StringConverterProvider">String Converter Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_stringconverterprovider.java"></a> The <a href="05-The-Provider-Layer#TheProviderLayer_StringConverterProvider">StringConverterProvider</a> is a <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a> that provides a <a href="05-The-Provider-Layer#TheProviderLayer_StringConverterProvider">StringConverter</a> for a given <a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_info_type_typeinfo.java">TypeInfo</a> and a given (optional) <a href="08-Object-behavior#ObjectBehavior_Format">Format</a> pattern. </p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_generic_stringconverter.java"></a> A <a href="05-The-Provider-Layer#TheProviderLayer_StringConverterProvider">StringConverter</a> converts between a string and a given type. The type of objects and formats of strings are defined by the subclasses of the <a href="05-The-Provider-Layer#TheProviderLayer_StringConverterProvider">StringConverter</a>. <br /> <a href="05-The-Provider-Layer#TheProviderLayer_StringConverterProvider">StringConverter</a>s are often used in <a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_component_tab_form_propertypanel_field_propertyfield.java">PropertyField</a>s or a Table cells. </p> 
 <p> You can append or override custom <a href="05-The-Provider-Layer#TheProviderLayer_StringConverterProvider">StringConverter</a>s by overriding the <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication.getStringConverterProviderClass()</a> method. </p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_stringconverterfactories.java"></a> The <a href="05-The-Provider-Layer#TheProviderLayer_StringConverterProvider">StringConverterProvider</a> provides the following <a href="05-The-Provider-Layer#TheProviderLayer_StringConverterProvider">StringConverter</a>s per default: <br /> <br /> Java Numbers: </p> 
 <ul> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_number_bytestringconverter.java">ByteStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_number_shortstringconverter.java">ShortStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_number_doublestringconverter.java">DoubleStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_number_floatstringconverter.java">FloatStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_number_integerstringconverter.java">IntegerStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_number_longstringconverter.java">LongStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_number_bigdecimalstringconverter.java">BigDecimalStringConverter</a></li> 
  <li><a href="ReferenceName_BigIntegerString">BigIntegerString</a></li> 
 </ul> Java Date &amp; Time: 
 <ul> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_datetime_calendarstringconverter.java">CalendarStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_datetime_datestringconverter.java">DateStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_datetime_localdatetimestringconverter.java">LocalDateTimeStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_datetime_localdatestringconverter.java">LocalDateStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_datetime_localtimestringconverter.java">LocalTimeStringConverter</a></li> 
 </ul> * Other Java Types: 
 <ul> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_other_stringstringconverter.java">StringStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_other_booleanstringconverter.java">BooleanStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_other_characterstringconverter.java">CharacterStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_other_uristringconverter.java">UriStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_other_urlstringconverter.java">UrlStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_other_filestringconverter.java">FileStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_java_other_pathstringconverter.java">PathStringConverter</a></li> 
 </ul> Domain types: 
 <ul> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_domain_enumstringconverter.java">EnumStringConverter</a></li> 
  <li><a href="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_stringconverter_domain_domainobjectstringconverter.java">DomainObjectStringConverter</a></li> 
  <li><a href="ReferenceName_TranslatedStringConverter">TranslatedStringConverter</a></li> 
 </ul> 
 <p></p> 
 <p></p> 
 <p> </p> 
 <h2 id="TheProviderLayer_PropertyFieldProvider">Property Field Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_propertyfieldprovider.java"></a> </p> 
 <p> The <a href="05-The-Provider-Layer#TheProviderLayer_PropertyFieldProvider">PropertyFieldProvider</a> is a <a href="05-The-Provider-Layer#TheProviderLayer_Providers">Provider</a> that creates <a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_component_tab_form_propertypanel_field_propertyfield.java">PropertyField</a>s using <a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_factory_propertyfieldfactory.java">PropertyFieldFactory</a>s. These are configured in the <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a>: </p> 
 <ul> 
  <li><a href="05-The-Provider-Layer#TheProviderLayer_PropertyFieldProvider">PropertyFieldProvider</a> with the <a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_graphicaluserinterfaceapplication.java">GraphicalUserInterfaceApplication.getPropertyFieldProviderClass()</a> method</li> 
  <li><a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_factory_propertyfieldfactory.java">PropertyFieldFactory</a>s with the <a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_graphicaluserinterfaceapplication.java">GraphicalUserInterfaceApplication.getPropertyFieldFactoryClasses()</a> method</li> 
 </ul> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_propertyfieldfactoryclasses.java"></a> The <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a> supports the following <a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_component_tab_form_propertypanel_field_propertyfield.java">PropertyField</a>s: </p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_factory_checkboxfieldfactory.java"></a> </p> 
 <p> <a id="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_factory_checkboxfield.java"></a> </p> 
 <h3 id="TheProviderLayer_PropertyFieldProvider_CheckBoxField">Check Box Field</h3> A 
 <a href="https://en.wikipedia.org/wiki/Checkbox">CheckBox</a>. 
 <p></p> 
 <p> Supports: </p> 
 <ul> 
  <li>Primitive boolean</li> 
  <li><a href="ReferenceName_java.lang.Boolean">java.lang.Boolean</a></li> 
 </ul> 
 <p></p> 
 <p> </p> 
 <p> </p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_factory_datetimefieldfactory.java"></a> </p> 
 <p> <a id="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_factory_datetimefield.java"></a> </p> 
 <h3 id="TheProviderLayer_PropertyFieldProvider_DateTimeField">Date Time Field</h3> A 
 <a href="https://en.wikipedia.org/wiki/Date_picker">Date/Time Picker</a>. 
 <p></p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fieldmode_datetimefieldmodetype.java"></a> Supports: </p> 
 <ul> 
  <li><a href="ReferenceName_java.util.Date">java.util.Date</a></li> 
  <li><a href="ReferenceName_java.util.Calendar">java.util.Calendar</a></li> 
  <li><a href="ReferenceName_java.time.LocalDate">java.time.LocalDate</a></li> 
  <li><a href="ReferenceName_java.time.LocalTime">java.time.LocalTime</a></li> 
  <li><a href="ReferenceName_java.time.LocalDateTime">java.time.LocalDateTime</a></li> 
 </ul> 
 <p></p> 
 <p></p> 
 <p> </p> 
 <p> </p> 
 <p> </p> 
 <p> </p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_factory_textfieldfactory.java"></a> </p> 
 <p> <a id="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_factory_textfield.java"></a> </p> 
 <h3 id="TheProviderLayer_PropertyFieldProvider_TextField">Text Field</h3> A 
 <a href="https://en.wikipedia.org/wiki/Text_box">Text box for one ore more lines.</a>. 
 <p></p> 
 <p> Supports: </p> 
 <ul> 
  <li>All types that are supported by the <a href="05-The-Provider-Layer#TheProviderLayer_StringConverterProvider">StringConverterProvider</a></li> 
 </ul> 
 <p></p> 
 <p></p> 
 <p> You can add custom fields by implementing <a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_component_tab_form_propertypanel_field_propertyfield.java">PropertyField</a> and <a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_layer5provider_properyfield_factory_propertyfieldfactory.java">PropertyFieldFactory</a> and overriding the <a href="ReferenceName_reflect-framework-gui_src_main_java_nth_reflect_fw_gui_graphicaluserinterfaceapplication.java">GraphicalUserInterfaceApplication.getPropertyFieldFactoryClasses()</a>. Look at the existing implementations for inspiration. </p> 
 <p> </p> 
 <p></p> 
 <p> </p> 
 <h2 id="TheProviderLayer_PropertyActionMethodExecutionProvider">Property Action Method Execution Provider</h2> 
 <p> </p> 
 <p> </p> 
 <h2 id="TheProviderLayer_PropertyActionMethodPreHandlerProvider">Property Action Method Pre-Handler Provider</h2> 
 <p> </p> 
 <p> </p> 
 <h2 id="TheProviderLayer_PropertyActionMethodResultHandlerProvider">Property Action Method Result Handler Provider</h2> 
 <p> <a id="ReferenceName_reflect-framework_src_main_java_nth_reflect_fw_layer5provider_actionmethod_resulthandler_actionmethodresulthandlerprovider.java"></a> Processes the <a href="07-Action-Methods#ActionMethods">ActionMethod</a> return value (e.g. displays the results) when the <a href="07-Action-Methods#ActionMethods">ActionMethod</a> is invoked </p> 
 <p> </p> 
 <p></p> 
 <p></p> 
</div>