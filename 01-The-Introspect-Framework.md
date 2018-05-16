<div id="content">
 <h1 id="TheIntrospectFramework">The Introspect Framework</h1> 
 <p><a id="Reference_IntrospectFramework"></a> </p>
 <p> Introspect is a light weight <a href="http://en.wikipedia.org/wiki/Java_(programming_language)">Java</a> <a href="http://en.wikipedia.org/wiki/Application_framework">Application Framework</a>. It provides a framework for writing business like applications for viewing and editing information in forms and tables (not for graphical applications such as games) </p> 
 <p> With the introspect framework you only need to create domain classes. Introspect provides you the user interface, without writing any user interface code. This means that the Introspect Framework is ideal for rapid prototyping, rapid development or to learn programming (e.g. to teach: <a href="https://en.wikipedia.org/wiki/Object-oriented_programming">Object Oriented Programming</a> or <a href="https://en.wikipedia.org/wiki/Domain-driven_design">Domain Driven Design</a>). </p> 
 <p> The Introspect framework provides different user interface implementations that you can use for: </p> 
 <ul> 
  <li><a href="https://en.wikipedia.org/wiki/JUnit">Junit test</a></li> 
  <li><a href="http://en.wikipedia.org/wiki/Command-line_interface">Command line</a></li> 
  <li>The desktop (using <a href="https://en.wikipedia.org/wiki/JavaFX">JavaFx</a>)</li> 
  <li>Mobile devices (still to be developed, using <a href="http://en.wikipedia.org/wiki/Android_(operating_system)">Android</a> )</li> 
  <li>The web (still to be developed, using <a href="http://en.wikipedia.org/wiki/Vaadin">Vaadin</a>)</li> 
  <li>And possible others in the future</li> 
 </ul> 
 <p></p> 
 <p> If you want to start coding right now (even if you are a beginner) please go to the <a href="09-Introspect-Application-Projects">IntrospectApplicationProjects</a> section. If you want to know more about the Introspect Framework keep reading.... </p> 
 <h2 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped">Why the Introspect framework was developed</h2> 
 <p><a id="Reference_IntrospectWhyItWasDeveloped"></a> </p>
 <p> Almost everyday new libraries, frameworks and tools are being released by the developer community, many of which reinvent the wheel. </p> 
 <p> This is called the &quot;Yet Another Framework Syndrome&quot; (YAFS), or in more general terms &quot;Not Invented Here&quot; (NIH). While innovation is something we should all welcome, YAFS can lead to confusion and frustration for users because there's a big risk of it introducing more noise than value.<br /> </p> 
 <p> So why did I develop a new framework while there are so many Java application frameworks out there? </p> 
 <h3 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped_Reason1BecauseItsFun">Reason 1: Because its fun</h3> Probably the best reason ever! 
 <h3 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped_Reason2BecauseIWantedToLearn">Reason 2: Because I wanted to learn</h3> The journey of developing yet another framework has thought me more than I could have learned implementing an existing framework. Specifically on how other frameworks solved issues that I run into. 
 <h3 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped_Reason3BecauseIWantedToDoItDifferent">Reason 3: Because I wanted to do it different</h3> I love the thoughts behind the 
 <a href="http://nakedobjects.codeplex.com/">Naked Objects Framework</a> (for 
 <a href="http://en.wikipedia.org/wiki/.NET_Framework">.net</a>) and the 
 <a href="http://isis.apache.org/">Apache Isis Framework</a> (for 
 <a href="http://en.wikipedia.org/wiki/Java_(programming_language)">Java</a>). But looking at the Apache Isis Framework, there are several things I wanted to do it different in the 
 <a href="01-The-Introspect-Framework">IntrospectFramework</a> (good or bad is all open for debate): 
 <ul> 
  <li>The <a href="http://en.wikipedia.org/wiki/Business_logic">domain objects</a> and service objects (often repository objects) usually extend a convenience class that contains methods to interact with the Apache Isis framework/ object container. Extending such a class is not mandatory, because you can implement these methods in your objects, but to me this still ignores the principle of &quot;Naked objects&quot; or <a href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">POJO’s</a> .</li> 
  <li>I personally dislike the way Apache Isis manages the editing of objects. This is very tightly linked to its <a href="http://en.wikipedia.org/wiki/Persistence_framework">persistence framework</a>. I however believe that objects do not necessarily need to be persisted after its been edited. I prefer a different approach: domain objects can be passed to a method as a method parameter. This method parameter can be edited by a user before a method is executed (depending on how the method is annotated). The domain object/ method parameter may then be handled by a <a>InfrastructureObject</a> like a persistence service (or not at all).</li> 
 </ul> 
 <h3 id="TheIntrospectFramework_WhyTheIntrospectFrameworkWasDeveloped_Reason4BecauseICouldNotFindWhatINeeded">Reason 4: Because I could not find what I needed.</h3> I have not found an framework that provides an out of the box User Interface for both desktop, mobile devices, web interface, command line interface, etc. They are probably out there (Naked Objects and Isis coming close) but I haven't found one (or one that I liked). 
 <p></p> 
 <h2 id="TheIntrospectFramework_IntrospectCoreValues">Introspect Core Values</h2> 
 <p></p> 
 <h2 id="TheIntrospectFramework_IntrospectLicense">Introspect License</h2> 
 <p><a id="Reference_IntrospectLicense"></a> Introspect is an <a href="http://en.wikipedia.org/wiki/Open_source">open source</a> project under the <a href="http://en.wikipedia.org/wiki/GNU_Lesser_General_Public_License">GNU Lesser General Public License</a>. The license can be found <a href="https://github.com/ntenhoeve/Introspect-Framework/blob/master/LICENSE">here</a>. </p> 
 <h2 id="TheIntrospectFramework_ArchitectureOfAnIntrospectApplication">Architecture of an introspect application</h2> 
 <p></p> 
 <h2 id="TheIntrospectFramework_DependencyInjectionContainer">Dependency Injection Container</h2> 
 <p></p> 
 <h2 id="TheIntrospectFramework_TheIntrospectApplication">The Introspect Application</h2> 
 <p><a id="Reference_IntrospectApplication"></a> <a href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</a> is used as initialization parameter for the <a>Introspect</a> framework.<br /> An Introspect application has several purposes: </p>
 <ul> 
  <li>It provides the name, icon and description of the application (see <a>ObjectBehavior</a>)</li> 
  <li>It provides the location of the distribution package (jar, war)</li> 
  <li>It provides the <a>UserInterfaceController</a> type, needed for the application with the <a href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getUserInterfaceControllerClass()</a> method. Each application type (commandline, swing, vaadin) requires different implementations of the <a>UserInterfaceController</a></li> 
  <li>It provides a list of <a>ServiceObject</a> types with the <a href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getServiceClasses()</a> method. <a>ServiceObject</a>s basically provide the actionable/menu items</li> 
  <li>It provides a list of <a>DomainObject</a> types that need to be created using dependency injection, with the <a href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getDomainClasses()</a> method.</li> 
  <li>It provides a list of <a>InfrastructureObject</a> types with the <a href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getInfrastructureClasses()</a> method. <a>InfrastructureObject</a>s basically communicate to the outside world (i.e. data base access objects, email clients, soap clients, etc)</li> 
  <li>It provides the <a>Provider</a> types with the <a href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.get...ProviderClass()</a> methods. <a>Provider</a> Objects help with <a href="https://en.wikipedia.org/wiki/Cross-cutting_concern">cross cutting concerns</a>. Each application type (commandline, swing, vaadin) requires different implementations of the providers</li> 
 </ul> 
 <p> Each application type (command line, Android, Vaadin, etc..) has its own implementation of <a href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</a> to help initializing the framework. See the type hierarchy of <a href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication</a> to learn which classes can be used and view their java doc to learn how to use them. </p> 
 <p> If you create a new application you will be extending one of these classes. You will only need to implement some of the methods mentioned above (at least the <a href="01-The-Introspect-Framework#the-introspect-application">IntrospectApplication.getServiceClasses()</a> method). </p> An example of a desktop application: 
 <pre>
 public class AcmeWebShop extends IntrospectApplicationForSwing {
 
 	// constructor not displayed
 
 	// main method
 
 	@Override
 	public List&lt;Class&lt;?&gt;&gt; getServiceClasses() {
 		List&lt;Class&lt;?&gt;&gt; serviceClasses = new ArrayList&lt;Class&lt;?&gt;&gt;();
 		serviceClasses.add(ShoppingCartService.class);
 		serviceClasses.add(ProductService.class);
 		return serviceClasses;
 	}
 
 	@Override
 	public List&lt;Class&lt;?&gt;&gt; getInfrastructureClasses() {
 		List&lt;Class&lt;?&gt;&gt; infrastructureClasses = new ArrayList&lt;Class&lt;?&gt;&gt;();
 		infrastructureClasses.add(ProductRepository.class);
 		infrastructureClasses.add(EmailClient.class);
 		infrastructureClasses.add(PaymentClient.class);
 		return infrastructureClasses;
 	}
 
 }
 </pre> 
 <p> For more (detailed) examples see the <a href="09-Introspect-Application-Projects">IntrospectApplicationProjects</a> section. </p> 
 <p></p> 
 <h2 id="TheIntrospectFramework_StartingANewIntrospectProject">Starting a new Introspect Project</h2> 
 <p></p> 
 <p></p> 
</div>