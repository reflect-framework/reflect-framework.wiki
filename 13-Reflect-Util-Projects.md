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
 			&lt;artifactId&gt;reflect-util-maven-plugin&lt;/artifactId&gt;
 			&lt;!-- Replace version with the latest available version, see https://mvnrepository.com/artifact/com.github.reflect-framework --&gt;
 			&lt;version&gt;0.1&lt;/version&gt;     
		&lt;/plugin&gt;
	&lt;/plugins&gt;
 &lt;/build&gt;
 </pre> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_ExecutingAReflectUtilMavenPluginGoal">Executing a <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a> goal</h3> 
 <ul> 
  <li>In Eclipse you can execute goals by right clicking the project, selecting Debug as, Maven build... and entering the goal.<br /> e.g.: com.github.reflect-framework:reflect-util-maven-plugin:updateLanguageFiles</li> 
  <li>You can also open a command console, go to the project folder and enter mvn followed by the goal.<br /> e.g.:mvn com.github.reflect-framework:reflect-util-maven-plugin:updateLanguageFiles </li> 
 </ul> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-maven-plugin_src_main_java_nth_reflect_util_maven_plugin_githubdoc_githubdocumentationgoal.java"></a> </p> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_GitHubDocumentationGoals">Git Hub Documentation goals</h3> 
 <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_ExecutingAReflectUtilMavenPluginGoal">GitHubDocumentationGoal</a>s read 
 <a href="http://en.wikipedia.org/wiki/Javadoc">JavaDoc</a> of given class or interface source files and convert these to: 
 <ul> 
  <li><a href="https://guides.github.com/features/wikis/">Git Hub Wiki pages</a></li> 
  <li><a href="https://pages.github.com/">Git Hub Web pages</a></li> 
 </ul> Only the class or interface description (the 
 <a href="http://en.wikipedia.org/wiki/Javadoc">JavaDoc</a> before the class or interface keyword) is used. 
 <a href="http://en.wikipedia.org/wiki/Javadoc">JavaDoc</a> of fields and methods or other members are not included. 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_TheAdvantages">The advantages</h3> 
 <ul> 
  <li>All your project documentation will be consistent (JavaDoc, manual, web site and Wiki)</li> 
  <li>All your project documentation is directly available to the developer in the form of JavaDoc</li> 
  <li>Basic formating can be used with HTML in JavaDoc</li> 
  <li>GitHub Html page and or Wiki pages can automatically be committed (uploaded)</li> 
  <li>All your project documentation is spelling checked and grammar checked when during editing (basic functionality of most EDI's)</li> 
 </ul> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_CreatingGitHubRepositories">Creating GitHub Repositories</h3> 
 <p> Getting started from scratch: </p> 
 <ul> 
  <li>Create a GitHub account via https://github.com/join</li> 
  <li>Create a GitHub project via https://github.com/new</li> 
  <li>Clone the GitHub project repository ( https://github.com/{GIT_HUB_USER_NAME}/{REPOSITORY_NAME}.git) with your <a href="https://nl.wikipedia.org/wiki/Integrated_development_environment">IDE</a> to your local hard disk</li> 
 </ul> 
 <p></p> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_MakingDocumentation">Making documentation</h3> 
 <ul> 
  <li>Add documentation in the JavaDoc of your classes. </li> 
  <li>Create a class or interface that ties all the documentation together. This Class or Interface file must contain JavaDoc with {@insert} tags to refer to other Classes or Interfaces with JavaDoc that needs to be included into the documentation. See the JavaDoc of the <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a> class as an example</li> 
  <li>Updating the documentation to the GitHub server when the JavaDoc has been updated (see next chapters).</li> 
 </ul> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_Conventions">Conventions</h3> 
 <ul> 
  <li>You can use images with the HTM tag &lt;img href=&quot;pictureName.png&quot;&gt;. This image must be located in the same package.</li> 
  <li>You can include a main picture, which will be added at the beginning of the documentation. This image must have the same name as the class name, have the png extension and be located in the same package.</li> 
  <li>You can insert other class or interface files using the Javadoc in-line tag @insert</li> 
  <li>You can include <a href="ReferenceName_Chapter">Chapter</a>s by adding a MaterialAppBarTitle between &lt;H1&gt; &lt;/H1&gt; tags</li> 
  <li>You can include <a href="ReferenceName_SubChapter">SubChapter</a>s by adding a MaterialAppBarTitle between &lt;H2&gt; &lt;/H2&gt; tags</li> 
  <li>You can include <a href="ReferenceName_SubSubChapter">SubSubChapter</a>s by adding a MaterialAppBarTitle between &lt;H3&gt; &lt;/H3&gt; tags. Sub <a href="ReferenceName_SubSubChapter">SubSubChapter</a>s are normally not rendered in the table of contents</li> 
  <li>It is good practice to create a documentation class that ties all the java files together in one document.</li> 
 </ul> 
 <p></p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-maven-plugin_src_main_java_nth_reflect_util_maven_plugin_githubdoc_wiki_updategithubwikipagegoal.java"></a> </p> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWiki">Updating documentation on GitHub Wiki</h3> 
 <p> You first you need to clone your Github Wiki repository (e.g. https://github.com/{GIT_HUB_USER_NAME}/{REPOSITORY_NAME}.wiki.git) with your <a href="https://nl.wikipedia.org/wiki/Integrated_development_environment">IDE</a> to your local hard disk. This you only need to do once. </p> 
 <p> You can than update the documentation to the GitHub Wiki by running the <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWiki">UpdateGitHubWikiPageGoal</a> with the following Maven command: </p> 
 <pre>
 mvn com.github.reflect-framework:reflect-util-maven-plugin:updateGitWikiPages -DdocumentationRootClassName={CLASS_NAME_OF_DOCUMENTATION_ROOT} -DlocalGitHubWikiRepository={FILE_LOCATION_LOCAL_GIT_HUB_WIKI_REPOSITORY} -DgitHubUserName={GIT_HUB_USER_NAME} -DgitHubPassword={GIT_HUB_PASSWORD}
 </pre> Where: 
 <ul> 
  <li>{CLASS_NAME_OF_DOCUMENTATION_ROOT}: The name of the class or interface that is the root of your documentation that ties in all this other documentation classes or interfaces with help of the in line insert tag. E.G.&quot;ReflectDocumentation&quot;</li> 
  <li>{FILE_LOCATION_LOCAL_GIT_HUB_WIKI_REPOSITORY}: Local file location of the GitHub repository for the Wiki pages. E.g.:&quot;C:/Users/superman/.git/reflect-framework.wiki&quot;</li> 
  <li>{GIT_HUB_USER_NAME}: UserTestObject name of GitHub account. E.g.:&quot;superman&quot;</li> 
  <li>{GIT_HUB_PASSWORD}: Password of GitHub account. E.g.:&quot;superSecret&quot;</li> 
 </ul> 
 <p> The <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWiki">UpdateGitHubWikiPageGoal</a> will then parse the JavaDoc of the {CLASS_NAME_OF_DOCUMENTATION_ROOT} and generate Wiki pages into the local GitHub {FILE_LOCATION_LOCAL_GIT_HUB_WIKI_REPOSITORY}. This GitHub repository will then be committed and pushed onto the GitHub server (effectively publishing the Wiki documentation). </p> The updated GitHub Wiki documentation can then be found at https://github.com/{GIT_HUB_USER_NAME}/{REPOSITORY_NAME}/wiki 
 <p></p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-maven-plugin_src_main_java_nth_reflect_util_maven_plugin_githubdoc_wiki_updategithubwikipagegoal.java"></a> </p> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWiki">Updating documentation on GitHub Wiki</h3> 
 <p> You first you need to clone your Github Wiki repository (e.g. https://github.com/{GIT_HUB_USER_NAME}/{REPOSITORY_NAME}.wiki.git) with your <a href="https://nl.wikipedia.org/wiki/Integrated_development_environment">IDE</a> to your local hard disk. This you only need to do once. </p> 
 <p> You can than update the documentation to the GitHub Wiki by running the <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWiki">UpdateGitHubWikiPageGoal</a> with the following Maven command: </p> 
 <pre>
 mvn com.github.reflect-framework:reflect-util-maven-plugin:updateGitWikiPages -DdocumentationRootClassName={CLASS_NAME_OF_DOCUMENTATION_ROOT} -DlocalGitHubWikiRepository={FILE_LOCATION_LOCAL_GIT_HUB_WIKI_REPOSITORY} -DgitHubUserName={GIT_HUB_USER_NAME} -DgitHubPassword={GIT_HUB_PASSWORD}
 </pre> Where: 
 <ul> 
  <li>{CLASS_NAME_OF_DOCUMENTATION_ROOT}: The name of the class or interface that is the root of your documentation that ties in all this other documentation classes or interfaces with help of the in line insert tag. E.G.&quot;ReflectDocumentation&quot;</li> 
  <li>{FILE_LOCATION_LOCAL_GIT_HUB_WIKI_REPOSITORY}: Local file location of the GitHub repository for the Wiki pages. E.g.:&quot;C:/Users/superman/.git/reflect-framework.wiki&quot;</li> 
  <li>{GIT_HUB_USER_NAME}: UserTestObject name of GitHub account. E.g.:&quot;superman&quot;</li> 
  <li>{GIT_HUB_PASSWORD}: Password of GitHub account. E.g.:&quot;superSecret&quot;</li> 
 </ul> 
 <p> The <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWiki">UpdateGitHubWikiPageGoal</a> will then parse the JavaDoc of the {CLASS_NAME_OF_DOCUMENTATION_ROOT} and generate Wiki pages into the local GitHub {FILE_LOCATION_LOCAL_GIT_HUB_WIKI_REPOSITORY}. This GitHub repository will then be committed and pushed onto the GitHub server (effectively publishing the Wiki documentation). </p> The updated GitHub Wiki documentation can then be found at https://github.com/{GIT_HUB_USER_NAME}/{REPOSITORY_NAME}/wiki 
 <p></p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-maven-plugin_src_main_java_nth_reflect_util_maven_plugin_githubdoc_wikiandweb_updategithubwikiandwebpagesgoal.java"></a> </p> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWikiAndGitHubWeb">Updating documentation on GitHub Wiki and GitHub Web</h3> The 
 <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWiki">UpdateGitHubWikiAndWebPagesGoal</a> executes both 
 <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWiki">UpdateGitHubWikiPageGoal</a> and 
 <a href="ReferenceName_reflect-framework_reflect_reflect-util-maven-plugin_src_main_java_nth_reflect_util_maven_plugin_githubdoc_web_updategithubwebpagegoal.java">UpdateGitHubWebPageGoal</a>. 
 <p></p> 
 <p> </p> 
 <p> <a id="ReferenceName_reflect-framework_reflect_reflect-util-maven-plugin_src_main_java_nth_reflect_util_maven_plugin_language_files_updatelanguagefiles.java"></a> </p> 
 <h3 id="ReflectUtilProjects_Reflectutilmavenplugin_UpdateLanguageFilesGoal">updateLanguageFiles goal</h3> The 
 <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a>: 
 <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWikiAndGitHubWeb">UpdateLanguageFiles</a> goal will: 
 <ul> 
  <li>Find all texts within a <a href="01-The-Reflect-Framework#TheReflectFramework_TheReflectApplication">ReflectApplication</a> that will need to be translated</li> 
  <li>Adds key and text values for text that where not already translated to the <a href="06-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a>. New text values will start with the @(at) symbol to indicate that the English default text (derived from the code or a annotation) needs to be translated to another language.</li> 
  <li>Adds the &quot;deprecated.&quot; prefix to the key's for deprecated text that where where already translated but are no longer in use in the code.</li> 
 </ul> 
 <p> A new <a href="06-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a> is created by creating a new empty text file (e.g. src/test/resources/language_de.properties for the German language). New or empty <a href="06-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a> or existing <a href="06-The-Provider-Layer#TheProviderLayer_LanguageProvider_LanguagePropertyFiles">LanguagePropertyFile</a> can be updated by executing the <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWikiAndGitHubWeb">UpdateLanguageFiles</a> goal when when changes to the <a href="04-The-Service-Layer#TheServiceLayer_ServiceObjects">ServiceObject</a>s and <a href="03-The-Domain-Layer#TheDomainLayer_DomainObjects">DomainObject</a>s have been completed. The files can then be translated. </p> 
 <p> You can execute the <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin_UpdatingDocumentationOnGitHubWikiAndGitHubWeb">UpdateLanguageFiles</a> goal after installing the <a href="13-Reflect-Util-Projects#ReflectUtilProjects_Reflectutilmavenplugin">ReflectUtilMavenPlugin</a>. The Maven goal can than be executed: com.github.reflect-framework:reflect-util-maven-plugin:updateLanguageFiles </p> 
 <p></p> 
 <p> </p> 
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