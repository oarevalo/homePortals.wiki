[[PageOutline]]
The main use of HomePortals is to display HTML content. This content is contained in [wiki:HomePortalsPages HomePortals Pages]. A page provides information about the overall layout, content, stylesheet, etc that needs to be displayed.

To display a page, an application must request the HomePortals engine to load and process the requested page. This can be done either by passing the path to the desired page or by assembling the page programmatically using a pageBean object (`homePortals.components.pageBean`). To ask HomePortals to load the page your application needs to call either the `homePortals.loadPage()` method or the `homePortals.loadPageBean()` method depending on whether the argument is the page path or a pageBean.

These methods will take the page (either as an object or as a path) and return a corresponding instance of a PageRenderer object (`homePortals.components.pageRenderer`). This pageRenderer is then responsible for processing and parsing the page contents so that it can return to the caller application the HTML generated from the given HomePortals page.

This process can be illustrated as follows:
	
	#!xml
	<cfset homePortals = createObject("component","homePortals.components.homePortals").init( "/myapp" ) />
	<cfset pageRenderer = homePortals.loadPage( "/some/page/path" ) />
	<cfset html = pageRenderer.renderPage() />
	
	<cfoutput>
	  #html#
	</cfoutput>
	

In this example we loaded a page with path `/some/page/path`, processed its contents and wrote the output to the browser. Remember that a "page path" in HomePortals refers to location of the page within the Content Root of the site; depending on how your application is configured, it may or may not coincide with a real file system location.

Also, note that in this example we started by initializing the HomePortals engine. In a real application you most likely would want to this only once and then store the HomePortals instance in a more persistent scope, like the Application scope. This is because when the engine starts in goes through an initialization process which in some cases could be quite expensive for doing on every single request. So, to improve performance, it's recommended to use HomePortals as a Singleton and use a persistent reference instead of initializing it every time is needed.

This example shows how you can render a page by assembling a pageBean object instead and passing it to the engine:
	
	#!xml
	<cfset homePortals = createObject("component","homePortals.components.homePortals").init( "/myapp" ) />
	
	<cfset module =  createObject("component","homePortals.components.moduleBean")
	              .init()
	              .setModuleType("text")
	              .setProperty("value","Hi!")
	              .setStyle("font-size:20px;") />
	
	<cfset page = createObject("component","homePortals.components.pageBean")
	              .init()
	              .setTitle("Hello There!")
	              .addStylesheet("/myapp/assets/style.css")
	              .addModule(module) />
	
	<cfset pageRenderer = homePortals.loadPageBean( page ) />
	<cfset html = pageRenderer.renderPage() />
	
	<cfoutput>
	  #html#
	</cfoutput>
	

[[br]]

# Making It Simpler
To make writing HomePortals applications really simple, HomePortals provides a cfm template that you can include in your applications. This template encapsulates the whole process of instantiating the HomePortals engine, loading a page from a path (by passing the path as a URL variable), and displaying it on the screen.

You can take advantage of this by including the following line on your application's `index.cfm`:
	
	#!xml
	<cfinclude template="/homePortals/index.cfm" />
	

This approach let's you get started with fully functional HomePortals applications with minimal coding requirements. This is called the Standalone mode and you can read more about this [wiki:UsingHomePortals#Standalone in this article].

Of course, if your requirements are more complex or you need to integrate HomePortals with an existing application or with another MVC framework then your approach will likely be different. 

[[br]]

# Passing Parameters To Your Pages: The Context Object

From the previous examples you may have noticed that all the interaction with the page to render was made via the HomePortals engine. As a design principle HomePortals works entirely encapsulated in its own environment, all interaction with the outside environment is expected to occurr through the HomePortals API. However, this poses the question of how an application can interact with page content by other means that by just telling the engine which page to load. In particular, applications expect to use Form, URL, CGI and other external parameters to influence what gets rendered to the browser.

The way that HomePortals solves this problem, while preserving its encapsulation, is by using the Context object.

The Context is in reality a Struct containing name/value pairs that a caller application can pass to the `pageRenderer.renderPage()` method as an argument. The caller application can then, if it desires, group all URL and Form parameters (and whetever else it wants) into this struct and pass it into the HomePortals environment. The context is used to render the current page and then discarded.

The PageRenderer can then map individual members of the context struct to module properties, or to other page elements. The way a page indicates that it has a property or element that it wants mapped to a Context object member is by using tokens with special syntax.

For example, if the context contains a member called `userID` (maybe originated from the current URL); a module on that page would indicate that it needs to be mapped to that member by using the following syntax:

	
	#!xml
	...
	  <someModule selectedUserID="{userID}" .. />
	...
	

At rendering time, the pageRenderer will replace the {userID} value in the page, with the corresponding value in the Context object. If no member is found in the context, then it will remove the property from the module; then it's up to the module to handle whatever needs to happen.

Context object members can be used for module properties, module title, page title and page properties.

If you prefix a token with *'$'* then the token will be resolved with a page property instead of the context object.
 


