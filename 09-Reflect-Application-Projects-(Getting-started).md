<div id="content">
 <h1 id="ReflectApplicationProjectsGettingStarted">Reflect Application Projects (Getting started)</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectapplicationprojects.java"></a> </p>
 <p> There are different implementations of the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication.java">ReflectApplication</a> class, to support different type of applications (e.g. for the command line, desktop, mobile devices, web environments). This chapter will explain the different <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication.java">ReflectApplication</a>, and how to get started with them. If needed you can of course write your own implementation of the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication.java">ReflectApplication</a> class. </p> 
 <h2 id="ReflectApplicationProjectsGettingStarted_ReflectForJUnit">Reflect for JUnit</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_junit_reflectapplicationforjunit.java"></a> The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_junit_reflectapplicationforjunit.java">ReflectApplicationForJUnit</a> is created to be used for <a href="http://en.wikipedia.org/wiki/JUnit">JUnit tests</a>. Its big advantage over using one of the other <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication.java">ReflectApplication</a> implementations in a JUnit test is that the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_junit_reflectapplicationforjunit.java">ReflectApplicationForJUnit</a>: </p> 
 <ul> 
  <li>Does not have a <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_userinterfacelayer.java">UserInterfaceLayer</a>, because it is not needed for testing. None of the <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject.java">ServiceObject</a>s, <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestdomainobject.java">DomainObject</a>'s <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject.java">InfrastructureObject</a>, <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_language_defaultlanguageprovider.java">Provider</a> Objects that you create or maintain do know the UserTestObject Interface (see <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectarchitecture.java">ReflectArchitecture</a>). We do not need to test the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework.java">ReflectFramework</a> <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_userinterfacelayer.java">UserInterfaceLayer</a> if we assume it works as it should.</li> 
  <li>You only need to register the classes that need testing. You register classes by overriding the get...Class or get...Classes methods in the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_junit_reflectapplicationforjunit.java">ReflectApplicationForJUnit</a> class</li> 
 </ul> 
 <p> If you are new to JUnit test I recommend to watch one of the many instruction video's on the Internet. Your IDE most likely supports you with implementing and running JUnit tests (and if not you can probably download a plug-in for it) </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_ReflectForJUnit_HowToDownloadAReflectForJUnitDemoProject">How to download a ReflectForJUnit demo project</h3> 
 <p> TODO </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_ReflectForJUnit_HowToCreateANewReflectForJUnitProject">How to create a new ReflectForJUnit project</h3> 
 <p> TODO </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_ReflectForJUnit_ExampleOfATestingAServiceObjectAndInfrastructureMockUpObjectInAJUnitTestCase">Example of a testing a ServiceObject and InfrastructureMockUpObject in a JUnit test case</h3> 
 <pre>
 public class ProductServiceTest {
 
 	private ProductService productService;
 
 	@Before
 	public void setUp() throws Exception {
 		DependencyInjectionContainer container = new ReflectApplicationForJUnit()
 				.addServiceClass(ProductService.class)
 				.addInfrastructureClass(ProductRepositoryMockup.class)
              .createContainer();
 		productService = container.get(ProductService.class);
 	}
 
 	@Test
 	public void bestSellingProductsTest() {
 		List&lt;Product&gt; products = productService.bestSellingProducts();
 		// assert method calls ...
 	}
 
 	// other test methods ...
 }
 
 </pre> 
 <p></p> 
 <p></p> 
 <h2 id="ReflectApplicationProjectsGettingStarted_ReflectForCommandLine">Reflect for CommandLine</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-for-commandline_src_main_java_nth_reflect_fw_ui_commandline_reflectapplicationforcommandline.java"></a> </p> 
 <p> The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication.java">ReflectApplication</a> is an implementation of the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework.java">ReflectFramework</a> for <a href="https://en.wikipedia.org/wiki/Command-line_interface">command line interfaces</a>.<br /> <br /> If you execute the application with parameters it will: </p> 
 <ul> 
  <li>parse the given command line</li> 
  <li>call one of the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_serviceobjectactionmethod.java">ServiceObjectActionMethod</a>'s with an optional parameter</li> 
  <li>Return the result of the method or return a message if a method was successfully executed or not</li> 
  <li>The <a href="ReferenceName_reflect_reflect-for-commandline_src_main_java_nth_reflect_fw_ui_commandline_reflectapplicationforcommandline.java">ReflectApplicationForCommandLine</a> is than terminated (state is lost unless the application stores state somehow)</li> 
 </ul> If you execute the application without parameters it will: 
 <ul> 
  <li>Return a list of possible commands and arguments</li> 
  <li>The <a href="ReferenceName_reflect_reflect-for-commandline_src_main_java_nth_reflect_fw_ui_commandline_reflectapplicationforcommandline.java">ReflectApplicationForCommandLine</a> is than terminated</li> 
 </ul> 
 <p></p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_ReflectForCommandLine_HowToDownloadAReflectForCommandLineDemoProject">How to download a ReflectForCommandLine demo project</h3> 
 <p> TODO </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_ReflectForCommandLine_HowToCreateANewReflectCommandLineProject">How to create a new ReflectCommandLine project</h3> 
 <p> TODO </p> 
 <p></p> 
 <p></p> 
 <h2 id="ReflectApplicationProjectsGettingStarted_ReflectForJavaFx">Reflect for JavaFx</h2> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect_reflect-for-javafx_src_main_java_nth_reflect_fw_javafx_reflectapplicationforjavafx.java"></a> </p> 
 <p> <a href="ReferenceName_reflect_reflect-for-javafx_src_main_java_nth_reflect_fw_javafx_reflectapplicationforjavafx.java">ReflectApplicationForJavaFX</a> is an implementation of the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_reflectframework.java">ReflectFramework</a> that provides a <a href="http://en.wikipedia.org/wiki/Graphical_user_interface"> graphical user interface</a> for a computer with an <a href="https://en.wikipedia.org/wiki/Desktop_environment">desktop environment</a>. It might also be used for mobile devices in the future as well, but porting JavaFX for Android is still somewhat of a problem at the time of this writing. <a href="ReferenceName_reflect_reflect-for-javafx_src_main_java_nth_reflect_fw_javafx_reflectapplicationforjavafx.java">ReflectApplicationForJavaFX</a> tries to comply with the <a href="https://material.io/guidelines/">Google Material Design</a> as much as possible. The application can be used on a <a href="https://en.wikipedia.org/wiki/Desktop_computer">desktop</a>, <a href="https://en.wikipedia.org/wiki/Laptop">lap-top</a>, <a href="https://en.wikipedia.org/wiki/Tablet_computer">tablet</a> or <a href="https://en.wikipedia.org/wiki/Mobile_device">mobile device</a>. It has an <a href="https://en.wikipedia.org/wiki/Responsive_web_design">responsive web design</a>: It optimizes the user interface depending on the size of the <a href="ReferenceName_reflect_reflect-for-javafx_src_main_java_nth_reflect_fw_javafx_control_mainwindow_mainwindow.java">MainWindow</a>. </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_ReflectForJavaFx_HowToDownloadAReflectForJavaFXDemoProject">How to download a ReflectForJavaFX demo project</h3> 
 <p> TODO </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_ReflectForJavaFx_HowToCreateANewReflectForJavaFXProject">How to create a new ReflectForJavaFX project</h3> 
 <p> TODO </p> 
 <p></p> 
 <p></p> 
 <h2 id="ReflectApplicationProjectsGettingStarted_PossibleFutureProjects">Possible future projects</h2> 
 <p> This is a list of possible future projects (still to be developed) </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_PossibleFutureProjects_ReflectForAndroid">Reflect for Android</h3> 
 <p> An application with a <a href="http://en.wikipedia.org/wiki/Graphical_user_interface"> graphical user interface</a> for <a href="https://en.wikipedia.org/wiki/Mobile_device">mobile devices</a> such as <a href="https://en.wikipedia.org/wiki/Smartphone">smart phones</a> and <a href="https://en.wikipedia.org/wiki/Tablet_computer">tablets</a>. </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_PossibleFutureProjects_ReflectForVaadin">Reflect for Vaadin</h3> 
 <p> A <a href="https://en.wikipedia.org/wiki/Web_application">web application</a> with a <a href="http://en.wikipedia.org/wiki/Graphical_user_interface">graphical user interface</a> for <a href="https://en.wikipedia.org/wiki/Web_browser">web browsers</a> </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_PossibleFutureProjects_ReflectForSOAP">Reflect for SOAP</h3> 
 <p> A <a href="https://en.wikipedia.org/wiki/Web_service">web service</a> that allows other computer applications to interact via the <a href="http://en.wikipedia.org/wiki/SOAP">Simple Object Access Protocol (SOAP)</a> </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_PossibleFutureProjects_ReflectForRESTfullXML">Reflect for RESTfull XML</h3> 
 <p> A <a href="https://en.wikipedia.org/wiki/Web_service">web service</a> that allows other computer applications to interact using <a href="http://en.wikipedia.org/wiki/Representational_state_transfer"> Representational State Transfer (RESTfull)</a> with <a href="https://en.wikipedia.org/wiki/XML">XML</a> </p> 
 <h3 id="ReflectApplicationProjectsGettingStarted_PossibleFutureProjects_ReflectForRESTfullJSON">Reflect for RESTfull JSON</h3> 
 <p> A <a href="https://en.wikipedia.org/wiki/Web_service">web service</a> that allows other computer applications to interact using <a href="http://en.wikipedia.org/wiki/Representational_state_transfer"> Representational State Transfer (RESTfull)</a> with <a href="https://en.wikipedia.org/wiki/JSON">JSON</a> </p> 
 <p></p> 
</div>