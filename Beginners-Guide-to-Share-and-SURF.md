[Alfresco Share][share] is a [Spring MVC][spring-mvc] web application. It includes the [SURF][surf] view resolver. SURF views are defined with five key things:

1. A system for expressing and layering XML [[configuration|SURF Configuration]]
    - These configuration files are found in many locations, primarily in the root of the classpath and in a subfolder of the same called Alfresco. The classpath includes /WEB-INF/classes, but also META-INF from JAR files and a few other locations.
2. A way to describe [[domain objects|SURF Domain Objects]] such as pages, templates, regions, components, etc via XML files
    - These are found in the Share WAR under /WEB-INF/classes/alfresco/site-data
    - ??? Apparently there is a way to define custom domain objects that can then be expressed via similar XML configuration files
3. A way to provide custom REST services via the [[WebScripts framework|WebScripts Framework]]
    - WebScripts are found in the Share WAR under /WEB-INF/classes/alfresco/site-webscripts
4. A declarative way to define how to connect to and authenticate with remote systems
5. A way to describe [[view rendering templates|SURF Templates]] with FreeMarker
    - These templates are found in the Share WAR under /WEB-INF/classes/alfresco/templates

This separation of concerns is not completely clean in-as-much-as WebScripts have their own dedicated XML configuration scheme and and FreeMarker based templating. Domain objects may also contain some configuration elements. Even so, as you would expect, the common configuration system is used to control many aspects of how Share and SURF work. Similarly domain objects reference WebScrtips and templates and WebScripts can use remote system definitions to obtain and format information for display.

So, when you browse to /share/page/\<extra path info\>, the SURF view resolver will review the page domain objects that have been defined and see if they match the \<extra path info\>. If so, SURF will begin to compose a page by recursively resolving domain objects referenced in the page. One of the lowest level domain objects is the component. Components, map to WebScripts. WebScripts then produce potentially dynamic elements for the page; often times using remote system definitions that were defined via the common configuration system to obtain dynamic information. Domain objects that are associated with templates are fed through FreeMarker and combined together to create the final page that is rendered to the browser.

Share includes default configurations for reaching the Alfresco repository as a remote system. It also includes, many pre-canned domain objects, WebScripts, templates and configuration files. All of these items together provide a feature packed web application for content management.

<!-- Add comments about Share Widgets and Aikau -->

In addition Share adds a [[forms engine|Share Forms]] (???validate that this part of Share rather than SURF) that is used to present properties when creating and editing content. It is also used to define search forms among other things.

There are a number of ways to change and extend Share. Of course you can update and add to the files in place in the Share WAR file. If you ever need to upgrade Share and re-apply your customizations, this approach will be both time-consuming and error-prone. A better alternative is to use the (web-)extensions folders either in the WAR (packaged or exploded) or under tomcat/shared. For both of these approaches, we have historically packaged our customizations into [AMP][amp] files.

The emerging best practice is to package our customizations into [JAR][simple-packaging] files. And to use [SURF extension modules][surf-extension-modules] to describe the components, webscripts and configurations we wish to add, update or delete. We can enable/disable these extensions at runtime. We can even use evaluators to enable/disable based on certain conditions dynamically (e.g. only apply for users in certain groups.) We have more control over the load order of extensions which can help with predictability. We are also able to target our customizations more precisely so that we don't have to copy-paste as many OOTB files. This is a huge deal as it reduces the number of files that have to be reviewed whenever we are upgrading our systems.

[amp]: http://docs.alfresco.com/community/concepts/dev-extensions-packaging-techniques-amps.html
[share]: http://docs.alfresco.com/5.1/concepts/dev-extensions-share.html
[simple-packaging]: http://docs.alfresco.com/community/concepts/dev-extensions-packaging-techniques-jar-files.html
[spring-mvc]: http://www.tutorialspoint.com/spring/spring_web_mvc_framework.htm
[surf]: http://docs.alfresco.com/5.1/concepts/surf-fwork-intro.html
[surf-extension-modules]: http://docs.alfresco.com/community/concepts/dev-extensions-share-surf-extension-modules.html