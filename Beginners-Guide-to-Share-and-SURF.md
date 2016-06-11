[Alfresco Share][share] is a [Spring MVC][spring-mvc] web application. It includes the [SURF][surf] view resolver. SURF views are defined with 4 key things:

1. A way to describe [[domain objects|SURF Domain Objects]] such as pages, templates, regions, components, etc via XML files
    - These are found in the Share WAR under /WEB-INF/classes/alfresco/site-data
    - ??? Apparently there is a way to define custom domain objects that can then be expressed via similar XML configuration files
2. A way to provide custom REST services via the [[WebScripts framework|WebScripts Framework]]
    - WebScripts are found in the Share WAR under /WEB-INF/classes/alfresco/site-webscripts
3. A way to describe [[view rendering templates|SURF Templates]] with FreeMarker
    - These templates are found in the Share WAR under /WEB-INF/classes/alfresco/templates
4. A system for expressing and layering XML [[configuration|SURF Configuration]]
    - These configuration files are found in many locations, primarily in the root of the classpath and in a subfolder of the same called Alfresco. The classpath includes /WEB-INF/classes, but also META-INF from JAR files and a few other locations.

When you browse to /share/page/\<extra path info\>, the SURF view resolver will review the page domain objects that have been defined and see if they match the \<extra path info\>. If so, SURF will begin to compose a page by recursively resolving domain objects referenced in the page. One of the lowest level domain objects is the component. Components, map to WebScripts. WebScripts then produce potentially dynamic elements for the page. Domain objects that are associated with templates are fed through the FreeMarker and combined together to create the final page that is rendered to the browser.

Using SURF config files, we can define any number of remote systems, and the mechanisms that are used for authenticating to and communicating with these systems. These are then made available to WebScript controllers so that pages can present information from remote systems.

Share includes default configurations for reaching the Alfresco repository as a remote system. It also includes, many pre-canned domain objects, WebScripts, templates and configuration files. All of these items together provide a feature packed web application for content management.

[share]: http://docs.alfresco.com/5.1/concepts/dev-extensions-share.html
[spring-mvc]: http://www.tutorialspoint.com/spring/spring_web_mvc_framework.htm
[surf]: http://docs.alfresco.com/5.1/concepts/surf-fwork-intro.html