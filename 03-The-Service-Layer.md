<div id="content">
 <h1 id="TheServiceLayer">The Service Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer.java"></a> </p>
 <p> The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer.java">ServiceLayer</a> (sometimes also called application layer) gives the user access to the <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestdomainobject.java">DomainObject</a>s so that the user can work on them. </p> 
 <p>The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicecontainer.java">ServiceContainer</a> is an <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_container_dependencyinjectioncontainer.java">DependencyInjectionContainer</a> that represents the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer.java">ServiceLayer</a> and holds and manages <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject.java">ServiceObject</a>s. </p> 
 <p> Note that the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer.java">ServiceLayer</a> is a middle layer (see <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectarchitecture.java">ReflectArchitecture</a>): </p> 
 <ul> 
  <li> The <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject.java">ServiceObject</a>s have NO references to objects in the <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_userinterfacelayer.java">UserInterfaceLayer</a></li> 
  <li>The <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject.java">ServiceObject</a>s may have references to the objects in the lower <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainlayer.java">DomainLayer</a>, <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructurelayer.java">InfrastructureLayer</a> and <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer.java">ProviderLayer</a>, but not visa versa!</li> 
 </ul> 
 <p></p> 
 <h2 id="TheServiceLayer_ServiceObjects">Service Objects</h2> 
 <p> </p> 
 <p></p> 
</div>