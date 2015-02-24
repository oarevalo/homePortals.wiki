This short tutorial will show you how to create a very basic and minimal application. This is intended to provide a common starting point for the following tutorials on this section.

*** Make sure that you have HomePortals installed under the /homePortals directory on your server ***

1. The first step is to setup the directory structure. 

Our application will be located on a directory named "/myTestApp", right under the web root. Under it we will create the following directories:

	
	/myTestApp
	  /pages
	  /resources
	

2. Now we need to add the `Application.cfc` and `index.cfm` files with the following contents:

*_/myTestApp/Application.cfc_*
	
	#!xml
	<cfcomponent>
	   <cfset this.name = "myTestApp" />
	</cfcomponent>
	

*_/myTestApp/index.cfm_*
	
	#!xml
	<cfinclude template="/homeportals/index.cfm" />
	

3. Next we need to provide the application's configuration file:

*_/myTestApp/homeportals-config.xml.cfm_*
	
	#!xml
	<config>
	  <contentRoot>pages/</contentRoot>
	  <resourceLibraryPath>resources/</resourceLibraryPath>
	  <plugins />
	</config>
	

4. Finally we need to provide a page to display:

*_/myTestApp/pages/default.xml_*
	
	#!xml
	<page>
	  <body>
	    <text value="Hello there!" />
	  </body>
	</page>
	

5. If everything is setup correctly, we should be able to view our sample page by going to:
	
	http://localhost/myTestApp/index.cfm
	

Now you have a fully functional, albeit featureless and minimal, HomePortals application that you can use as a starting point to do more interesting stuff.

Have fun!

