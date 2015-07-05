<A name="Object behavior"><H1>Object behavior</H1></A>
 

 This section is concerned with adding to, or modifying, the behavior of
 domain objects and service objects, in order to build a richer application.
 
 Behavior can be added with:
 <UL>
 <LI>methods that are recognized by the <A href="01-The-Introspect-Framework">IntrospectFramework</A></LI>
 <LI>annotations that are recognized by the <A href="01-The-Introspect-Framework">IntrospectFramework</A></LI>
 </UL>
 TO-DO RECOGNIZED METHODS (see naked objects doc)
 
 TO-DO RECOGNIZED ANNOTATIONS
 
 (TODO verify if we missed a chapter by inspecting ClassInfo and MethodInfo
 and PropertyInfo)
 
 <H3>Title</H3> The Application object, domain objects and service objects
 have a title which is displayed in the user interface. This title defaults to
 the class name, but you can override the title.
 
 (TODO title annotation + example)
 
 (TODO title method + example)
 
 (TODO toString method + example)
 
 (TODO titlebuilder + example)
 <P>
 For domain objects it makes sence to override the title so that the domain
 object can be better identified. For example: the default title for a
 customer object will be &#8220;Customer&#8221;. It makes since to override the title with
 the name of the customer, so that the customer object can be better
 identified in the user interface
 </P>
 <H3>Description</H3> 
 (TODO description what this does) (TODO annotation) (TODO
 method)
 
 <H3>Icon</H3> (TODO description what this does) (TODO annotation) (TODO
 method)
 
 <H3>Visible</H3> 
 (TODO description what this does) (TODO annotation) (TODO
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
<A href="06-The-UserInterface-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="08-Getting-Started">Next&gt;</A>