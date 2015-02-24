MVC ([Model-View-Controller](http://en.wikipedia.org/wiki/Model%E2%80%93View%E2%80%93Controller)) is a common approach for developing web applications. Although you can use HomePortals framework in [wiki:UsingHomePortals#Standalone Standalone] mode to fully create an application, it is not really an MVC framework by itself. If anything HomePortals focuses on the V (View) part of the MVC. 

For that reason, when you need to develop an application with a significant amount of business logic, but still want the convenience and layout management features of HomePortals, it is a very good practice to use HomePortals as a complement to a proper MVC framework or architecture.

[[br]]

# General Guidelines

The particulars of how HomePortals can be integrated differ for each framework, however, the main thing to keep in mind is that HomePortals acts as a singleton on the Application scope. Ideally the HomePortals instance is managed either by the host framework (or indirectly by using a DI engine like [ColdSpring](http://www.coldspringframework.org/)). 

Additionally, it is common for frameworks to have a {{config}} directory to store various configuration files. This can be leveraged by the HomePortals convention of using a directory of the same name to store its configuration file [wiki:homePortals-config.xml homePortals-config.xml.cfm]. However using an XML file for configuration is optional, as the HomePortals engine can be configured programmatically to by using setter methods.

The actual page rendering, or view, requires only to call the loadPage() method on the HomePortals instance to obtain a PageRenderer object for the HomePortals page you wish to display. To obtain the final HTML to display call the renderPage() method. The following example shows how this can be done:

	
	#!xml
	<cfsilent>
	  <cfset page = {{ name of the HomePortals page to load }}>
	  <cfset homePortals = {{ reference to the HomePortals singleton instance }}>
	
	  <cfset pageRenderer = homePortals.loadPage(page)>
	  <cfset html = pageRenderer.renderPage()>
	</cfsilent>
	
	<cfoutput>#html#</cfoutput>
	
[[br]]

# Resources and Sample Applications

## Sample Apps
* [ColdBox](http://www.homeportals.net/downloads.cfm)
* [Model-Glue](http://www.homeportals.net/downloads.cfm)

## Blogs/Links/Tutorials
* http://www.oscararevalo.com/index.cfm/2009/10/30/HomePortalsColdBox-Integration-Revisited
* http://www.oscararevalo.com/index.cfm/2009/11/17/ModelGlue--HomePortals-Sample-Application


