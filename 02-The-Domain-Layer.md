<div id="content">
 <h1 id="TheDomainLayer">The Domain Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainlayer.java"></a> The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainlayer.java">DomainLayer</a> is the heart of any <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_reflectapplication.java">ReflectApplication</a>. The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainlayer.java">DomainLayer</a> represents: </p>
 <ul> 
  <li>The concepts of the business</li> 
  <li>The business rules</li> 
  <li>The state that reflects the business situation</li> 
 </ul> Because there is many debate on the naming within a layered architecture, the domain layer is sometimes also called: 
 <ul> 
  <li><a href="http://en.wikipedia.org/wiki/Business_logic">Business</a> layer</li> 
  <li><a href="http://en.wikipedia.org/wiki/Business_logic">Business logic</a> layer</li> 
  <li><a href="http://en.wikipedia.org/wiki/Domain_model">Domain model</a> layer</li> 
 </ul> 
 <p> The domain layer is basically where all the domain objects are. The <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domaincontainer.java">DomainContainer</a> is an <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_container_dependencyinjectioncontainer.java">DependencyInjectionContainer</a> that can be used to create and hold <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestdomainobject.java">DomainObject</a>'s that need dependency injection. </p> Note that the 
 <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer3domain_domainlayer.java">DomainLayer</a> is a middle layer (see 
 <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectarchitecture.java">ReflectArchitecture</a>): 
 <ul> 
  <li>The <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestdomainobject.java">DomainObject</a>s have NO references to objects in the upper <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer1userinterface_userinterfacelayer.java">UserInterfaceLayer</a> nor <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer2service_servicelayer.java">ServiceLayer</a></li> 
  <li>The <a href="ReferenceName_reflect_reflect-core_src_test_java_nth_reflect_fw_junit_layer1userinterface_controller_userinterfacecontrollertestdomainobject.java">DomainObject</a>s may have references to the objects in the lower <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer4infrastructure_infrastructurelayer.java">InfrastructureLayer</a> or <a href="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer.java">ProviderLayer</a>, but not visa versa!</li> 
 </ul> 
 <h2 id="TheDomainLayer_DomainObjects">Domain Objects</h2> 
 <p> </p> 
 <p></p> 
</div>