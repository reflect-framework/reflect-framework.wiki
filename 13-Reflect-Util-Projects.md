<div id="content">
 <h1 id="ReflectUtilProjects">Reflect Util Projects</h1> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-core_src_main_java_nth_reflect_fw_documentation_reflectutilprojects.java"></a> <a href="13-Reflect-Util-Projects#ReflectUtilProjects">ReflectUtilProjects</a> are reusable Java components that are or can be used in ReflectApplications. Most <a href="13-Reflect-Util-Projects#ReflectUtilProjects">ReflectUtilProjects</a> do not require (have no dependencies with) the <a href="01-The-Reflect-Framework#TheReflectFramework">ReflectFramework</a>. </p>
 <p> </p> 
 <h2 id="ReflectUtilProjects_Reflectutilmavenplugin">reflect-util-maven-plugin</h2> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-maven-plugin_src_main_java_nth_reflect_util_maven_plugin_reflectutilmavenplugin.java"></a> <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a> can be used to execute goals for a <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a>. </p> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_AddingAReflectUtilMavenPluginToAReflectApplication">Adding a <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a> to a <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a></h3> Add the following XML tags to the pom.xml file: 
 <pre>
 &lt;build&gt;
 	&lt;plugins&gt;
 		&lt;plugin&gt;
 			&lt;groupId&gt;com.github.reflect-framework&lt;/groupId&gt;
 			&lt;version&gt;0.0.2-SNAPSHOT&lt;/version&gt;
 			&lt;artifactId&gt;reflect-util-maven-plugin&lt;/artifactId&gt;
		&lt;/plugin&gt;
	&lt;/plugins&gt;
 &lt;/build&gt;}
 </pre> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_ExecutingAReflectUtilMavenPluginGoal">Executing a <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a> goal</h3> 
 <ul> 
  <li>In Eclipse you can execute goals by right clicking the project, selecting Debug as, Maven build... and entering the goal.<br /> e.g.: com.github.reflect-framework:reflect-util-maven-plugin:<a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdateLanguageFilesGoal">UpdateLanguageFiles</a></li> 
  <li>You can also open a command console, go to the project folder and enter mvn followed by the goal.<br /> e.g.:mvn com.github.reflect-framework:reflect-util-maven-plugin:<a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdateLanguageFilesGoal">UpdateLanguageFiles</a> </li> 
 </ul> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_UpdateLanguageFilesGoal"><a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdateLanguageFilesGoal">UpdateLanguageFiles</a> goal</h3> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-maven-plugin_src_main_java_nth_reflect_util_maven_plugin_language_files_updatelanguagefiles.java"></a> The <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a>: <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdateLanguageFilesGoal">UpdateLanguageFiles</a> goal will: </p> 
 <ul> 
  <li>Find all texts within a <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a> that will need to be translated</li> 
  <li>Adds key and text values for text that where not already translated to the <a href="06-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a>. New text values will start with the @(at) symbol to indicate that the English default text (derived from the code or a annotation) needs to be translated to another language.</li> 
  <li>Adds the &quot;deprecated.&quot; prefix to the key's for deprecated text that where where already translated but are no longer in use in the code.</li> 
 </ul> 
 <p> A new <a href="06-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a> is created by creating a new empty text file (e.g. src/test/resources/language_de.properties for the German language). New or empty <a href="06-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a> or existing <a href="06-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a> can be updated by executing the <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdateLanguageFilesGoal">UpdateLanguageFiles</a> goal when when changes to the <a href="04-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a>s and <a href="03-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s have been completed. The files can then be translated. </p> 
 <p> You can execute the <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdateLanguageFilesGoal">UpdateLanguageFiles</a> goal after installing the <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a>. The Maven goal can than be executed: com.github.reflect-framework:reflect-util-maven-plugin:updateLanguageFiles </p> 
 <p></p> 
 <p></p> 
 <p> </p> 
 <h2 id="ReflectUtilProjects_Reflectutilrandomgenerator">reflect-util-random-generator</h2> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-random-generator_src_main_java_nth_reflect_util_random_random.java"></a> A Factory for creating <a href="ReferenceName_reflect-framework_reflect_reflect-util-random-generator_src_main_java_nth_reflect_util_random_randomgenerator.java">RandomGenerator</a>s to generate many types of random objects using a fluent interface </p> 
 <p> </p> 
 <h2 id="ReflectUtilProjects_Reflectutilregex">reflect-util-regex</h2> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-unit-regex_src_main_java_nth_reflect_util_regex_regex.java"></a> A <a href="http://en.wikipedia.org/wiki/Fluent_interface">Fluent interface</a> to create regular expressions (see <a href="ReferenceName_Pattern">Pattern</a>) </p> 
 <p> </p> 
 <h2 id="ReflectUtilProjects_Reflectutiljavaarchivescanner">reflect-util-java-archive-scanner</h2> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-java-archive-scanner_src_main_java_com_reflect_util_java_archive_javaarchivescanner.java"></a> The <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutiljavaarchivescanner">JavaArchiveScanner</a> is a library for scanning Java archives (jar,war,ear files or folders with classes) for classes or class members (fields, methods or properties) using a filter and a <a href="ReferenceName_reflect-framework_reflect_reflect-util-java-archive-scanner_src_main_java_com_reflect_util_java_archive_consumer_collector.java">Collector</a> </p> 
 <p> </p> 
 <h2 id="ReflectUtilProjects_Reflectutilenglishplural">reflect-util-english-plural</h2> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-english-plural_src_main_java_nth_reflect_util_english_plural_englishplural.java"></a> <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilenglishplural">EnglishPlural</a> converts a English singular noun to a plural form by a set of rules. Note this is on best effort. Not all forms are covered! <br /> Based on <a href="https://www.grammarly.com/blog/plural-nouns/">https://www.grammarly.com/blog/plural-nouns/</a> </p> 
 <p></p> 
</div>