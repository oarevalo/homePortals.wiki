[[PageOutline]]
HomePortals can be used in several ways, depending mainly on the overall environment in which the application is built.

There are basically two ways in which you can use HomePortals in your applications: [wiki:UsingHomePortals#Standalone standalone] and [wiki:UsingHomePortals#Integrated integrated]. 

[[br]]

# Standalone

This is probably the fastest way to get started with developing a HomePortals application. In standalone mode you only need to  provide an adequate directory structure, a configuration file and the content. All the plumbing and hardwiring is already taken care for you by the engine.

### Application Structure

The following is the minimal directory structure for HomePortals to work on standalone mode:

* \your_site\
  * homeportals-config.xml.cfm  (optional, but recommended)
  * Application.cfc
  * index.cfm

*homeportals-config.xml.cfm* ::
The file  is where you will store the configuration settings for your application, and also will be used to tell HomePortals about any customizations required. See [wiki:homePortals-config.xml] and ConfigurationAndSettings for more info on configuring your application. You can also place this file inside a directory named `config` within your application's directory.

*Application.cfc* ::
This is the standard Application file for your CFML app. There are no special HomePortals requirements on this file.

*index.cfm* ::
The purpose of this file in standalone is just to relay control of the rendering of the page to the HomePortals engine. This file only needs to include the following line:

	
	#!xml
	  <cfinclude template="/homePortals/index.cfm"> 
	

Now, every time you hit the index.cfm page the request will be relayed to HomePortals for processing. The previous directory structure and files ensures that the site will be a proper HomePortals site, however to be of any use you need to display some content.

[[br]]

### Site Content

HomePortals uses the concept of *pages* to group all the content elements that should be displayed on a webpage. Pages are stored as XML documents in a tree-like structure and are typically saved to the filesystem, although you can configure your HomePortals application to store them on a [wiki:HomePortalsPages#StoringPagesonaDatabase database] if you wish to. 

The default location of the page files is on the same directory where the application is located, however you may also prefer to keep things more organized by having all page files on a separate directory. To tell the engine where pages are located we use the following line on the [wiki:homePortals-config.xml homePortals-config.xml.cfm] file:

	
	#!xml
	   <contentRoot>/path/to/content/</contentRoot>
	

The content root can be either relative to the application directory, or relative to the web server's root. To indicate a path relative to the webserver root start the path with the "/" character. Otherwise paths are assumed to be relative to the application directory. An interesting consequence to note is that HomePortals pages can be stored anywhere on the server, not only on the application's directory.

[[br]]

### Site Resources

Additionally, you may create a one or more subdirectories to store your site's ResourceLibraries.


[[br]]

### Controlling HomePortals via URL Parameters

In standalone mode, the standard way to tell HomePortals which page to display is using URL variables. HomePortals will accept two parameters:

* *page:* This is the name of the page to load. If not present, HomePortals uses the value of <defaultPage> setting in the config to determine which page to load. To indicate subfolders within the content root, use the '/' character. You can nest as many subdirectories as you want.
* *resetapp:* This flag is used to force HomePortals to reinitialize itself.

_HINT:_ The page and resetApp parameters do not necessarily need to be passed via the URL exclusively. They can also be set BEFORE the call to the <cfinclude /> of `/homePortals/index.cfm`. 

Find out more about pages [wiki:HomePortalsPages here].


[[br]]

### Example URLs

Here are some example URLs for accessing pages. These examples assume that your application is located at http://my.server.com/myapp, and a contentRoot of /myapp/content

To get the default application page:

	 
	http://my.server.com/myapp/ 
	
or
	 
	http://my.server.com/myapp/index.cfm 
	

To load the page */myapp/content/someContentPage.xml* :

	 
	http://my.server.com/myapp/?page=someContentpage 
	

To load the page */myapp/content/stuff/somePage.xml* :

	 
	http://my.server.com/myapp/?page=stuff/somePage 
	

To reset the application and force a reload of all settings and configuration:

	 
	http://my.server.com/myapp/index.cfm?resetapp=1 
	


[[br]]

### TIP: Dynamically Loading HomePortals Pages as .CFM Templates

To provide a more user-friendly way of loading HomePortals pages, you can take advantage of the onMissingTemplate() feature of the Application.cfc component. The following onMissingTemplate() implementation will look for a HomePortals page with the same name and path of the missing cfm template. That way, if someone goes to http://localhost/myapp/somePage.cfm (and that file does not actually exist), they will actually see the somePage.xml HomePortals page.

	
	#!xml
	<cffunction name="onMissingTemplate" returnType="boolean">
	    <cfargument type="string" name="targetPage" required="true" />
	    <cfset page = replaceNoCase(cgi.SCRIPT_NAME,".cfm","")>
	    <cfinclude template="/homePortals/index.cfm">
	    <cfreturn true />
	</cffunction>
	

[[br]]

### TIP: Show Debug information at the end of every request

HomePortals comes with a handy cfm file that you can use to display some debugging information such as confg details, times, cache information and other details. This is located in `/homePortals/includes/debug.cfm`. This file respondes to the same URL parameters as the index.cfm file so you can use it instead or also you can add it below the call to index.cfm, as in:
	
	#!xml
	<cfinclude template="/homePortals/index.cfm">
	<cfinclude template="/homePortals/debug.cfm">
	




[[br]]
[[br]]

# Integrated

At its core, the HomePortals environment for a given application is contained on a single instance of `homePortals.components.homePortals` (Complete API is located at http://www.homeportals.net/cfcdoc/). This allows HomePortals to be integrated within a container CFML application, regardless of the framework or architecture in which it is written.

To work with HomePortals in this manner, the host application needs to instantiate the homePortals object, passing only the path to where the application is located. 

The configuration of the HomePortals environment can be automatic or manual. If the host application contains a file named `homeportals-copnfig.xml.cfm` either on a directory named `config` or on the application's root directory, then HomePortals will automatically apply that configuration. If the config file is not found, then it is responsibility of the host application to configure HomePortals programmatically by using the provided API and supporting objects.

Also, the host application can make HomePortals load pages from XML documents or it can also assemble pages programmatically and pass them to the engine for processing and rendering.





  