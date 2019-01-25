<div id="content">
 <h1 id="TheServiceLayer">The Service Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer.java"></a> </p>
 <p> The <a href="#TheServiceLayer">ServiceLayer</a> (sometimes also called application layer) gives the user access to the <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestdomainobject.java">DomainObject</a>s so that the user can work on them. </p> 
 <p>The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicecontainer.java">ServiceContainer</a> is an <a href="#TheReflectFramework_DependencyInjectionContainer">DependencyInjectionContainer</a> that represents the <a href="#TheServiceLayer">ServiceLayer</a> and holds and manages <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject.java">ServiceObject</a>s. </p> 
 <p> Note that the <a href="#TheServiceLayer">ServiceLayer</a> is a middle layer (see <a href="#TheReflectFramework_ArchitectureOfAnReflectApplication">ReflectArchitecture</a>): </p> 
 <ul> 
  <li> The <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject.java">ServiceObject</a>s have NO references to objects in the <a href="#TheUserInterfaceLayer">UserInterfaceLayer</a></li> 
  <li>The <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestserviceobject.java">ServiceObject</a>s may have references to the objects in the lower <a href="#TheDomainLayer">DomainLayer</a>, <a href="#TheInfrastructureLayer">InfrastructureLayer</a> and <a href="#TheProviderLayer">ProviderLayer</a>, but not visa versa!</li> 
 </ul> 
 <p></p> 
 <h2 id="TheServiceLayer_ServiceObjects">Service Objects</h2> 
 <p> </p> 
 <p></p> 
</div>