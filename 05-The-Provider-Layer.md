<div id="content">
 <h1 id="TheProviderLayer">The Provider Layer</h1> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_providerlayer.java"></a> </p>
 <p> The <a href="ReferenceName_ProviderLayer">ProviderLayer</a> contains <a href="ReferenceName_Provider">Provider</a> objects that provide generic <a href="ReferenceName_ReflectFramework">ReflectFramework</a> capabilities (<a href="cross cutting concerns">cross cutting concerns</a>) to support the higher layers (see <a href="ReferenceName_ReflectArchitecture">ReflectArchitecture</a>) </p> 
 <p> The <a href="ReferenceName_ProviderContainer">ProviderContainer</a> is an <a href="ReferenceName_DependencyInjectionContainer">DependencyInjectionContainer</a> that represents the <a href="ReferenceName_ProviderLayer">ProviderLayer</a> and holds and manages <a href="ReferenceName_Provider">Provider</a> Objects. </p> 
 <p></p> 
 <p> Note that this layer is the bottom layer (see <a href="ReferenceName_ReflectArchitecture">ReflectArchitecture</a> ), which means that objects in the upper layers may haved references to <a href="ReferenceName_Provider">Provider</a>Objects, but not visa versa! </p> 
 <h2 id="TheProviderLayer_ProviderObjects">Provider Objects</h2> 
 <p> <a id="ReferenceName_reflect_reflect-core_src_main_java_nth_reflect_fw_layer5provider_authorization_authorizationprovider.java"></a> </p> 
 <p> <a href="https://en.wikipedia.org/wiki/Authorization_(computer_access_control)">Authorization</a>, means the ability to control what an individual user can see and do within an application, based upon their identity and the role(s) assigned to them. </p> The 
 <a href="ReferenceName_AuthorizationProvider">AuthorizationProvider</a> facilitates this with methods: 
 <ul> 
  <li> <a href="ReferenceName_AuthorizationProvider">AuthorizationProvider.getCurrentUserName()</a></li> 
  <li> <a href="ReferenceName_AuthorizationProvider">AuthorizationProvider.userInRole(String userRole)</a></li> 
 </ul> 
 <h3 id="TheProviderLayer_ProviderObjects_TypesOfAuthorizationProvider">Types of AuthorizationProvider</h3> There can be different types of 
 <a href="ReferenceName_AuthorizationProvider">AuthorizationProvider</a> implementations, depending on the authorization mechanism you prefer. In example: you could write an implementation that uses: 
 <ul> 
  <li>hard coded authorization</li> 
  <li>file based authorization</li> 
  <li>database authorization</li> 
  <li>web container authorization (e.g. <a href="https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html">Apache Tomcat Realm</a>)</li> 
  <li><a href="https://nl.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol">LDAP</a></li> 
  <li><a href="https://nl.wikipedia.org/wiki/Active_Directory">Active directory</a></li> 
  <li>or other</li> 
 </ul> An example of a basic hard coded validation 
 <pre>
 public class AuthorizationProviderTestObject implements AuthorizationProvider {
 
 	private final List&lt;UserTestObject&gt; users;
 	private UserTestObject currentUser;
 
 	public AuthorizationProviderTestObject() {
 		users = new ArrayList&lt;&gt;();
 		users.add(new UserTestObject(&quot;carla&quot;, &quot;pasword1&quot;, &quot;salesmanager&quot;));
 		users.add(new UserTestObject(&quot;john&quot;, &quot;pasword2&quot;, &quot;customer&quot;));
 	}
 
 	public void login(String userName, String password)
 			throws InvalidNameOrPasswordException {
 		for (UserTestObject user : users) {
 			if (user.isValid(userName, password)) {
 				currentUser = user;
 				return;
 			}
 		}
 		throw new InvalidNameOrPasswordException();
 	}
 
 	@Override
 	public String getCurrentUserName() {
 		return currentUser == null ? &quot;&quot; : currentUser.getName();
 	}
 
 	@Override
 	public boolean userInRole(String role) {
 		return currentUser == null ? false : currentUser.inRole(role);
 	}
 
 }
 
 </pre> 
 <h3 id="TheProviderLayer_ProviderObjects_RegisteringAnAuthorizationProvider">Registering an AuthorizationProvider</h3> 
 <p> The <a href="ReferenceName_AuthorizationProvider">AuthorizationProvider</a> is registered to the framework with the <a href="ReferenceName_ReflectApplication">ReflectApplication.getAuthorizationProviderClass()</a> method. By default it returns the <a href="ReferenceName_DefaultAuthorizationProvider">DefaultAuthorizationProvider</a>, which always returns true on the <a href="ReferenceName_">userInRole(String)</a> method. You can register another <a href="ReferenceName_AuthorizationProvider">AuthorizationProvider</a> implementation by overriding the <a href="ReferenceName_ReflectApplication">ReflectApplication.getAuthorizationProviderClass()</a> method. </p> 
 <h3 id="TheProviderLayer_ProviderObjects_UsingAnAuthorizationProvider">Using an AuthorizationProvider</h3> 
 <p> The <a href="ReferenceName_AuthorizationProvider">AuthorizationProvider</a> is used by the @Hidden and @Disabled annotations (see <a href="ReferenceName_ObjectBehavior">ObjectBehavior</a>). If you want to use the <a href="ReferenceName_AuthorizationProvider">AuthorizationProvider</a> in your code you need to inject it into your object (see <a href="ReferenceName_ConstructionInjection">ConstructionInjection</a>) </p> 
 <p></p> 
 <p></p> 
</div>