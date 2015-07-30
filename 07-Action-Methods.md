<A name="Action Methods"><H1>Action Methods</H1></A>
 

 <H3>Action Methods Convention</H3>
 <P>
 Any method in a <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> or <A href="03-The-Service-Layer#service-objects">ServiceObject</A> can be an
 Action method, provided that it complies with the following convention:
 </P>
 <UL>
 <LI>The method has no parameter or a single <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> parameter</LI>
 <LI>Its return type (if any) are types recognized by the Introspect framework
 (see below)</LI>
 <LI>The method is not a getter method or a setter method (see
 <A href="02-The-Domain-Layer#properties">DomainObjectProperty</A>)</LI>
 <LI>The method is public (not private)</LI>
 <LI>The method is NOT static</LI>
 </UL>
 <H3>Action method names</H3>
 <P>
 The name of an <A href="07-Action-Methods">ActionMethod</A> should describe the action and match the
 <A href="http://martinfowler.com/bliki/UbiquitousLanguage.html">Ubiquitous
 Language</A> (in terms understood by both users and developers). Keep in mind
 that the goal of a user is almost never to create, update or delete objects.
 Method names like: createPerson, updatePerson and removePerson should
 therefore be avoided where possible. Method names like registerNewBirth,
 registerMarriage, registerPersonDeceased would be better names.
 </P>
 <H3>Action method parameter</H3>
 <P>
 An action method either has no parameter or a single <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> as
 a parameter. If not, the Introspect Framework will not recognize a method as
 an <A href="07-Action-Methods">ActionMethod</A>.
 </P>
 <H3>Action method return value</H3>
 <P>
 The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> renders the output of a method, depending
 on the type of the action method return value:
 <UL>
 <LI>No return value (void method): The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will
 display a short message when the method has been executed</LI>
 <LI><A href="null">A
 primitive data type</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will display a
 message dialog that displays the return value after the method is been
 executed</LI>
 <LI>A <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> in a form on a new tab.</LI>
 <LI>A <A href="http://en.wikipedia.org/wiki/Java_collections_framework">collection</A>
 of <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the
 <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>s in table on a new tab. Note that you will need to annotate the
 Action method with a @<A>GenericReturnType</A> annotation in which you need
 to define the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> type.</LI>
 <LI>A URI: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> displays the contents of the
 URI on a new tab.</LI>
 <LI>A <A>DownloadStream</A>: The <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> will open a
 "Save as" dialog" so that the file can be down loaded.</LI>
 </UL>
 </P>
 <H3>Action execution modes</H3> <A href="07-Action-Methods">ActionMethod</A>s can be annotated, so
 that the <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> knows how the <A href="07-Action-Methods">ActionMethod</A>
 needs to be invoked after the user has clicked on the corresponding menu
 item.
 <UL>
 <LI>@<A>ExecutionMode</A>(<A>ExecutionModeType.EXECUTE_METHOD_DIRECTLY</A>
 ): executes the method directly without user intervention</LI>
 <LI>@<A>ExecutionMode</A>(
 <A>ExecutionModeType.EXECUTE_METHOD_AFTER_CONFORMATION</A>): the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> opens a confirmation dialog. The method is
 executed after the user activates the confirmation button. The method is NOT executed
 when the user cancels the confirmation dialog.</LI>
 <LI>@<A>ExecutionMode</A>(
 <A>ExecutionModeType.EDIT_PARAMETER_THAN_EXECUTE_METHOD_OR_CANCEL</A>): the
 <A href="06-The-UserInterface-Layer#userinterfacecontroller">UserInterfaceController</A> opens a form on a new tab, so that the user
 can modify (edit) the <A href="02-The-Domain-Layer#domain-objects">DomainObject</A>. The method is executed with the
 edited <A href="02-The-Domain-Layer#domain-objects">DomainObject</A> as the method parameter, when the user clicks the
 confirmation button on the button bar. The method is NOT executed when the
 user clicks on cancel in the bottom bar.</LI>
 </UL>
 <H3>Action behavior</H3> You can specify certain things about both the
 behavior and presentation of actions methods, such as their display name,
 icon, visibility, enabled state, etc with help of annotations or behavior
 methods. See chapter on <A href="08-Object-behavior">ObjectBehavior</A>.
 
 

---
<A href="06-The-UserInterface-Layer">&lt;Previous</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="Home">&lt;Home&gt;</A>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<A href="08-Object-behavior">Next&gt;</A>