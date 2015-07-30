<A name="Object behavior"><H1>Object behavior</H1></A>
 

 The <A href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</A>, <A href="03-The-Service-Layer#service-objects">ServiceObject</A>s and
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s can have behavior that defines how the objects act or
 how they are displayed. Behavior can be defined with:
 <UL>
 <LI>methods that are recognized by the <A href="01-The-Introspect-Framework">IntrospectFramework</A></LI>
 <LI>annotations that are recognized by the <A href="01-The-Introspect-Framework">IntrospectFramework</A></LI>
 </UL>
 TODO RECOGNIZED METHODS (see naked objects doc) TODO RECOGNIZED ANNOTATIONS
 TODO verify if we missed a chapter by inspecting ClassInfo and MethodInfo and
 PropertyInfo
 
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
 TODO IMPLEMENT:
 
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
 

 See <A>Description</A> annotation
 </P>
 
 <A name="Icon"><H2>Icon</H2></A> 
 <P>
 
 </P>
 <H3>Visible</H3> (TODO description what this does) (TODO annotation) (TODO
 method)
 
 
 <H3>Visible In Form</H3> (TODO specific on form)Public properties and methods
 are visible by default but they can be hidden.
 
 Methods that are not public are not visible or access able. (TODO visible
 annotation) (TODO visible method)
 
 <H3>Visible In Table</H3> (TODO specific on table)Public properties and
 methods are visible by default but they can be hidden. (TODO properties of
 type collection are not displayed in a table)
 
 Methods that are not public are not visible or access able. (TODO visible
 annotation) (TODO visible method) (TODO refer to Authorization Provider)
 
 <H3>Enabled</H3> Properties and methods are enabled by default but they can
 be disabled. &#8226; Public properties that are disabled are visible to the user
 but can&#8217;t be edited. &#8226; Public methods that are disabled are visible to the
 user but can&#8217;t be executed. (TODO annotation) (TODO method) (TODO refer to
 Authorization Provider)
 
 <H3>Order in Form</H3> (TODO description what this does) (TODO annotation)
 (TODO method)
 
 <H3>Order in Table</H3> (TODO description what this does) (TODO annotation)
 (TODO method) <H3>Method Execution Mode</H3> (TODO description what this
 does) (TODO annotation) <H3>Parameter Factory</H3> (TODO description what
 this does) (TODO annotation) (TODO method)
 
 <H3>FieldMode</H3> (TODO description what this does) (TODO annotation) (TODO
 method)
 
 <H3>Validation</H3> Domain objects are validated before a method is executed.
 There is a separate section on validation (see <A>ValidationProvider</A>)
 
 <H3>MultiLanguage</H3> Sometimes applications need to support multiple
 languages. There is as separate section on multi language (see
 <A>LanguageProvider</A>)
 
 TODO example
 
 <H3>Formatting</H3> TODO explain + example
 
 

---
<A href="07-Action-Methods">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="09-Getting-Started">Next&gt;</A>