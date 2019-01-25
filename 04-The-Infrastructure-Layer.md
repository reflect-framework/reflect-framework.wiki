<div id="content">
 <h1>The Infrastructure Layer</h1> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructurelayer"></a> </p>
 <p> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructurelayer">InfrastructureLayer</a> contains <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>'s that provide generic technical capabilities to support the higher layers. </p> 
 <p> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructurelayer">InfrastructureLayer</a> is also know as: </p> 
 <ul> 
  <li><a href="http://en.wikipedia.org/wiki/Data_access_layer">Data access layer</a></li> 
  <li><a href="http://en.wikipedia.org/wiki/Persistence_layer">Persistence layer</a></li> 
  <li>Logging Layer</li> 
  <li>Networking Layer</li> 
  <li>And other services which are required to support the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer">ServiceLayer</a> or <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainlayer">DomainLayer</a></li> 
 </ul> 
 <p></p> 
 <p> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructurecontainer">InfrastructureContainer</a> is an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_container_dependencyinjectioncontainer">DependencyInjectionContainer</a> that represents the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructurelayer">InfrastructureLayer</a> and holds and manages <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s.<br /> </p> Note that the 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructurelayer">InfrastructureLayer</a> is a middle layer (see 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectarchitecture">ReflectArchitecture</a>): 
 <ul> 
  <li> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s have NO references to objects in the upper <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_userinterfacelayer">UserInterfaceLayer</a>, <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer">ServiceLayer</a> nor <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainlayer">DomainLayer</a></li> 
  <li>The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s may have references to the objects in the lower <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer">ProviderLayer</a>, but not visa versa!</li> 
 </ul> 
 <h2>Infrastructure Objects</h2> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject"></a> </p> 
 <p> <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s provide generic technical capabilities to support the higher layers. <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s communicate with other systems such as external hardware (like disks), databases, web-services, etc... </p> 
 <h3>Function and naming of InfrastructureObjects</h3> 
 <p> The name of an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s depends on what it does. It is common practice to use the following naming: </p> 
 <ul> 
  <li>Communicating with a <a href="https://en.wikipedia.org/wiki/Database">database</a>:<br /> class names end with 'Repository', e.g.: CustomerRepository, OrderRepository, etc...</li> 
  <li>Communicating with a <a href="https://en.wikipedia.org/?title=Web_servicehttps://en.wikipedia.org/?title=Web_service">web-service</a>:<br /> class names end with 'Client', e.g.: EmailClient, GoogleMapsClient, SOAPClient, etc..</li> 
  <li>Creating objects with a <a href="https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)">factory</a> class:<br /> class names end with 'RandomGenerator', e.g.: ReportFactory, etc..</li> 
  <li><a href="https://en.wikipedia.org/wiki/Logfile">Logging</a>:<br /> class names end with 'Logger'</li> 
 </ul> 
 <p></p> 
 <h3>Infrastructure Object Presentation</h3> 
 <p> The methods of infrastructure object are unknown to the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_controller_userinterfacecontroller">UserInterfaceController</a> and are not displayed on the <a href="https://en.wikipedia.org/wiki/User_interface">UserTestObject Interface</a>. * </p> 
 <h3>Construction</h3> 
 <p> The principle of “naked objects” is that any <a href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">'Plain Old Java Object' (POJO)</a> can function as a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>. In other words: a <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a> class does not have to inherit from any special class, nor implement any particular interface, nor have any specific attributes. </p> 
 <p> You can: </p> 
 <ul> 
  <li>write new <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s.</li> 
  <li>reuse <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s from existing projects</li> 
  <li>use or extend one of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s of one of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectinfrastructureprojects">ReflectInfrastructureProjects</a>. Open the type hierarchy of the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>, to see all these convenience classes</li> 
  <li>or use or extend <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s from other (open source) projects</li> 
 </ul> 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructureobject">InfrastructureObject</a>s can have references to other objects. These objects are injected into the InfrastructureObjects (see the 
 <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_container_constructioninjection">ConstructionInjection</a> section.) 
 <p></p> 
 <p></p> 
 <p></p> 
</div>