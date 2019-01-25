<div id="content">
 <h1>The Service Layer</h1> 
 <p> <a id="reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer"></a> </p>
 <p> The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer">ServiceLayer</a> (sometimes also called application layer) gives the user access to the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainobject">DomainObject</a>s so that the user can work on them. </p> 
 <p>The <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicecontainer">ServiceContainer</a> is an <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_container_dependencyinjectioncontainer">DependencyInjectionContainer</a> that represents the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer">ServiceLayer</a> and holds and manages <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject">ServiceObject</a>s. </p> 
 <p> Note that the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer">ServiceLayer</a> is a middle layer (see <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectarchitecture">ReflectArchitecture</a>): </p> 
 <ul> 
  <li> The <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject">ServiceObject</a>s have NO references to objects in the <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_userinterfacelayer">UserInterfaceLayer</a></li> 
  <li>The <a href="#reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject">ServiceObject</a>s may have references to the objects in the lower <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainlayer">DomainLayer</a>, <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructurelayer">InfrastructureLayer</a> and <a href="#reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer">ProviderLayer</a>, but not visa versa!</li> 
 </ul> 
 <p></p> 
 <h2>Service Objects</h2> 
 <p> </p> 
 <p></p> 
</div>