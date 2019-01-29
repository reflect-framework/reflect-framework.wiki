<div id="content">
 <h1 id="TheProviderLayer">The Provider Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer.java"></a> </p>
 <p> The <a href="05-The-Provider-Layer#TheProviderLayer">ProviderLayer</a> contains <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a> objects that provide generic <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a> capabilities (<a href="cross cutting concerns">cross cutting concerns</a>) to support the higher layers (see <a href="01-The-Reflect-Framework#TheReflectFramework_ArchitectureOfAnReflectApplication">ReflectArchitecture</a>) </p> 
 <p> The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providercontainer.java">ProviderContainer</a> is an <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a> that represents the <a href="05-The-Provider-Layer#TheProviderLayer">ProviderLayer</a> and holds and manages <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a> Objects. </p> 
 <p></p> 
 <p> Note that this layer is the bottom layer (see <a href="01-The-Reflect-Framework#TheReflectFramework_ArchitectureOfAnReflectApplication">ReflectArchitecture</a> ), which means that objects in the upper layers may haved references to <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a>Objects, but not visa versa! </p> 
 <h2 id="TheProviderLayer_ProviderObjects">Provider Objects</h2> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_provider.java"></a> <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a>s are responsible for different <a href="cross cutting concerns">cross cutting concerns</a> within an <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a> such as: </p> 
 <ul> 
  <li>Authorization (see <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_authorization_defaultauthorizationprovider.java">AuthorizationProvider</a>)</li> 
  <li>Validation (see <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_validation_defaultvalidationprovider.java">ValidationProvider</a>)</li> 
  <li>Multi language (see <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a>)</li> 
  <li>Notifications (see <a href="05-The-Provider-Layer#TheProviderLayer_NotificationProvider">NotificationProvider</a>)</li> 
  <li>File path information (see <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">UrlProvider</a>)</li> 
  <li>Object meta information (see <a href="05-The-Provider-Layer#TheProviderLayer_ReflectionProvider">ReflectionProvider</a>)</li> 
  <li>Version information (see <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_about_defaultaboutprovider.java">AboutProvider</a>)</li> 
 </ul> 
 <p> <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a>s may be used by any class within an application. </p> 
 <p> Providers are interfaces and can have multiple implementations (depending on what type of application you are using/writing). Which implementation of each provider needs to be used within an application is defined in the <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a> class. You are free to implement your own <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a> implementation and register it by overwriting one of the <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication.get...ProviderClass()</a> methods </p> 
 <h3 id="TheProviderLayer_ProviderObjects_ProviderConstruction">Provider Construction</h3> 
 <p> <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a>'s are instantiated by the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providercontainer.java">ProviderContainer</a> (see <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a>) <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a>Objects can have references to other <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a>Objects. These objects are injected into the <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a>Objects (see the <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer_ConstructorInjection">ConstructionInjection</a> section. </p> 
 <h3 id="TheProviderLayer_ProviderObjects_ProviderPresentation">Provider Presentation</h3> 
 <p> The methods of <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">Provider</a>Objects are not displayed by the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_GraphicalUserInterfaceController">UserInterfaceController</a>. </p> 
 <h2 id="TheProviderLayer_AuthorizationProvider">Authorization Provider</h2> 
 <p> </p> 
 <p> </p> 
 <p></p> 
 <h2 id="TheProviderLayer_ValidationProvider">Validation Provider</h2> 
 <p> </p> 
 <p> </p> 
 <p></p> 
 <h2 id="TheProviderLayer_LanguageProvider">Language Provider</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_language_languageprovider.java"></a> </p> 
 <p> The <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a> makes multilingual support possible. The <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a> supports the English language by default because it uses the ClassNames, <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>Names and <a href="07-Action-Methods#ActionMethods">ActionMethod</a>names that are used in the code as part of the <a href="http://martinfowler.com/bliki/UbiquitousLanguage.html">Ubiquitous Language</a> (it does not make sense to mix an other language into your code). </p> 
 <h3 id="TheProviderLayer_LanguageProvider_LanguagePropertyFiles">Language property files</h3> 
 <p> Texts for other languages are stored in property files. The name of these files need to be: &lt;application configuration folder&gt;/language_&lt;language_code&gt;.properties </p> Where: 
 <ul> 
  <li> &lt;application configuration folder&gt; These files need to be located at the configuration folder of the application. See PathProvider for more information</li> 
  <li>&lt;Language_code&gt; two letter language code (see java <a href="ReferenceName_Locale">Locale</a>)</li> 
 </ul> 
 <p> The language property files comply to the Java <a href="https://en.wikipedia.org/wiki/.properties">.properties</a> standard and thus contain key value pairs. </p> 
 <ul> 
  <li> The key is an reference to part of the code. Keys have the following format: &lt;packageName&gt;.&lt;classname&gt; or &lt;packageName&gt;.&lt;classname&gt;.&lt;propertyName&gt; or &lt;packageName&gt;.&lt;classname&gt;.&lt;actionMethodName&gt;, followed by .displayname or.description (see examples below)</li> 
  <li>The value is the translated text. Special characters are supported with Unicode (\u 
   <number>
     e.g. \u20AC=€). There are several free tools available to edit .properties file with good Unicode support. 
   </number></li> 
 </ul> 
 <p></p> 
 <p> Examples of key value lines in property files: </p> 
 <ul> 
  <li> com.acme.order.ShoppingCart.displayname=Winkel wagen</li> 
  <li>com.acme.product.ProductService.displayname=Producten</li> 
 </ul> 
 <h3 id="TheProviderLayer_LanguageProvider_GettingTheTranslatedText">Getting the translated text</h3> 
 <p> The <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_GraphicalUserInterfaceController">UserInterfaceController</a> will call the <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a> to try and get the appropriate text from the language property files (depending on the selected language in the graphical user interface). If it can’t find this value it will display the default values (in English) </p> 
 <p> An other way to get a translated text is to inject the <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a> into the object that needs it and use it in your code (see <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer_ConstructorInjection">ConstructionInjection</a>) </p> 
 <ul> 
  <li>TODO CODE EXAMPLE OF VALIDATION TEXTS OR EXCEPTION TEXTS</li> 
  <li>TODO EXPLAIN HOW THE LANGUAGE IS SELECTED</li> 
  <li>TODO HOW TO SET DEFAULT TEXT OTHER THAN DEFAULT</li> 
  <li>TODO EXPLAIN HOW TO GENERATE OR UPDATE LANGUAGE PROPERTY FILES WITH A SPECIAL <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a></li> 
 </ul> 
 <p></p> 
 <p></p> 
 <h2 id="TheProviderLayer_NotificationProvider">Notification Provider</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_notification_notificationprovider.java"></a> </p> 
 <ul> 
  <li>TODO What it does</li> 
  <li>TODO How you can use it (or explain who uses it)</li> 
  <li>TODO Code example</li> 
  <li>TODO How to register a custom ... provider</li> 
 </ul> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="TheProviderLayer_ReflectionProvider">Reflection Provider</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_reflectionprovider.java"></a> The <a href="05-The-Provider-Layer#TheProviderLayer_ReflectionProvider">ReflectionProvider</a> provides information on objects ( <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_info_appinfo_applicationinfo.java">ApplicationInfo</a>), properties ( <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_info_property_propertyinfo.java">PropertyInfo</a>) of <a href="07-Action-Methods#ActionMethods">ActionMethod</a> ( <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_info_actionmethod_actionmethodinfo.java">ActionMethodInfo</a>) using <a href="https://en.wikipedia.org/wiki/Reflection_(computer_programming)">reflection</a>. The <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_GraphicalUserInterfaceController">UserInterfaceController</a> uses this information to know how the user interface should look like and behave. You can use the <a href="05-The-Provider-Layer#TheProviderLayer_ReflectionProvider">ReflectionProvider</a> in your code when you need meta information (See <a href="01-The-Reflect-Framework#TheReflectFramework_DependencyInjectionContainer_ConstructorInjection">ConstructionInjection</a>) TODO Code example </p> 
 <p></p> 
 <h2 id="TheProviderLayer_AboutProvider">About Provider</h2> 
 <p> </p> 
 <p> </p> 
 <p></p> 
 <h2 id="TheProviderLayer_URLProviders">URL Providers</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurlprovider.java"></a> A <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">ClassResourceUrlProvider</a> handles a <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">ClassResourceUrl</a>. </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurl.java"></a> </p> 
 <p> A <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">ClassResourceUrl</a> is a <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_reflecturl.java">ReflectUrl</a> that helps to create a reference to a class resource (See <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_layer5provider_reflection_info_type_testdomainclass.java">Class.getResource(String)</a>) </p> 
 <p> The format of a <a href="05-The-Provider-Layer#TheProviderLayer_URLProviders">ClassResourceUrl</a> is: reflect-class-resource://&lt;class path&gt;/&lt;resource name&gt; </p> 
 <p> E.g.: reflect-class-resource://com.acme.SalesApp/sales.png; (for a sales.png file in the com.acme package, next to the SalesApp class) </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>