<A name="Object behavior"><H1>Object behavior</H1></A> 

 The <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A>, <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s and
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s can have behavior that defines how the objects act or
 how they are displayed. Behavior can be defined with:
 <UL>
 <LI><A>BehavioralAnnotation</A>s</LI>
 <LI><A>BehavioralMethod</A>s</LI>
 </UL>
 
 <H3>Behavioral Annotations</H3>
 <P>
 

 <P>
 <A>BehavioralAnnotation</A>s are recognized by the <A href="01-The-Introspect-Framework">IntrospectFramework</A>
 and define how objects <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s, <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>s or
 <A href="07-Action-Methods">ActionMethod</A></P>s behave (how they act and how they displayed).
 </P>
 <A>BehavioralAnnotation</A>s are normally located before the declaration of
 the member:
 <UL>
 <LI><A>BehavioralAnnotation</A>s for classes: are located before the class key word
 </LI>
 <LI><A>BehavioralAnnotation</A>s for <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>: are located
 before the getter method of a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A></LI>
 <LI><A>BehavioralAnnotation</A>s for <A href="07-Action-Methods">ActionMethod</A>: are located before the
 <A href="07-Action-Methods">ActionMethod</A></LI>
 </UL>
 
 
 
 <H3>Behavioral Methods</H3>
 <P>
 

 <P>
 <A>BehavioralMethod</A>s are recognized by the <A href="01-The-Introspect-Framework">IntrospectFramework</A>
 and dynamically define how <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s, <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>s or
 <A href="07-Action-Methods">ActionMethod</A></P>s behave (how they act and how they displayed). Dynamic
 means that the behavior can change over time, depending on the state of the
 object (property values).
 </P>
 
 <H3>Behavioral Method Convention</H3>
 <UL>
 <LI>Syntax: &ltbehaviourName&gt;&ltmemberName&gt;<BR>
 &ltbehaviourName&gt;= A behavior like Icon, Hidden, Disabled, etc)<BR>
 &ltmemberName&gt;= can be a <A>Class</A>Name, <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>
 Name, or a <A href="07-Action-Methods">ActionMethod</A>Name</LI>
 <LI><A>BehavioralMethod</A>s do NOT have any parameters</LI>
 <LI><A>BehavioralMethod</A>s ALWAYS return a value (see
 <A>BehavioralMethod.returnType()</A> of the different implementations</LI>
 <LI><A>BehavioralMethod</A>s are public</LI>
 <LI><A>BehavioralMethod</A>s are not static</LI>
 <LI><A>BehavioralMethod</A>s are normally located after the declaration of
 the member:</LI>
 <UL>
 <LI><A>BehavioralMethod</A>s for classes: are located after the constructors
 </LI>
 <LI><A>BehavioralMethod</A>s for <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>: are located
 after the getter and setter methods of the properties</LI>
 <LI><A>BehavioralMethod</A>s for <A href="07-Action-Methods">ActionMethod</A>: are located after the
 <A href="07-Action-Methods">ActionMethod</A></LI></UL></UL>
 
 
 
 <A name="Display Name"><H2>Display Name</H2></A>
 <P>
 

 <P>
 The <A>Class</A>Names, <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>Names and
 <A href="07-Action-Methods">ActionMethod</A>Names are part of the <A href="http://martinfowler.com/bliki/UbiquitousLanguage.html">ambiguous
 language</A></P> (in terms both understand by users and developers) and should
 therefore match both the code and user interface.
 </P>
 
 <H3>Description Default</H3>
 <P>
 

 <P>
 <A>Class</A>Names, <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>Names and
 <A href="07-Action-Methods">ActionMethod</A>Names in the <A href="https://en.wikipedia.org/wiki/Codebase">codebase</A> use names such as
 OrderService, orderLines, addOrderLine (using no spaces, <A href="https://nl.wikipedia.org/wiki/CamelCase">camelCase</A> and no special
 characters). If the user is a an human, more user friendly names are needed
 such as &#8220;Orders&#8221; &#8220;Order lines&#8221; and &#8220;Add order line&#8221;. The
 <A href="01-The-Introspect-Framework">IntrospectFramework</A></P> will therefore convert these names to a human
 readable format when needed.
 </P>
 <P>
 The <A href="01-The-Introspect-Framework">IntrospectFramework</A> supports DisplayNames for multiple languages.
 The <A>LanguageProvider</A> is used to get the default displayNames from a
 language specific property files. For more information see
 <A>LanguageProvider</A>.
 </P>
 <P>
 It is recommended that the Description of <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s is the
 plural form of the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> that the <A href="03-The-Service-Layer#service-objects">ServiceObject</A>
 represents. In example: The displayName of CustomerService is &#8220;Customers&#8221;.
 The <A href="01-The-Introspect-Framework">IntrospectFramework</A> creates the plural Description for
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s by removing the &#8220;Service&#8221; suffix and append an &#8220;s&#8221; at
 the end (or replace the last &#8220;y&#8221; with &#8220;ies&#8221;). Use the Description annotation
 if the default plural form is incorrect.
 </P>
 
 <H3>Description Annotation</H3>
 <P>
 

 In some cases the default <A>DisplayName</A> does not suffice, in example when:
 <UL>
 <LI>A different use of capital case is needed</LI>
 <LI>Special characters are needed that can not be used in the code</LI>
 <LI>The plural form of the default displayName of a ServiceObject is
 incorrect</LI>
 </UL>
 <P>
 In these cases you can use the <A>Description</A></P> annotation before the class
 keyword, before the getter method of a property or before the ActionMethod.
 </P>
 TODO EXAMPLE ACMEWebShop
 <P>
 Note that the <A>DisplayName</A> annotation is intended for the English language only.
 Use the Description default if you want to use multiple languages
 </P>
 
 
 
 <A name="Title"><H2>Title</H2></A>
 <P>
 

 <P>
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></P>s that have identity (entities) need to have a dynamic
 title that help users to distinguish objects of the same type (e.g. Type
 customer versus &#8220;John Doe&#8221;). This title should exist of all the properties
 that identify the object. The title is therefore dynamic: it changes when the
 value of these properties change.
 </P>
 
 <P>
 In example: The title of a customer could be a customer number, followed by
 the given name, followed by the family name. If the customer changes it&#8217;s
 name, than so does the title (but not its identity)
 </P>
 
 <H3>Title Default</H3>
 <P>
 

 The <A href="01-The-Introspect-Framework">IntrospectFramework</A> provides a default title based on the
 properties that are normally displayed in tables. This is a best guess. It is
 therefore recommended to always implement the toString method.
 </P>
 
 <H3>Title (toString) method</H3>
 <P>
 

 <P>
 You can define the title by overriding the the toString() method of your
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></P>
 </P>
 (TODO example with Customer toString and TitleBuilder)
 
 
<H3>Title builder</H3>
 <P>
 

 <P>
 Often a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></P> can be identified by a single property. The
 toString() method can than simply return this property value to return the
 title.
 </P>
 <P>
 In other cases a DomainObject is identified by multiple property values. In
 this case it is recommended to use the StringBuilder (see the example above).
 The TitleBuilder is an extension of the StringBuilder, but has some
 additional functionality such as:
 <UL>
 <LI>The &#8220;append&#8221; methods will append a separator and a given value. You can
 use the default separator (a space) or use an &#8220;append&#8221; method where you give
 the separator as a first parameter followed by the value.</LI>
 <LI>The &#8220;contact&#8221; methods will append a given value without a separator</LI>
 <LI>Both &#8220;append&#8221; and &#8220;contact&#8221; methods will ignore null values or reference
 objects that do not have a toString implementation</LI>
 <LI>Both &#8220;append&#8221; and &#8220;contact&#8221; methods have methods where you can specify
 format values (e.g. date, time and numbers)</LI>
 </UL>
 </P>
 
 TODO example
 
 TODO implement naked object style
 
 
 
 <A name="Description"><H2>Description</H2></A>
 <P>
 

 <P>
 Each <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or <A href="07-Action-Methods">ActionMethod</A></P> can have a text to
 explain the class member in more detail. This description is often displayed
 in a graphical user interface when the user hovers over the property or
 action menu.
 </P>
 
 <H3>Description Default</H3>
 <P>
 

 <P>
 By default the description is the same as the Description, therefore it is
 recommended to override the default value where needed. You can override the
 default value by defining the description in the language property files (see
 <A>LanguageProvider</A></P>) or by adding a description annotation.
 </P>
 
 
  <H3>Description Annotation</H3>
 <P>
 

 <P>
 You can override the default description value for the English language, by
 putting the <A>Description</A> annotation before the getter method of a
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or before an <A href="07-Action-Methods">ActionMethod</A></P>
 </P>
 TODO EXAMPLE
 <P>
 Note that the <A>Description</A> annotation is intended for the English
 language only. Use the Description default if you want to use multiple
 languages
 </P>
 
 
 
 <A name="Icon"><H2>Icon</H2></A>
 <P>
 

 <P><A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A> objects, <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s and
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></P>s can have icons that are displayed in graphical user
 interfaces. These icons help the user to quickly identify what they are
 looking at.</P>
 
 <H3>Icon Default</H3>
 <P>
 

 The <A href="01-The-Introspect-Framework">IntrospectFramework</A> will try to find an image with the same
 <A>Class</A>Name or <A href="07-Action-Methods">ActionMethod</A>Name but with the &#8220;.png&#8221; extension
 in the same package.
 <UL>
 <LI>Filename signature for object icon: &lt;package&gt;/&lt;className&gt;.png (e.g.
 c:/MyProject/bin/com/acme/web/shop/customer/CustomerService.png)</LI>
 <LI>Filename signature for ActionMethod icon:
 &lt;package&gt;/&lt;className&gt;_&lt;actionMethodName&gt;.png (e.g.
 c:/MyProject/bin/com/acme/web/shop/customer/CustomerService_findCustomer.png)
 </LI>
 </UL>
 <P></P>
 No icon will be displayed when the icon file can not be found.
 </P>
 <P>
 Currently the PNG image format is the only format that is supported. Adding
 more image types will slow down lookup performance.
 </P>
 
 
 <H3>Icon Annotation</H3>
 <P>
 

 <P>
 If you do not want to use the default icon, you can define an alternative
 icon by placing an Icon annotation before the &#8220;class&#8221; key word or before the
 <A href="07-Action-Methods">ActionMethod</A></P>.
 </P>
 
 <P>
 Syntax: <A>Icon</A>(String iconURI)
 </P>
 <P>
 Parameter iconURI: image file to be used as an icon
 </P>
 The iconURI can be a:
 <UL>
 <LI>
 &lt;fileName&gt; e.g. Cut.jpg that will be located in the
 &lt;imageFolder&gt;/Cut.jpg</LI>
 <LI>&lt;relativePath&gt;/&lt;fileName&gt; e.g. /edit/Cut.jpg that will be
 located in the &lt;imageFolder&gt;/edit/Cut.jpg</LI>
 <LI>&lt;absolutePath&gt;/&lt;fileName&gt; e.g.
 file://c:/MyProject/images/Cut.jpg, or you can use the IntrospectIconUri
 class to give you an absolute URI to one of the standard icons.</LI>
 </UL>
 
 
 <H3>Icon Method</H3>
 <P>
 

 <P>Instead of the <A>Icon</A> annotation you can also define the icon with a
 method recognized by the <A href="01-The-Introspect-Framework">IntrospectFramework</A>. This allows you to
 change the icon dynamically during runtime, based on state (e.g. when the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></P> Person is a male or female).</P>
 <P>
 Syntax: public string icon&lt;className or actionMethodName&gt;()</P>
 
 The return value must be an iconURI, which can be a:
 <UL>
 <LI>
 &lt;fileName&gt; e.g. Cut.jpg that will be located in the
 &lt;imageFolder&gt;/Cut.jpg</LI>
 <LI>&lt;relativePath&gt;/&lt;fileName&gt; e.g. /edit/Cut.jpg that will be
 located in the &lt;imageFolder&gt;/edit/Cut.jpg</LI>
 <LI>&lt;absolutePath&gt;/&lt;fileName&gt; e.g.
 file://c:/MyProject/images/Cut.jpg, or you can use the IntrospectIconUri
 class to give you an absolute URI to one of the standard icons.</LI>
 </UL>
 
 
 TODO EXAMPLE customer male or female icon
 
 
 
 <A name="Hidden"><H2>Hidden</H2></A>
 <P>
 

 A <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or <A href="07-Action-Methods">ActionMethod</A> is visible on
 the user interface by default,but in some cases you may want to hide them,
 e.g.:
 <UL>
 <LI>Because not all information needs to be displayed in the user interface
 (e.g. a database id key or version number for optimistic locking)</LI>
 <LI>Because you want to limit the number of visible properties in a table
 (e.g. to limit the number of columns in a table to prevent the table to
 become cluttered with to much information)</LI>
 <LI>Depending on the state of a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> you do not want to display
 Irrelevant information</LI>
 <LI>Depending on the state of a domain object you do not want a user to
 activate an action method (e.g. hide an <A href="07-Action-Methods">ActionMethod</A> &#8220;submit&#8221; once the
 domainObject already is submitted)</LI>
 <LI>Because a user is not authorized to see a property value</LI>
 <LI>Because a user is not authorized to activate an <A href="07-Action-Methods">ActionMethod</A></LI>
 </UL>
 
 <H3>Hidden Annotation</H3>
 <P>
 

 <P>
 You can hide a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> by putting the <A>Hidden</A>
 annotation before the getter method or you can hide an <A href="07-Action-Methods">ActionMethod</A>
 by putting the <A>Hidden</A></P> annotation before the </P><A href="07-Action-Methods">ActionMethod</A>.
 </P>
 <P>
 Syntax: @Hidden(hiddenFor, exceptForUsers, exceptForRoles)
 </P>
 <P>
 Parameters:
 <UL>
 <LI>hiddenFor: optional and for properties only: to indicate if the property
 should be hidden in <A>FormView</A>s, <A>TableView</A>s or both.</LI>
 <LI>ExceptForUsers: optional comma separated string of users names that are
 allowed to see the <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or <A href="07-Action-Methods">ActionMethod</A></LI>
 <LI>exceptForRoles: optional comma separated string of user roles that are
 allowed to see the <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or <A href="07-Action-Methods">ActionMethod</A></LI>
 </UL>
 </P>
 TODO EXAMPLE
 
 
 <H3>Hidden Annotation</H3>
 <P>
 

 <P>
 You can hide a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or
 <A>DomainObjectActionMethod</A> depending on the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> state
 (the value of its properties). If you have a <A>Hidden</A> annotation and a
 hidden method, both need to be true in order to hide the
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or <A href="07-Action-Methods">ActionMethod</A></P>.
 </P>
 <P>
 Syntax: public boolean hidden&lt;property name or actionMethodName&gt;()
 </P>
 <P>
 ReturnValue: a boolean that is true if the <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or
 <A href="07-Action-Methods">ActionMethod</A> needs to be hidden
 </P>
 
 
 
 <A name="Disabled"><H2>Disabled</H2></A>
 <P>
 

 <P>
 A <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or <A href="07-Action-Methods">ActionMethod</A> is enabled on the user
 interface by default, but in some cases you may want to disable them. If
 something is disabled they are grayed out on the user interface. Disabled
 properties can not be edited (read only) and disabled <A href="07-Action-Methods">ActionMethod</A></P>s
 can not be invoked.
 </P>
 <P>
 You may want to disable items when:
 <UL>
 <LI>Not all properties need to be editable on the user interface but the code
 might need a setter method to set the <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>value when
 the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> is created from the database</LI>
 <LI>Depending on the state of a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> you do not want the user
 to edit certain <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A></LI>
 <LI>Depending on the state of a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> you do not want a user
 to invoke an <A href="07-Action-Methods">ActionMethod</A> (e.g. prevent invoking <A href="07-Action-Methods">ActionMethod</A>
 &#8220;submit&#8221; once the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> already is submitted)</LI>
 <LI>Because a user is not authorized to edit a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>
 Value</LI>
 <LI>Because a user is not authorized to invoke an <A href="07-Action-Methods">ActionMethod</A></LI>
 </UL>
 </P>
 <P>
 Note that if an user is not authorized to change a
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or call an <A href="07-Action-Methods">ActionMethod</A> it is best to
 hide the method or property instead of disabling it. In general you do not
 want to confuse users (clutter the user interface) with options that they are
 not allowed to use anyway.
 </P>
 
 <H3>Disabled Annotation</H3>
 <P>
 

 <P>
 You can disable a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> by putting the
 <A>Disabled</A> annotation before the getter method or you can disable an
 <A href="07-Action-Methods">ActionMethod</A> by putting the <A>Disabled</A> annotation before the
 <A href="07-Action-Methods">ActionMethod</A></P>.
 </P>
 <P>
 Syntax: @Disabled(exceptForUsers, exceptForRoles)
 </P>
 <P>
 Parameters:
 <UL>
 <LI>ExceptForUsers: optional comma separated string of users names that are
 allowed to edit the <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or invoke
 <A href="07-Action-Methods">ActionMethod</A></LI>
 <LI>exceptForRoles: optional comma separated string of user roles that are
 allowed to edit the <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or invoke
 <A href="07-Action-Methods">ActionMethod</A></LI>
 </UL>
 </P>
 TODO EXAMPLE
 
 
 <H3>Disabled Annotation</H3>
 <P>
 

 <P>
 You can disable a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or
 <A>DomainObjectActionMethod</A> depending on the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> state
 (the value of its properties). If you have a <A>Disabled</A> annotation and a
 disabled method, both need to be true in order to hide the
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or <A href="07-Action-Methods">ActionMethod</A></P>.
 </P>
 <P>
 Syntax: public boolean disabled&lt;property name or actionMethodName&gt;()
 </P>
 <P>
 ReturnValue: a boolean that is true if the <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or
 <A href="07-Action-Methods">ActionMethod</A> needs to be disabled
 </P>
 
 
 
 <A name="Order"><H2>Order</H2></A>
 <P>
 

 <P>
 The order in which the class members (<A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> and
 <A href="07-Action-Methods">ActionMethod</A>) are displayed is defined with the <A>Order</A></P>
 annotation. Note that the order of class members can not be changed during
 runtime.
 </P>
 <P>
 The <A>Order</A> annotation can be added before the getter method of a
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> or before an <A href="07-Action-Methods">ActionMethod</A>. Both
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> and <A href="07-Action-Methods">ActionMethod</A>s are ordered separately
 but use the same annotation.
 </P>
 <P>
 Syntax: @Order(double sequenceNumber)
 </P>
 <P>
 The sequenceNumber of the <A>Order</A> annotation determines the position of
 the class member. The class member with the lowest sequenceNumber will be
 shown first, a higher sequenceNumber later. Class members that are not
 annotated will be shown last.
 </P>
 It is recommended to use an interval (of let's say 10) between the
 sequenceNumbers so that you do not have to renumber all the existing <A>Order</A>
 annotations every time you add a new class member in between. Otherwise you
 can always fall back on using decimals (e.g. 1.5 or 10.25). 
 
 
 <A name="Format"><H2>Format</H2></A>
 <P>
 

 <P>
 Some property types such as <A>Date</A>, time, <A>Number</A> can be
 formatted with help of the <A>Format</A></P> annotation. Note that the format
 can NOT be changed during runtime.
 </P>
 The <A>Format</A> annotation can be added before the getter method of a
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>. 
 <P>
 Syntax: @Format(string pattern)
 </P>
 <P>
 Please see the JavaDoc of the <A>SimpleDateFormat</A> and
 <A>DecimalFormat</A> formatters to learn more about the patterns that can be
 used. See the <A>PropertyInfoFormatFactory</A> to learn how the formating
 works for the different <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> types.
 
 </P>
 TODO example
 
 
 <A name="Field Mode"><H2>Field Mode</H2></A>
 <P>
 

 <P><A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s are rendered by the user interface layer as fields when a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> is displayed in a form view. The <A>FormView</A> will determine in what type of field these <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>s are displayed (textbox, combobox, etc). In some cases you can select an alternative field type using the <A>FieldMode</A> annotation. The <A>FieldMode</A> annotation needs to be put before the getter method of a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A></P>. Note that the format can not be changed during runtime.
</P><P>
Syntax: @FieldMode(FieldModeType mode)
</P><P>
Examples of alternative <A>FieldModeType</A>s:
<UL><LI><A>FieldModeType.TEXT_AREA</A>: renders a text field to edit a string with multiple lines</LI><LI><A>FieldModeType.PASSWORD</A>: renders a field to edit a password string (obscuring the input so that other viewers can not read the secret password)</LI><LI><A>FieldModeType.RICH_TEXT_AREA</A>: renders a field to edit a string, with formatting options such as bold, underline, italic,etc...)</LI></UL></P><P>
 
 </P>
 
 <A name="Execution Mode"><H2>Execution Mode</H2></A>
 <P>
 

 <P>
 <A href="07-Action-Methods">ActionMethod</A>s can be annotated, so that the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> knows how the <A href="07-Action-Methods">ActionMethod</A> needs to
 be invoked after the user has clicked on the corresponding menu item. Note
 that the <A>ExecutionMode</A></P> can not be changed during runtime.
 </P>
 <P>
 Syntax: @ExecutionMode(<A>ExecutionModeType</A> mode)
 </P>
 <P>
 <A>ExecutionModeType</A>:
 </P>
 <P>
 

 <UL>
 <LI><A>ExecutionModeType.EXECUTE_METHOD_DIRECTLY</A> : executes the method
 directly without user intervention</LI>
 <LI><A>ExecutionModeType.EXECUTE_METHOD_AFTER_CONFORMATION</A>: the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> opens a confirmation dialog. The method is
 executed after the user activates the confirmation button. The method is NOT
 executed when the user cancels the confirmation dialog.</LI>
 <LI>
 <A>ExecutionModeType.EDIT_PARAMETER_THAN_EXECUTE_METHOD_OR_CANCEL</A>: the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> opens a form on a new tab, so that the user
 can modify (edit) the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>. The method is executed with the
 edited <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> as the method parameter, when the user clicks the
 confirmation button on the button bar. The method is NOT executed when the
 user clicks on cancel in the bottom bar.</LI>
 </UL>
 </P>
 
 
 <A name="Parameter Factory"><H2>Parameter Factory</H2></A>
 <P>
 

 <P>
 The parameter factory allows you to create an object for an
 <A href="07-Action-Methods">ActionMethod</A>. This object can then be edited by the user (depending
 how the <A href="07-Action-Methods">ActionMethod</A> is annotated, see <A>ExecutionMode</A>
 annotation) after which it is passed as method parameter when the
 <A href="07-Action-Methods">ActionMethod</A></P> is invoked.
 </P>
 <P>
 The <A>MainMenu</A> will display all <A href="07-Action-Methods">ActionMethod</A>s of all registered
 <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s that can directly be executed (without the need of an
 opened <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>). This means that only <A href="07-Action-Methods">ActionMethod</A>s that
 either have no method parameter or have an <A>ParameterFactory</A> are
 displayed as menu items in the <A>MainMenu</A>.
 <P>
 
 <H3>ParameterFactory Annotation</H3>
 <P>
 

 <P>
 When adding the <A>ParameterFactory</A> Annotation before an
 <A href="07-Action-Methods">ActionMethod</A>, the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> know's it is
 allowed to try to instantiate a new DomainObject. This <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>
 can then be edited by the user (depending how the <A href="07-Action-Methods">ActionMethod</A> is
 annotated, see </P><A>ExecutionMode</A></P>) after which it is passed as method
 parameter when the <A href="07-Action-Methods">ActionMethod</A></P> is invoked.
 </P>
 <P>
 Syntax:</P>
 <P>
 TODO EXAMPLE find customer with paramfactory annotation
 </P>
 
 
 
 <H3>ParameterFactory Method</H3>
 <P>
 

 <P>
 When adding the <A>ParameterFactory</A> method (normally located after an
 <A href="07-Action-Methods">ActionMethod</A>), the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will first get a
 new <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> from the <A>ParameterFactoryMethodModel</A>. This
 object can then be edited by the user (depending how the <A href="07-Action-Methods">ActionMethod</A>
 is annotated, see <A>ExecutionMode</A>) after which it is passed as method
 parameter when the <A href="07-Action-Methods">ActionMethod</A></P> is invoked.
 </P>
 <P>
 Syntax: public&lt;domainObject type&gt;
 prameterFactory&lt;actionMethodName&gt;()
 </P>
 <P>
 TODO EXAMPLE OF ordersWithinPeriod METHOD
 </P>
 
 
 <A name="Validation"><H2>Validation</H2></A>
 <P>
 

 <P>
 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> sometimes let&#8217;s the user edit an
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> before it is passed as an <A href="07-Action-Methods">ActionMethod</A> parameter
 (depending on how the <A href="07-Action-Methods">ActionMethod</A> is annotated, see
 <A>ExecutionMode</A>). The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> then validates
 the edited <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> using the <A>ValidationProvider</A> before
 the <A href="07-Action-Methods">ActionMethod</A> is called.The <A>ValidationProvider</A> will use
 validation annotations and validation methods that are located in the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s them selves to validate the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></P>s.
 </P>
 
 <H3>Validation annotations</H3><P>A <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A> can be validated by putting validation annotations before the getter method of a property. Validation annotations are often used for the more basic validations. The following sections will explain the specific validation annotations that can be used.</P><A name="Validation methods"><H2>Validation methods</H2></A><P>Properties and DomainObjects can also be validated with validation methods located in the domain class so that you can do more complicated validation using code. 
</P><P>
ValidationMethods conventions:
<UL><LI>Syntax: validate&lt;<A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>Name or businessRuleName&gt;. E.g. for a <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>: validateStartDate() or for business rule: validateCustommerAlreadyExists()</LI><LI>Method may not have a method parameter</LI><LI>Method must return a ValidationResult</LI><LI>Method must be public</LI><LI>Method may not be static</LI><LI>May not change the state of the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A></LI> 
</UL></P><P>
The following sections will explain the specific ValidationMethods that can be used.
</P><H3>Types of validations</H3><P>
There are different types of validation
<LI>Is the property mandatory?</LI><LI>Has the property the correct format?</LI><LI>Is the property within the correct range?</LI><LI>Does the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> comply to the defined business rules?</LI></P><H3>Validating mandatory properties</H3><P>
If a property is mandatory (must have a value) you can add one of the following annotations:</P><UL><LI>&#64;NotNull</LI><LI>&#64;NotEmpty</LI></UL>
TODO EXAMPLE
<H3>Validating correct format</H3><P>Some properties require a certain format (such as property types: date, time and currency). This format can be defined by adding the following annotations:</P><UL><LI>&#64;Regexp</LI><LI>&#64;Mask</LI></UL>
TODO EXAMPLE

<H3>Validating Range</H3><P>
Add one of the following annotations if a property needs to be within a predefined range:</P>
&#64;GreatherThan
TODO SEE JSR??? TO FIND ALL ANNOTATIONS
TODO EXAMPLE

<H3>Validating business rules</H3><P>Business rules are needed when:</P><UL><LI>Validation is more complex and can not be handled with ValidationAnnotations, but needs to be done with code.</LI><LI>Validation requires multiple property values (e.g. start date must be before end date)</LI><LI>Validation requires a different source in order to validate (e.g. check a repository if a name if unique, or ask the LanguageProvider for the localised format)</LI></UL>
BusinessRules are defined by ValidationMethods. 

TODO EXAMPLE

TODO SEE JSR AND SEE IF WE ARE MISSING ANNOTATIONS

TODO EXPLAIN VALIDATION RESULT
 
 
 

---
<A href="07-Action-Methods">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="09-Getting-Started">Next&gt;</A>