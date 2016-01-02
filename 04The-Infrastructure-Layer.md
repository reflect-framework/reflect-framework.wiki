<div id="content">
 <h1 id="TheInfrastructureLayer">The Infrastructure Layer</h1> 
 <p><a id="Reference_InfrastructureLayer"></a> </p>
 <p> The <a href="TODO">InfrastructureLayer</a> contains <a href="TODO">InfrastructureObject</a>'s that provide generic technical capabilities to support the higher layers. </p> 
 <p> The <a href="TODO">InfrastructureLayer</a> is also know as: </p> 
 <ul> 
  <li><a href="http://en.wikipedia.org/wiki/Data_access_layer">Data access layer</a></li> 
  <li><a href="http://en.wikipedia.org/wiki/Persistence_layer">Persistence layer</a></li> 
  <li>Logging Layer</li> 
  <li>Networking Layer</li> 
  <li>And other services which are required to support the <a href="TODO">ServiceLayer</a> or <a href="TODO">DomainLayer</a></li> 
 </ul> 
 <p></p> 
 <p> The <a>InfrastructureContainer</a> is an <a href="TODO">DependencyInjectionContainer</a> that represents the <a href="TODO">InfrastructureLayer</a> and holds and manages <a href="TODO">InfrastructureObject</a>s.<br /> </p> Note that the 
 <a href="TODO">InfrastructureLayer</a> is a middle layer (see 
 <a href="TODO">IntrospectArchitecture</a>): 
 <ul> 
  <li> The <a href="TODO">InfrastructureObject</a>s have NO references to objects in the upper <a href="TODO">UserInterfaceLayer</a>, <a href="TODO">ServiceLayer</a> nor <a href="TODO">DomainLayer</a></li> 
  <li>The <a href="TODO">InfrastructureObject</a>s may have references to the objects in the lower <a href="TODO">ProviderLayer</a>, but not visa versa!</li> 
 </ul> 
 <h2 id="TheInfrastructureLayer_InfrastructureObjects">Infrastructure Objects</h2> 
 <p><a id="Reference_InfrastructureObject"></a> </p>
 <p> <a href="TODO">InfrastructureObject</a>s provide generic technical capabilities to support the higher layers. <a href="TODO">InfrastructureObject</a>s communicate with other systems such as external hardware (like disks), databases, web-services, etc... </p> 
 <h3 id="TheInfrastructureLayer_InfrastructureObjects_FunctionAndNamingOfInfrastructureObjects">Function and naming of InfrastructureObjects</h3> 
 <p> The name of an <a href="TODO">InfrastructureObject</a>s depends on what it does. It is common practice to use the following naming: </p> 
 <ul> 
  <li>Communicating with a <a href="https://en.wikipedia.org/wiki/Database">database</a>:<br /> class names end with 'Repository', e.g.: CustomerRepository, OrderRepository, etc...</li> 
  <li>Communicating with a <a href="https://en.wikipedia.org/?title=Web_servicehttps://en.wikipedia.org/?title=Web_service">web-service</a>:<br /> class names end with 'Client', e.g.: EmailClient, GoogleMapsClient, SOAPClient, etc..</li> 
  <li>Creating objects with a <a href="https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)">factory</a> class:<br /> class names end with 'Factory', e.g.: ReportFactory, etc..</li> 
  <li><a href="https://en.wikipedia.org/wiki/Logfile">Logging</a>:<br /> class names end with 'Logger'</li> 
 </ul> 
 <p></p> 
 <h3 id="TheInfrastructureLayer_InfrastructureObjects_Construction">Construction</h3> 
 <p> The principle of “naked objects” is that any <a href="http://en.wikipedia.org/wiki/Plain_Old_Java_Object">'Plain Old Java Object' (POJO)</a> can function as a <a href="TODO">InfrastructureObject</a>. In other words: a <a href="TODO">InfrastructureObject</a> class does not have to inherit from any special class, nor implement any particular interface, nor have any specific attributes. </p> 
 <p> You can: </p> 
 <ul> 
  <li> write new <a href="TODO">InfrastructureObject</a>s.</li> 
  <li>reuse <a href="TODO">InfrastructureObject</a>s from existing projects</li> 
  <li>use or extend one of the <a href="TODO">InfrastructureObject</a>s of one of the <a>Introspect</a>Infrastructure projects. Open the type hierarchy of the <a href="TODO">InfrastructureObject</a>, to see all these convenience classes</li> 
  <li>or use or extend <a href="TODO">InfrastructureObject</a>s from other (open source) projects</li> 
 </ul> 
 <a href="TODO">InfrastructureObject</a>s can have references to other objects. These objects are injected into the InfrastructureObjects (see the 
 <a href="TODO">ConstructionInjection</a> section.) 
 <p></p> 
 <h3 id="TheInfrastructureLayer_InfrastructureObjects_InfrastructureObjectPresentation">Infrastructure Object Presentation</h3> 
 <p> The methods of infrastructure object are unknown to the <a href="TODO">UserInterfaceController</a> and are not displayed on the <a href="https://en.wikipedia.org/wiki/User_interface">User Interface</a>. </p>
 <p></p> 
 <p></p> 
</div>