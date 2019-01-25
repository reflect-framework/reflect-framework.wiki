<div id="content">
 <h1>Object behavior</h1> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_objectbehavior"></a> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication">ReflectApplication</a>, <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject">ServiceObject</a>s and <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s can have behavior that defines how the objects act or how they are displayed. Behavior can be defined with: </p>
 <ul> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralannotation">BehavioralAnnotation</a>s</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s</li> 
 </ul> 
 <h3>Behavioral Annotations</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralannotation"></a> </p> 
 <p> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralannotation">BehavioralAnnotation</a>s are recognized by the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> and define how <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s, <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>s or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>s behave (how they act and how they are displayed). </p> 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralannotation">BehavioralAnnotation</a>s are normally located before the declaration of the member: 
 <ul> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralannotation">BehavioralAnnotation</a>s for a class: are located before the class key word </li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralannotation">BehavioralAnnotation</a>s for a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>: are located before the getter method of a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a></li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralannotation">BehavioralAnnotation</a>s for an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>: are located before the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a></li> 
 </ul> 
 <p></p> 
 <p></p> 
 <h3>Behavioral Methods</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod"></a> </p> 
 <p> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s are recognized by the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> and dynamically define how <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s, <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>s or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>s behave (how they act and how they displayed). The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> will call these <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s when the user interface is updated to get the current behavioral values depending on the state of the object (property values) </p> 
 <h3>Behavioral Method Convention</h3> 
 <ul> 
  <li>Syntax: &lt;memberName&gt;&lt;behaviourName&gt;<br /> &lt;memberName&gt;= can be a <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_layer5provider_reflection_info_type_testdomainclass">Class</a>Name, a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> Name or a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>Name<br /> &lt;behaviourName&gt;= A behavior like FontIcon, Hidden, Disabled, Validation, etc</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s do NOT have any parameters</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s ALWAYS return a value (see <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod.returnType()</a> of the different implementations</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s are public</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s are not static</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s are normally located after the declaration of the member:</li> 
  <ul> 
   <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s for classes: are located after the constructors </li> 
   <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s for <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>: are located after the getter and setter methods of the properties</li> 
   <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_behavioralmethod">BehavioralMethod</a>s for <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>: are located after the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a></li> 
  </ul> 
 </ul> 
 <p></p> 
 <p></p> 
 <h2>Display Name</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_displayname_displaynamemodel"></a> </p> 
 <p> The <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_layer5provider_reflection_info_type_testdomainclass">Class</a>Names, <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> names and <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>Names are part of the <a href="http://martinfowler.com/bliki/UbiquitousLanguage.html">ubiquitous language</a> (in terms both understand by users and developers). The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> therefore displays the same names as used in the program code. </p> 
 <h3>DisplayName Default</h3> 
 <p> <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_layer5provider_reflection_info_type_testdomainclass">Class</a> names, <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> names and <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> names in the <a href="https://en.wikipedia.org/wiki/Codebase">codebase</a> use names such as OrderService, orderLines, addOrderLine (using no spaces, <a href="https://nl.wikipedia.org/wiki/CamelCase">camelCase</a> and no special characters). If the user is a an human, more user friendly names are needed such as “Orders” “Order lines” and “Add order line”. This format is called the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_displayname_displayname">DisplayName</a>. The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> will automatically convert the names used in the code to a human readable format (<a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_displayname_displayname">DisplayName</a>) when needed. </p> 
 <p> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> supports DisplayNames for multiple languages. The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_language_defaultlanguageprovider">LanguageProvider</a> is used to get the default displayNames from a language specific property files. For more information see <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_language_defaultlanguageprovider">LanguageProvider</a>. </p> 
 <h3>DisplayName Annotation</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_displayname_displayname"></a> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> will automatically convert the names used in the program code to a human readable English format by default. In some cases the default <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_displayname_displayname">DisplayName</a> does not suffice, in example when: </p> 
 <ul> 
  <li>A different use of capital case is needed</li> 
  <li>Special characters are needed that can not be used in the code</li> 
  <li>The plural form of the default displayName of a ServiceObject is incorrect</li> 
 </ul> 
 <p> In these cases you can override the English default text with the language property file or with a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_displayname_displayname">DisplayName</a> annotation, The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_displayname_displayname">DisplayName</a> annotation is placed: </p> 
 <ul> 
  <li>before the class keyword</li> 
  <li>before the getter method of a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a></li> 
  <li>or before a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a></li> 
 </ul> 
 <p></p> TODO EXAMPLE ACMEWebShop 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>Description</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_description_descriptionmodel"></a> </p> 
 <p> Each <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> can have a text to explain the class member in more detail. This <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_description_descriptionmodel">DescriptionModel</a> is often displayed in a graphical user interface as <a href="https://en.wikipedia.org/wiki/Tooltip">tooltip</a> or can be used by most <a href="https://en.wikipedia.org/wiki/Computer_accessibility">accessibility tools (e.g. for blind people)</a> when the user hovers over the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> (menu item) or icon </p> 
 <h3>Description Default</h3> 
 <p> By default the description is the same as the default <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_displayname_displayname">DisplayName</a>, therefore it is recommended to override the default value where needed. You can override the default value by by adding the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_description_description">Description</a> in the language property files (see <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_language_defaultlanguageprovider">LanguageProvider</a>) or by adding a description annotation. </p> 
 <h3>Description Annotation</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_description_description"></a> </p> 
 <p> You can override the default description value for the English language, by putting the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_description_description">Description</a> annotation before the getter method of a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or before an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> </p> TODO EXAMPLE 
 <p> Note that the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_description_description">Description</a> annotation is intended for the English language only. Use the Description default if you want to use multiple languages </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>Title</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_title_titlemodel"></a> </p> 
 <p> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s that have identity (entities) need to have a dynamic title that help users to distinguish objects of the same type (e.g. Type customer versus “John Doe”). This title should exist of all the properties that identify the object. The title is therefore dynamic: it changes when the value of these properties change. </p> 
 <p> In example: The title of a customer could be a customer number, followed by the given name, followed by the family name. If the customer changes it’s name, than so does the title (but not its identity) </p> 
 <h3>Title Default</h3> 
 <p> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> provides a default title based on the properties that are normally displayed in tables. This is a best guess. It is therefore recommended to always implement the toString method. </p> 
 <h3>Title (toString) method</h3> 
 <p> You can define the title by overriding the the toString() method of your <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> </p> 
 <p> (TODO example with Customer toString and TitleBuilder) </p> 
 <h3>Title builder</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_generic_util_titlebuilder"></a> </p> 
 <p> Often a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> can be identified by a single property. The toString() method can than simply return this property value to return the title. </p> 
 <p> In other cases a DomainObject is identified by multiple property values. In this case it is recommended to use the TitleBuilder. The TitleBuilder can be compared with a StringBuilder, but has some additional functionality such as: </p> 
 <ul> 
  <li>The “append” methods will append a separator and a given value. You can use the default separator (a comma and a space) or use an “append” method where you pass the separator as a first parameter followed by the value.</li> 
  <li>The “contact” methods will append a given value without a separator</li> 
  <li>Both “append” and “contact” methods will ignore null values or reference objects that do not have a toString implementation</li> 
  <li>Both “append” and “contact” methods have methods where you can specify format values (e.g. date, time and numbers)</li> 
  <li>Enumeration values will be translated to a readable format</li> 
 </ul> 
 <p></p> TODO example 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>FontIcon</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticonmodelfactory"></a> </p> 
 <p> <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject">ServiceObject</a>s ,<a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s and <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>s can have <a href="https://www.sitepoint.com/introduction-icon-fonts-font-awesome-icomoon/">FontIcons</a> that are displayed in graphical user interfaces. These icons help the user to quickly identify what they are looking at. </p> 
 <p> <a href="https://www.sitepoint.com/introduction-icon-fonts-font-awesome-icomoon/">Fonticons</a> have become very popular in graphical user interface design. ApplicationIcon fonts are just fonts. However, instead of containing letters or numbers, they contain symbols and glyphs that can be used in a graphical user interface. Advantages of font icons over <a href="https://en.wikipedia.org/wiki/Image_file_formats#Raster_formats">raster format files</a>: </p> 
 <ul> 
  <li>Browsers are usually faster in rendering fonts than loading image files. </li> 
  <li>Fonts Icons are <a href="https://en.wikipedia.org/wiki/Vector_graphics">vector graphics</a>, so they scale well at any size.</li> 
  <li>As font icons are text characters, all icons can be styled in the same way (size, color, shadow, etc)</li> 
 </ul> 
 <p></p> 
 <p> There are many free font icons that you can use in your application (e.g. download or include with a build tool like <a href="https://maven.apache.org/">Maven</a>). Examples of free ApplicationIcon fonts are: </p> 
 <ul> 
  <li><a href="https://material.io/tools/icons/">Google Material Icons</a></li> 
  <li><a href="https://fontawesome.com">Font Awesome</a></li> 
  <li><a href="https://speckyboy.com/free-icon-fonts/">and many more...</a></li> 
 </ul> 
 <p></p> 
 <p> There are free online tools to create your own icon font, e.g by: importing from icons from their (free) database, other (free) icon fonts or <a href="https://en.wikipedia.org/wiki/Scalable_Vector_Graphics"> XML-based vector image format (SVG)</a> from other (free) web sites. Example of web site that help you build your icon font are: </p> 
 <ul> 
  <li><a href="http://fontastic.me">Fontastic</a></li> 
  <li><a href="https://icomoon.io">Icomoon</a></li> 
  <li><a href="https://www.flaticon.com">FlatIcon</a></li> 
 </ul> 
 <p></p> Note that the icon is also linked to the 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_description_description">Description</a> of that class so that it can be displayed as a 
 <a href="https://en.wikipedia.org/wiki/Tooltip">tooltip</a> or can be used by most 
 <a href="https://en.wikipedia.org/wiki/Computer_accessibility">accessibility tools (e.g. for blind people)</a> when the user hovers over the icon. 
 <h3>FontIcon Default</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticonnourlmodel"></a> </p> 
 <p> The default is no <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticon">FontIcon</a> </p> 
 <p></p> 
 <p></p> 
 <h3>FontIcon Annotation</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticon"></a> </p> 
 <p> You can define the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticon">FontIcon</a> by placing an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticon">FontIcon</a> annotation before the class key word of the <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject">ServiceObject</a> or the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> or before the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>. </p> 
 <p> Syntax: <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticon">FontIcon</a>(String fontIconUrl) </p> 
 <p> Parameter fontIconUrl: See <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_fonticon_fonticonurl">FontIconUrl</a> </p> 
 <p></p> 
 <p></p> 
 <h3>FontIcon Method</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticonmethod"></a> </p> 
 <p> Instead of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticon">FontIcon</a> annotation you can also define the icon with a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticonmethod">FontIconMethod</a>. This allows you to change the icon dynamically during runtime, based on the object state (e.g. when the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> Person is a male or female). </p> 
 <p> Syntax: public string &lt;className or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>Name&gt;FontIcon() </p> The return value must be an 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_fonticon_fonticonurl">FontIconUrl</a>. TODO EXAMPLE customer male or female icon 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>ApplicationIcon</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_applicationicon_applicationiconmodelfactory"></a> </p> 
 <p> With a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_applicationicon_applicationicon">ApplicationIcon</a> the graphical user interface of a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication">ReflectApplication</a> can easily be identified by the user. This icon is a file that contains an image. The type, size and depends on the type(platforms) of your application. In example: </p> 
 <ul> 
  <li><a href="https://docs.oracle.com/javase/8/javafx/api/javafx/stage/Stage.html#getIcons--">Icon requirements for JavaFX (desktop) applications</a></li> 
  <li><a href="https://developer.android.com/studio/write/image-asset-studio">Icon requirements for Android (mobile) applications</a></li> 
  <li><a href="https://en.m.wikipedia.org/wiki/Favicon">Icon requirements for Web applications</a></li> 
 </ul> 
 <p></p> 
 <h3>ApplicationIcon Default</h3> 
 <p> The default is no <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_applicationicon_applicationicon">ApplicationIcon</a> </p> 
 <h3>ApplicationIcon Annotation</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_applicationicon_applicationicon"></a> </p> 
 <p> You can define the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_applicationicon_applicationicon">ApplicationIcon</a> by placing an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticon">FontIcon</a> annotation before the “class” of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication">ReflectApplication</a>. </p> 
 <p> Syntax: <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_applicationicon_applicationicon">ApplicationIcon</a>(String iconURL) </p> 
 <p> Parameter iconURI: a URL to a image file. Best practice is to put the icon file in the package of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication">ReflectApplication</a> class and refer to it using a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurl">ClassResourceUrl</a>. TODO: example. </p> 
 <p></p> 
 <p></p> 
 <h3>ApplicationIcon Method</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_applicationicon_applicationiconmethod"></a> </p> 
 <p> Instead of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fonticon_fonticon">FontIcon</a> annotation you can also define the icon with a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_applicationicon_applicationiconmethod">ApplicationIconMethod</a>. This allows you to change the icon dynamically during runtime, based on state (e.g. when the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> Person is a male or female). </p> 
 <p> Syntax: public string &lt;ApplicationClassName&gt;ApplicationIcon() </p> The return value must be an a URL to the 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_applicationicon_applicationicon">ApplicationIcon</a> file, e.g. a 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_url_classresource_classresourceurl">ClassResourceUrl</a>. TODO EXAMPLE of a changing application icon 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>Hidden</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_hidden_hiddenmodelfactory"></a> A <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is visible on the user interface by default,but in some cases you may want to hide them, e.g.: </p> 
 <ul> 
  <li>Because not all information needs to be displayed in the user interface (e.g. a database id key or version number for optimistic locking)</li> 
  <li>Because you want to limit the number of visible properties in a table (e.g. to limit the number of columns in a table to prevent the table to become cluttered with to much information)</li> 
  <li>Depending on the state of a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> you do not want to display Irrelevant information</li> 
  <li>Depending on the state of a domain object you do not want a user to activate an action method (e.g. hide an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> “submit” once the domainObject already is submitted)</li> 
  <li>Because a user is not authorized to see a property value</li> 
  <li>Because a user is not authorized to activate an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a></li> 
 </ul> 
 <h3>Hidden Annotation</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_hidden_hidden"></a> </p> 
 <p> You can hide a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> by putting the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_hidden_hidden">Hidden</a> annotation before the getter method or you can hide an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> by putting the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_hidden_hidden">Hidden</a> annotation before the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>. </p> 
 <p> Syntax: @Hidden(propertyHiddenFor, exceptForRoles) </p> 
 <p> Parameters: </p> 
 <ul> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_hidden_hidden">propertyHiddenFor()</a>: optional and for properties only: to indicate if the property should be hidden in <a href="#reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_tab_form_formtab">FormTab</a>s, <a href="#reflect_reflect-for-vaadin_src_main_java_nth_reflect_ui_vaadin_tab_table_tabletab">TableTab</a>s or both (hidden for both is default).</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_hidden_hidden">exceptForRoleNames()</a> : optional comma separated string of user roles that are allowed to see the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a></li> 
 </ul> 
 <p></p> TODO EXAMPLE 
 <p></p> 
 <p></p> 
 <h3>Hidden Method</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_hidden_hiddenmethod"></a> </p> 
 <p> You can hide a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">DomainObjectActionMethod</a> depending on the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> state (the value of its properties), with an ...Hidden method. If you have a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_hidden_hidden">Hidden</a> annotation and a ...Hidden method, both need to be true in order to hide the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>. </p> 
 <p> Note that you can not change the visibility with a ...Hidden method for <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> in a <a href="#reflect_reflect-for-vaadin_src_main_java_nth_reflect_ui_vaadin_tab_table_tabletab">TableTab</a>! </p> 
 <p> Syntax: public boolean &lt;property name or actionMethodName&amp;gtHidden;() </p> 
 <p> ReturnValue: a boolean that is true if the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> needs to be hidden </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>Disabled</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_disabled_disabledmodelfactory"></a> </p> 
 <p> A <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is enabled on the user interface by default, but in some cases you may want to disable them. If something is disabled they are grayed out on the user interface. Disabled properties can not be edited (read only) and disabled <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>s can not be invoked. </p> 
 <p> You may want to disable items when: </p> 
 <ul> 
  <li>Not all properties need to be editable on the user interface but the code might need a setter method to set the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>value when the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> is created from the database</li> 
  <li>Depending on the state of a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> you do not want the user to edit certain <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a></li> 
  <li>Depending on the state of a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> you do not want a user to invoke an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> (e.g. prevent invoking <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> “submit” once the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> already is submitted)</li> 
  <li>Because a user is not authorized to edit a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> Value</li> 
 </ul> 
 <p></p> 
 <p> Important note: If an user is not authorized to change a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or call an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> it is best to hide the method or property instead of disabling it. In general you do not want to confuse users (clutter the user interface) with options that they are not allowed to use anyway. Disabled <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>s <a href="https://axesslab.com/disabled-buttons-suck/">have a bad impact on usability</a>. </p> 
 <h3>Disabled Annotation</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_disabled_disabled"></a> </p> 
 <p> You can disable a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> by putting the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_disabled_disabled">Disabled</a> annotation before the getter method or you can disable an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> by putting the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_disabled_disabled">Disabled</a> annotation before the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>. </p> 
 <p> Syntax: @Disabled(exceptForRoles) </p> 
 <p> Parameter: <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_hidden_hidden">exceptForRoleNames()</a>: optional comma separated string of user roles that are allowed to edit the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or invoke a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> </p> TODO EXAMPLE 
 <p></p> 
 <p></p> 
 <h3>Disabled Method</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_disabled_disabledmethod"></a> </p> 
 <p> You can disable a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">DomainObjectActionMethod</a> depending on the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> state (the value of its properties). </p> 
 <p> If you have a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_disabled_disabled">Disabled</a> annotation and a disabled method, only one needs to be true in order to disable the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>. </p> 
 <p> Syntax: public boolean &lt;property name or actionMethodName&gt;Disabled() </p> 
 <p> ReturnValue: a boolean that is true if the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> needs to be disabled </p> 
 <p></p> 
 <p></p> 
 <h3>Disabled Annotation and Disabled Method</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_disabled_disabledormodel"></a> If the code has both a &quot;disabled annotation&quot; and a &quot;disabled method&quot;, the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> work will disable the item when on of them is true (if the user is not authorized by the definition of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_disabled_disabled">Disabled</a> annotation OR if the disabled method returns true). </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>Order</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_order_order"></a> </p> 
 <p> The order in which the class members (<a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> and <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>) are displayed is defined with the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_order_order">Order</a> annotation. Note that the order of class members can not be changed during runtime. </p> 
 <p> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_order_order">Order</a> annotation can be added before the getter method of a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> or before an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>. Both <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> and <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>s are ordered separately but use the same annotation. </p> 
 <p> Syntax: @Order(double sequenceNumber) </p> 
 <p> The sequenceNumber of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_order_order">Order</a> annotation determines the position of the class member. The class member with the lowest sequenceNumber will be shown first, a higher sequenceNumber later. Class members that are not annotated will be shown last. </p> It is recommended to use an interval (of let's say 10) between the sequenceNumbers so that you do not have to renumber all the existing 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_order_order">Order</a> annotations every time you add a new class member in between. Otherwise you can always fall back on using decimals (e.g. 1.5 or 10.25). 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>Format</h2> 
 <p> </p> 
 <p> </p> 
 <p></p> 
 <h2>Field Mode</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fieldmode_textfieldmode"></a> </p> 
 <p> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s are rendered by the user interface layer as fields when a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> is displayed in a <a href="#reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_tab_form_formtab">FormTab</a>. The <a href="#reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_tab_form_formtab">FormTab</a> will determine in what type of field these <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>s are displayed (textbox, combobox, etc). When the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> is a String, you can select an alternative field type using the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fieldmode_textfieldmode">TextFieldMode</a> annotation. The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fieldmode_textfieldmode">TextFieldMode</a> annotation needs to be put before the getter method of a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>. Note that the format can not be changed during runtime. </p> 
 <p> Syntax: @TextFieldMode(FieldModeType mode) </p> 
 <p> Examples of alternative <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fieldmode_fieldmodetype">FieldModeType</a>s: </p> 
 <ul> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fieldmode_fieldmodetype">FieldModeType.TEXT_AREA</a>: renders a text field to edit a string with multiple lines</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fieldmode_fieldmodetype">FieldModeType.PASSWORD</a>: renders a field to edit a password string (obscuring the input so that other users can not read the secret password)</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_fieldmode_fieldmodetype">FieldModeType.RICH_TEXT_AREA</a>: renders a field to edit a string, with formatting options such as bold, underline, italic,etc...)</li> 
 </ul> 
 <p></p> 
 <p> </p> 
 <p></p> 
 <p></p> 
 <h2>Execution Mode</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmode"></a> </p> 
 <p> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>s can be annotated, so that the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_userinterfacecontroller">UserInterfaceController</a> knows how the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> needs to be invoked after the user has clicked on the corresponding menu item. Note that the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmode">ExecutionMode</a> can not be changed during runtime. </p> 
 <p> Syntax: @ExecutionMode(<a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmodetype">ExecutionModeType</a> mode) </p> 
 <p> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmodetype">ExecutionModeType</a>: </p> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmodetype"></a> </p> 
 <ul> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmodetype">ExecutionModeType.EXECUTE_METHOD_DIRECTLY</a> : executes the method directly without user intervention</li> 
  <li><a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmodetype">ExecutionModeType.EXECUTE_METHOD_AFTER_CONFORMATION</a>: the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_userinterfacecontroller">UserInterfaceController</a> opens a confirmation dialog. The method is executed after the user activates the confirmation button. The method is NOT executed when the user cancels the confirmation dialog.</li> 
  <li> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmodetype">ExecutionModeType.EDIT_PARAMETER_THEN_EXECUTE_METHOD_OR_CANCEL</a>: the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_userinterfacecontroller">UserInterfaceController</a> opens a form on a new tab, so that the user can modify (edit) the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>. The method is executed with the edited <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> as the method parameter, when the user clicks the confirmation button on the button bar. The method is NOT executed when the user clicks on cancel in the bottom bar.</li> 
 </ul> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>Parameter RandomGenerator</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_parameterfactory_parameterfactorymodelfactory"></a> </p> 
 <p> The parameter factory allows you to create an object for an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>. This object can then be edited by the user (depending how the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is annotated, see <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmode">ExecutionMode</a> annotation) after which it is passed as method parameter when the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is invoked. </p> 
 <p> The <a href="#reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_mainmenu_mainmenu">MainMenu</a> will display all <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>s of all registered <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject">ServiceObject</a>s that can directly be executed (without the need of an opened <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>). This means that only <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>s that either have no method parameter or have an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_parameterfactory_parameterfactory">ParameterFactory</a> are displayed as menu items in the <a href="#reflect_reflect-graphical-user-interface_src_main_java_nth_reflect_fw_gui_component_mainmenu_mainmenu">MainMenu</a>. </p> 
 <p> </p> 
 <h3>ParameterFactory Annotation</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_parameterfactory_parameterfactory"></a> </p> 
 <p> When adding the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_parameterfactory_parameterfactory">ParameterFactory</a> Annotation before an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>, the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_userinterfacecontroller">UserInterfaceController</a> know's it is allowed to try to instantiate a new DomainObject. This <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> can then be edited by the user (depending how the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is annotated, see <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmode">ExecutionMode</a>) after which it is passed as method parameter when the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is invoked. </p> 
 <p> Note that the method parameter (a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>) can only be instantiated by an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_parameterfactory_parameterfactory">ParameterFactory</a> annotation if it has a public constructor without parameters. If not use the ...ParameterFactory method. </p> 
 <p> Syntax: </p> 
 <p></p> 
 <p></p> 
 <h3>ParameterFactory Method</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_parameterfactory_parameterfactorymethod"></a> </p> 
 <p> When adding the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_parameterfactory_parameterfactory">ParameterFactory</a> method (normally located after an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a>), the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_userinterfacecontroller">UserInterfaceController</a> will first get a new <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> from the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_parameterfactory_parameterfactorymethod">ParameterFactoryMethod</a>. This object can then be edited by the user (depending how the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is annotated, see <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmode">ExecutionMode</a>) after which it is passed as method parameter when the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is invoked. </p> 
 <p> Syntax: public&lt;domainObject type&gt; prameterFactory&lt;actionMethodName&gt;() </p> 
 <p> TODO EXAMPLE OF ordersWithinPeriod METHOD </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2>Validation</h2> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_validation_validationmethodfactory"></a> </p> 
 <p> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_userinterfacecontroller">UserInterfaceController</a> sometimes let’s the user edit an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> before it is passed as an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> parameter (depending on how the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is annotated, see <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_executionmode_executionmode">ExecutionMode</a>). The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_userinterfacecontroller">UserInterfaceController</a> then validates the edited <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> using the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_validation_defaultvalidationprovider">ValidationProvider</a> before the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectactionmethod">ActionMethod</a> is called.The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_validation_defaultvalidationprovider">ValidationProvider</a> will use validation annotations and validation methods that are located in the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s them selves to validate the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s. </p> 
 <h3>Validation annotations</h3> 
 <p> A <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>s can be validated by putting validation annotations before the getter method of a property. The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework">ReflectFramework</a> uses the JSR303 complient Apache BVal library for validation. Please read the BVal documentation on how to annotate the getter methods of the properties. </p> 
 <h3>Validation methods</h3> 
 <p> </p> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_validation_validationmethod"></a> </p> 
 <p> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s and <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>s can also be validated with <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_reflection_behavior_validation_validationmethod">ValidationMethod</a>s located in the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a> so that you can do more complicated validation using code. </p> 
 <p> ValidationMethods conventions: </p> 
 <ul> 
  <li>Syntax: public <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_validation_validationviolations">ValidationViolations</a> &lt;<a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a>Name&gt;&lt;constraint name&gt;Validation.<br /> E.g. for a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobjectproperty">DomainObjectProperty</a> startDate: public <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_validation_validationviolations">ValidationViolations</a> startDateAfterTodayValidation()<br /> E.g. for business rule custommerUnique: public <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_validation_validationviolations">ValidationViolations</a> customerUniqueValidation()</li> 
  <li>Method may not have a method parameter</li> 
  <li>Method must return a ValidationViolation</li> 
  <li>Method must be public</li> 
  <li>Method may not be static</li> 
  <li>May not change the state of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a></li> 
 </ul> TODO code example TODO EXPLAIN 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_validation_validationviolations">ValidationViolations</a> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>