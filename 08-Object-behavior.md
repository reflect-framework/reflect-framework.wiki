<div id="content">
 <h1 id="ObjectBehavior">Object behavior</h1> 
 <p><a id="Reference_ObjectBehavior"></a> The <a href="01-The-Introspect-Framework#TheIntrospectFramework_TheIntrospectApplication">IntrospectApplication</a>, <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a>s and <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s can have behavior that defines how the objects act or how they are displayed. Behavior can be defined with: </p>
 <ul> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralAnnotations">BehavioralAnnotation</a>s</li> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s</li> 
 </ul> 
 <h3 id="ObjectBehavior_BehavioralAnnotations">Behavioral Annotations</h3> 
 <p> </p>
 <p><a id="Reference_BehavioralAnnotation"></a> </p>
 <p> <a href="08-Object-behavior#ObjectBehavior_BehavioralAnnotations">BehavioralAnnotation</a>s are recognized by the <a href="01-The-Introspect-Framework">IntrospectFramework</a> and define how <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s, <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>s or <a href="07-Action-Methods">ActionMethod</a>s behave (how they act and how they displayed). </p> 
 <a href="08-Object-behavior#ObjectBehavior_BehavioralAnnotations">BehavioralAnnotation</a>s are normally located before the declaration of the member: 
 <ul> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralAnnotations">BehavioralAnnotation</a>s for a class: is located before the class key word </li> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralAnnotations">BehavioralAnnotation</a>s for a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>: is located before the getter method of a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a></li> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralAnnotations">BehavioralAnnotation</a>s for an <a href="07-Action-Methods">ActionMethod</a>: is located before the <a href="07-Action-Methods">ActionMethod</a></li> 
 </ul> 
 <p></p> 
 <p></p> 
 <h3 id="ObjectBehavior_BehavioralMethods">Behavioral Methods</h3> 
 <p> </p>
 <p><a id="Reference_BehavioralMethod"></a> </p>
 <p> <a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s are recognized by the <a href="01-The-Introspect-Framework">IntrospectFramework</a> and dynamically define how <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s, <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>s or <a href="07-Action-Methods">ActionMethod</a>s behave (how they act and how they displayed). Dynamic means that the behavior can change over time, depending on the state of the object (property values). </p> 
 <h3 id="ObjectBehavior_BehavioralMethodConvention">Behavioral Method Convention</h3> 
 <ul> 
  <li>Syntax: &lt;memberName&gt;&lt;behaviourName&gt;<br /> &lt;memberName&gt;= can be a <a>Class</a>Name, a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> Name or a <a href="07-Action-Methods">ActionMethod</a>Name<br /> &lt;behaviourName&gt;= A behavior like Icon, Hidden, Disabled, Validation, etc </li> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s do NOT have any parameters</li> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s ALWAYS return a value (see <a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod.returnType()</a> of the different implementations</li> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s are public</li> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s are not static</li> 
  <li><a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s are normally located after the declaration of the member:</li> 
  <ul> 
   <li><a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s for classes: are located after the constructors </li> 
   <li><a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s for <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>: are located after the getter and setter methods of the properties</li> 
   <li><a href="08-Object-behavior#ObjectBehavior_BehavioralMethods">BehavioralMethod</a>s for <a href="07-Action-Methods">ActionMethod</a>: are located after the <a href="07-Action-Methods">ActionMethod</a></li> 
  </ul> 
 </ul> 
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_DisplayName">Display Name</h2> 
 <p> </p>
 <p><a id="Reference_DisplayNameModel"></a> </p>
 <p> The <a>Class</a>Names, <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>Names and <a href="07-Action-Methods">ActionMethod</a>Names are part of the <a href="http://martinfowler.com/bliki/UbiquitousLanguage.html">ubiquitous language</a> (in terms both understand by users and developers) and should therefore match both the code and user interface. </p> 
 <h3 id="ObjectBehavior_DisplayName_DisplayNameDefault">DisplayName Default</h3> 
 <p> <a>Class</a>Names, <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>Names and <a href="07-Action-Methods">ActionMethod</a>Names in the <a href="https://en.wikipedia.org/wiki/Codebase">codebase</a> use names such as OrderService, orderLines, addOrderLine (using no spaces, <a href="https://nl.wikipedia.org/wiki/CamelCase">camelCase</a> and no special characters). If the user is a an human, more user friendly names are needed such as “Orders” “Order lines” and “Add order line”. This format is called the <a href="08-Object-behavior#ObjectBehavior_DisplayName_DisplayNameAnnotation">DisplayName</a>. The <a href="01-The-Introspect-Framework">IntrospectFramework</a> will automatically convert the names used in the code to a human readable format (<a href="08-Object-behavior#ObjectBehavior_DisplayName_DisplayNameAnnotation">DisplayName</a>) when needed. </p> 
 <p> The <a href="01-The-Introspect-Framework">IntrospectFramework</a> supports DisplayNames for multiple languages. The <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a> is used to get the default displayNames from a language specific property files. For more information see <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a>. </p> 
 <h3 id="ObjectBehavior_DisplayName_DisplayNameAnnotation">DisplayName Annotation</h3> 
 <p> </p>
 <p><a id="Reference_DisplayName"></a> In some cases the default <a href="08-Object-behavior#ObjectBehavior_DisplayName_DisplayNameAnnotation">DisplayName</a> does not suffice, in example when: </p>
 <ul> 
  <li>A different use of capital case is needed</li> 
  <li>Special characters are needed that can not be used in the code</li> 
  <li>The plural form of the default displayName of a ServiceObject is incorrect</li> 
 </ul> 
 <p> In these cases you can use the <a href="08-Object-behavior#ObjectBehavior_DisplayName_DisplayNameAnnotation">DisplayName</a> annotation before the class keyword, before the getter method of a property or before the ActionMethod. </p> TODO EXAMPLE ACMEWebShop 
 <p> Note that the <a href="08-Object-behavior#ObjectBehavior_DisplayName_DisplayNameAnnotation">DisplayName</a> annotation is intended for the English language only. Use the Description default if you want to use multiple languages </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_Description">Description</h2> 
 <p> </p>
 <p><a id="Reference_DescriptionModel"></a> </p>
 <p> Each <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods">ActionMethod</a> can have a text to explain the class member in more detail. This description is often displayed in a graphical user interface when the user hovers over the property or action menu. </p> 
 <h3 id="ObjectBehavior_Description_DescriptionDefault">Description Default</h3> 
 <p> By default the description is the same as the default <a href="08-Object-behavior#ObjectBehavior_DisplayName_DisplayNameAnnotation">DisplayName</a>, therefore it is recommended to override the default value where needed. You can override the default value by defining the description in the language property files (see <a href="05-The-Provider-Layer#TheProviderLayer_LanguageProvider">LanguageProvider</a>) or by adding a description annotation. </p> 
 <h3 id="ObjectBehavior_Description_DescriptionAnnotation">Description Annotation</h3> 
 <p> </p>
 <p><a id="Reference_Description"></a> </p>
 <p> You can override the default description value for the English language, by putting the <a href="08-Object-behavior#ObjectBehavior_Description_DescriptionAnnotation">Description</a> annotation before the getter method of a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or before an <a href="07-Action-Methods">ActionMethod</a> </p> TODO EXAMPLE 
 <p> Note that the <a href="08-Object-behavior#ObjectBehavior_Description_DescriptionAnnotation">Description</a> annotation is intended for the English language only. Use the Description default if you want to use multiple languages </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_Title">Title</h2> 
 <p> </p>
 <p><a id="Reference_TitleModel"></a> </p>
 <p> <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s that have identity (entities) need to have a dynamic title that help users to distinguish objects of the same type (e.g. Type customer versus “John Doe”). This title should exist of all the properties that identify the object. The title is therefore dynamic: it changes when the value of these properties change. </p> 
 <p> In example: The title of a customer could be a customer number, followed by the given name, followed by the family name. If the customer changes it’s name, than so does the title (but not its identity) </p> 
 <h3 id="ObjectBehavior_Title_TitleDefault">Title Default</h3> 
 <p> The <a href="01-The-Introspect-Framework">IntrospectFramework</a> provides a default title based on the properties that are normally displayed in tables. This is a best guess. It is therefore recommended to always implement the toString method. </p> 
 <h3 id="ObjectBehavior_Title_TitletoStringMethod">Title (toString) method</h3> 
 <p> You can define the title by overriding the the toString() method of your <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> </p> 
 <p> (TODO example with Customer toString and TitleBuilder) </p> 
 <h3 id="ObjectBehavior_Title_TitleBuilder">Title builder</h3> 
 <p> </p>
 <p><a id="Reference_TitleBuilder"></a> </p>
 <p> Often a <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> can be identified by a single property. The toString() method can than simply return this property value to return the title. </p> 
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
 <h2 id="ObjectBehavior_Icon">Icon</h2> 
 <p> </p>
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_Hidden">Hidden</h2> 
 <p> </p>
 <p><a id="Reference_HiddenModelFactory"></a> A <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods">ActionMethod</a> is visible on the user interface by default,but in some cases you may want to hide them, e.g.: </p>
 <ul> 
  <li>Because not all information needs to be displayed in the user interface (e.g. a database id key or version number for optimistic locking)</li> 
  <li>Because you want to limit the number of visible properties in a table (e.g. to limit the number of columns in a table to prevent the table to become cluttered with to much information)</li> 
  <li>Depending on the state of a <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> you do not want to display Irrelevant information</li> 
  <li>Depending on the state of a domain object you do not want a user to activate an action method (e.g. hide an <a href="07-Action-Methods">ActionMethod</a> “submit” once the domainObject already is submitted)</li> 
  <li>Because a user is not authorized to see a property value</li> 
  <li>Because a user is not authorized to activate an <a href="07-Action-Methods">ActionMethod</a></li> 
 </ul> 
 <h3 id="ObjectBehavior_Hidden_HiddenAnnotation">Hidden Annotation</h3> 
 <p> </p>
 <p><a id="Reference_Hidden"></a> </p>
 <p> You can hide a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> by putting the <a href="08-Object-behavior#ObjectBehavior_Hidden_HiddenAnnotation">Hidden</a> annotation before the getter method or you can hide an <a href="07-Action-Methods">ActionMethod</a> by putting the <a href="08-Object-behavior#ObjectBehavior_Hidden_HiddenAnnotation">Hidden</a> annotation before the <a href="07-Action-Methods">ActionMethod</a>. </p> 
 <p> Syntax: @Hidden(propertyHiddenFor, exceptForRoles) </p> 
 <p> Parameters: </p> 
 <ul> 
  <li><a>propertyHiddenFor()</a>: optional and for properties only: to indicate if the property should be hidden in <a>FormView</a>s, <a>TableView</a>s or both (hidden for both is default).</li> 
  <li><a>exceptForRoleNames()</a> : optional comma separated string of user roles that are allowed to see the <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods">ActionMethod</a></li> 
 </ul> 
 <p></p> TODO EXAMPLE 
 <p></p> 
 <p></p> 
 <h3 id="ObjectBehavior_Hidden_HiddenMethod">Hidden Method</h3> 
 <p> </p>
 <p><a id="Reference_HiddenMethod"></a> </p>
 <p> You can hide a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods#ActionMethods_ActionMethodsForDomainObjects">DomainObjectActionMethod</a> depending on the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> state (the value of its properties), with an ...Hidden method. If you have a <a href="08-Object-behavior#ObjectBehavior_Hidden_HiddenAnnotation">Hidden</a> annotation and a ...Hidden method, both need to be true in order to hide the <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods">ActionMethod</a>. </p> 
 <p> Note that you can not change the visibility with a ...Hidden method for <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> in a <a>TableView</a>! </p> 
 <p> Syntax: public boolean &lt;property name or actionMethodName&amp;gtHidden;() </p> 
 <p> ReturnValue: a boolean that is true if the <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods">ActionMethod</a> needs to be hidden </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_Disabled">Disabled</h2> 
 <p> </p>
 <p><a id="Reference_DisabledModelFactory"></a> </p>
 <p> A <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods">ActionMethod</a> is enabled on the user interface by default, but in some cases you may want to disable them. If something is disabled they are grayed out on the user interface. Disabled properties can not be edited (read only) and disabled <a href="07-Action-Methods">ActionMethod</a>s can not be invoked. </p> 
 <p> You may want to disable items when: </p> 
 <ul> 
  <li>Not all properties need to be editable on the user interface but the code might need a setter method to set the <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>value when the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> is created from the database</li> 
  <li>Depending on the state of a <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> you do not want the user to edit certain <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a></li> 
  <li>Depending on the state of a <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> you do not want a user to invoke an <a href="07-Action-Methods">ActionMethod</a> (e.g. prevent invoking <a href="07-Action-Methods">ActionMethod</a> “submit” once the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> already is submitted)</li> 
  <li>Because a user is not authorized to edit a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> Value</li> 
  <li>Because a user is not authorized to invoke an <a href="07-Action-Methods">ActionMethod</a></li> 
 </ul> 
 <p></p> 
 <p> Note that if an user is not authorized to change a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or call an <a href="07-Action-Methods">ActionMethod</a> it is best to hide the method or property instead of disabling it. In general you do not want to confuse users (clutter the user interface) with options that they are not allowed to use anyway. </p> 
 <h3 id="ObjectBehavior_Disabled_DisabledAnnotation">Disabled Annotation</h3> 
 <p> </p>
 <p><a id="Reference_Disabled"></a> </p>
 <p> You can disable a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> by putting the <a href="08-Object-behavior#ObjectBehavior_Disabled_DisabledAnnotation">Disabled</a> annotation before the getter method or you can disable an <a href="07-Action-Methods">ActionMethod</a> by putting the <a href="08-Object-behavior#ObjectBehavior_Disabled_DisabledAnnotation">Disabled</a> annotation before the <a href="07-Action-Methods">ActionMethod</a>. </p> 
 <p> Syntax: @Disabled(exceptForRoles) </p> 
 <p> Parameter: <a>exceptForRoleNames()</a>: optional comma separated string of user roles that are allowed to edit the <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or invoke a <a href="07-Action-Methods">ActionMethod</a> </p> TODO EXAMPLE 
 <p></p> 
 <p></p> 
 <h3 id="ObjectBehavior_Disabled_DisabledMethod">Disabled Method</h3> 
 <p> </p>
 <p><a id="Reference_DisabledMethod"></a> </p>
 <p> You can disable a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods#ActionMethods_ActionMethodsForDomainObjects">DomainObjectActionMethod</a> depending on the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> state (the value of its properties). </p> 
 <p> If you have a <a href="08-Object-behavior#ObjectBehavior_Disabled_DisabledAnnotation">Disabled</a> annotation and a disabled method, only one needs to be true in order to disable the <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods">ActionMethod</a>. </p> 
 <p> Syntax: public boolean &lt;property name or actionMethodName&gt;Disabled() </p> 
 <p> ReturnValue: a boolean that is true if the <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or <a href="07-Action-Methods">ActionMethod</a> needs to be disabled </p> 
 <p></p> 
 <p></p> 
 <h3 id="ObjectBehavior_Disabled_DisabledAnnotationAndDisabledMethod">Disabled Annotation and Disabled Method</h3> 
 <p> </p>
 <p><a id="Reference_DisabledOrModel"></a> If the code has both a &quot;disabled annotation&quot; and a &quot;disabled method&quot;, the <a href="01-The-Introspect-Framework">IntrospectFramework</a> work will disable the item when on of them is true (if the user is not authorized by the definition of the <a href="08-Object-behavior#ObjectBehavior_Disabled_DisabledAnnotation">Disabled</a> annotation OR if the disabled method returns true). </p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_Order">Order</h2> 
 <p> </p>
 <p><a id="Reference_Order"></a> </p>
 <p> The order in which the class members (<a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> and <a href="07-Action-Methods">ActionMethod</a>) are displayed is defined with the <a href="08-Object-behavior#ObjectBehavior_Order">Order</a> annotation. Note that the order of class members can not be changed during runtime. </p> 
 <p> The <a href="08-Object-behavior#ObjectBehavior_Order">Order</a> annotation can be added before the getter method of a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> or before an <a href="07-Action-Methods">ActionMethod</a>. Both <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> and <a href="07-Action-Methods">ActionMethod</a>s are ordered separately but use the same annotation. </p> 
 <p> Syntax: @Order(double sequenceNumber) </p> 
 <p> The sequenceNumber of the <a href="08-Object-behavior#ObjectBehavior_Order">Order</a> annotation determines the position of the class member. The class member with the lowest sequenceNumber will be shown first, a higher sequenceNumber later. Class members that are not annotated will be shown last. </p> It is recommended to use an interval (of let's say 10) between the sequenceNumbers so that you do not have to renumber all the existing 
 <a href="08-Object-behavior#ObjectBehavior_Order">Order</a> annotations every time you add a new class member in between. Otherwise you can always fall back on using decimals (e.g. 1.5 or 10.25). 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_Format">Format</h2> 
 <p> </p>
 <p><a id="Reference_Format"></a> </p>
 <p> Some property types such as <a>Date</a>, time, <a>Number</a> can be formatted with help of the <a href="08-Object-behavior#ObjectBehavior_Format">Format</a> annotation. Note that the format can NOT be changed during runtime. </p> The 
 <a href="08-Object-behavior#ObjectBehavior_Format">Format</a> annotation can be added before the getter method of a 
 <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>. 
 <p></p> 
 <p> Syntax: @Format(string pattern) </p> 
 <p> Please see the JavaDoc of the <a>SimpleDateFormat</a> and <a>DecimalFormat</a> formatters to learn more about the patterns that can be used. See the <a>FormatFactory</a> to learn how the formating works for the different <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> types. </p> TODO example 
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_FieldMode">Field Mode</h2> 
 <p> </p>
 <p><a id="Reference_TextFieldMode"></a> </p>
 <p><a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s are rendered by the user interface layer as fields when a <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> is displayed in a form view. The <a>FormView</a> will determine in what type of field these <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>s are displayed (textbox, combobox, etc). When the <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> is a String, you can select an alternative field type using the <a href="08-Object-behavior#ObjectBehavior_FieldMode">TextFieldMode</a> annotation. The <a href="08-Object-behavior#ObjectBehavior_FieldMode">TextFieldMode</a> annotation needs to be put before the getter method of a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>. Note that the format can not be changed during runtime. </p> 
 <p> Syntax: @TextFieldMode(FieldModeType mode) </p> 
 <p> Examples of alternative <a>FieldModeType</a>s: </p> 
 <ul> 
  <li><a>FieldModeType.TEXT_AREA</a>: renders a text field to edit a string with multiple lines</li> 
  <li><a>FieldModeType.PASSWORD</a>: renders a field to edit a password string (obscuring the input so that other viewers can not read the secret password)</li> 
  <li><a>FieldModeType.RICH_TEXT_AREA</a>: renders a field to edit a string, with formatting options such as bold, underline, italic,etc...)</li> 
 </ul> 
 <p></p> 
 <p> </p>
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_ExecutionMode">Execution Mode</h2> 
 <p> </p>
 <p><a id="Reference_ExecutionMode"></a> </p>
 <p> <a href="07-Action-Methods">ActionMethod</a>s can be annotated, so that the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> knows how the <a href="07-Action-Methods">ActionMethod</a> needs to be invoked after the user has clicked on the corresponding menu item. Note that the <a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionMode</a> can not be changed during runtime. </p> 
 <p> Syntax: @ExecutionMode(<a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionModeType</a> mode) </p> 
 <p> <a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionModeType</a>: </p> 
 <p> </p>
 <p><a id="Reference_ExecutionModeType"></a> </p>
 <ul> 
  <li><a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionModeType.EXECUTE_METHOD_DIRECTLY</a> : executes the method directly without user intervention</li> 
  <li><a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionModeType.EXECUTE_METHOD_AFTER_CONFORMATION</a>: the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> opens a confirmation dialog. The method is executed after the user activates the confirmation button. The method is NOT executed when the user cancels the confirmation dialog.</li> 
  <li> <a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionModeType.EDIT_PARAMETER_THAN_EXECUTE_METHOD_OR_CANCEL</a>: the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> opens a form on a new tab, so that the user can modify (edit) the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>. The method is executed with the edited <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> as the method parameter, when the user clicks the confirmation button on the button bar. The method is NOT executed when the user clicks on cancel in the bottom bar.</li> 
 </ul> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_ParameterFactory">Parameter Factory</h2> 
 <p> </p>
 <p><a id="Reference_ParameterFactoryModelFactory"></a> </p>
 <p> The parameter factory allows you to create an object for an <a href="07-Action-Methods">ActionMethod</a>. This object can then be edited by the user (depending how the <a href="07-Action-Methods">ActionMethod</a> is annotated, see <a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionMode</a> annotation) after which it is passed as method parameter when the <a href="07-Action-Methods">ActionMethod</a> is invoked. </p> 
 <p> The <a href="07-Action-Methods#ActionMethods_ActionMethodsForServiceObjects_MainMenu">MainMenu</a> will display all <a href="07-Action-Methods">ActionMethod</a>s of all registered <a href="03-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a>s that can directly be executed (without the need of an opened <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>). This means that only <a href="07-Action-Methods">ActionMethod</a>s that either have no method parameter or have an <a href="08-Object-behavior#ObjectBehavior_ParameterFactory_ParameterFactoryAnnotation">ParameterFactory</a> are displayed as menu items in the <a href="07-Action-Methods#ActionMethods_ActionMethodsForServiceObjects_MainMenu">MainMenu</a>. </p>
 <p> </p>
 <h3 id="ObjectBehavior_ParameterFactory_ParameterFactoryAnnotation">ParameterFactory Annotation</h3> 
 <p> </p>
 <p><a id="Reference_ParameterFactory"></a> </p>
 <p> When adding the <a href="08-Object-behavior#ObjectBehavior_ParameterFactory_ParameterFactoryAnnotation">ParameterFactory</a> Annotation before an <a href="07-Action-Methods">ActionMethod</a>, the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> know's it is allowed to try to instantiate a new DomainObject. This <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> can then be edited by the user (depending how the <a href="07-Action-Methods">ActionMethod</a> is annotated, see <a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionMode</a>) after which it is passed as method parameter when the <a href="07-Action-Methods">ActionMethod</a> is invoked. </p> 
 <p> Note that the method parameter (a <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>) can only be instantiated by an <a href="08-Object-behavior#ObjectBehavior_ParameterFactory_ParameterFactoryAnnotation">ParameterFactory</a> annotation if it has a public constructor without parameters. If not use the ...ParameterFactory method. </p> 
 <p> Syntax: </p>
 <p></p> 
 <p></p> 
 <h3 id="ObjectBehavior_ParameterFactory_ParameterFactoryMethod">ParameterFactory Method</h3> 
 <p> </p>
 <p><a id="Reference_ParameterFactoryMethod"></a> </p>
 <p> When adding the <a href="08-Object-behavior#ObjectBehavior_ParameterFactory_ParameterFactoryAnnotation">ParameterFactory</a> method (normally located after an <a href="07-Action-Methods">ActionMethod</a>), the <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> will first get a new <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> from the <a href="08-Object-behavior#ObjectBehavior_ParameterFactory_ParameterFactoryMethod">ParameterFactoryMethod</a>. This object can then be edited by the user (depending how the <a href="07-Action-Methods">ActionMethod</a> is annotated, see <a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionMode</a>) after which it is passed as method parameter when the <a href="07-Action-Methods">ActionMethod</a> is invoked. </p> 
 <p> Syntax: public&lt;domainObject type&gt; prameterFactory&lt;actionMethodName&gt;() </p> 
 <p> TODO EXAMPLE OF ordersWithinPeriod METHOD </p>
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <h2 id="ObjectBehavior_Validation">Validation</h2> 
 <p> </p>
 <p><a id="Reference_ValidationMethodFactory"></a> </p>
 <p> The <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> sometimes let’s the user edit an <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> before it is passed as an <a href="07-Action-Methods">ActionMethod</a> parameter (depending on how the <a href="07-Action-Methods">ActionMethod</a> is annotated, see <a href="08-Object-behavior#ObjectBehavior_ExecutionMode">ExecutionMode</a>). The <a href="06-The-UserInterface-Layer#TheUserInterfaceLayer_UserInterfaceController">UserInterfaceController</a> then validates the edited <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> using the <a href="05-The-Provider-Layer#TheProviderLayer_ValidationProvider">ValidationProvider</a> before the <a href="07-Action-Methods">ActionMethod</a> is called.The <a href="05-The-Provider-Layer#TheProviderLayer_ValidationProvider">ValidationProvider</a> will use validation annotations and validation methods that are located in the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s them selves to validate the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s. </p> 
 <h3 id="ObjectBehavior_Validation_ValidationAnnotations">Validation annotations</h3> 
 <p> A <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>s can be validated by putting validation annotations before the getter method of a property. The <a href="01-The-Introspect-Framework">IntrospectFramework</a> uses the JSR303 complient Apache BVal library for validation. Please read the BVal documentation on how to annotate the getter methods of the properties. </p> 
 <h3 id="ObjectBehavior_Validation_ValidationMethods">Validation methods</h3> 
 <p> </p>
 <p><a id="Reference_ValidationMethod"></a> </p>
 <p> <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s and <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>s can also be validated with <a href="08-Object-behavior#ObjectBehavior_Validation_ValidationMethods">ValidationMethod</a>s located in the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a> so that you can do more complicated validation using code. </p> 
 <p> ValidationMethods conventions: </p> 
 <ul> 
  <li>Syntax: public <a>ValidationViolations</a> &lt;<a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a>Name&gt;&lt;constraint name&gt;Validation.<br /> E.g. for a <a href="02-The-Domain-Layer#TheDomainLayer_Properties">DomainObjectProperty</a> startDate: public <a>ValidationViolations</a> startDateAfterTodayValidation()<br /> E.g. for business rule custommerUnique: public <a>ValidationViolations</a> customerUniqueValidation()</li> 
  <li>Method may not have a method parameter</li> 
  <li>Method must return a ValidationViolation</li> 
  <li>Method must be public</li> 
  <li>Method may not be static</li> 
  <li>May not change the state of the <a href="02-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a></li> 
 </ul> TODO code example TODO EXPLAIN 
 <a>ValidationViolations</a> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
 <p></p> 
</div>