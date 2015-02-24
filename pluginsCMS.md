[[PageOutline]]
# Overview
This plugin provides an in-page authoring interface for managing site content and layout. The CMS user interface is invoked by appending the 'admin' parameter to the current URL

[[br]]
# Enabling The Plugin
To enable this plugin, add the following lines to the <plugins/> section of your [wiki:homePortals-config.xml homePortals-config.xml.cfm] file:
	
	#!xml
	<plugin name="jquery" />
	<plugin name="cms" />
	
[[br]]

# Plugin Configuration
This plugin can be customized by the calling application using the following [wiki:PageProperties page properties]:

||*Property Name_'||'''Default Value'''||'_Description*||
||plugins.cms.cmsGateway||cms-gateway.cfm||The name of the gateway cfm template to use as endpoint for the AJAX functionality||
||plugins.cms.cmsLinkFormat||{appRoot}/index.cfm?page={page}||URL format for generating links within the site. Use the tokens {appRoot} and {page} to customize the URLs||

[[br]]

# Using The Plugin
When this plugin is enabled, you can invoke the CMS interface by appending the parameter "admin" to your application's URL. For example:
	
	http://localhost/myapp/index.cfm?admin
	

The first time you use the CMS plugin, it will prompt you to create a username and password. After this you will be able to login and start editing your site.

When logged in, the CMS plugin will overlay an authoring interface on top of your site, and will use your existing site configuration to customize what you can do on the site.

The CMS authoring tool allows you to:

* Add/edit/delete pages to your site
* Reload the site configuration
* Add/remove content modules from a page
* Rearrange content modules within a page
* Manage site resources
* Change the site's homepage
* Change your CMS plugin password
* Configure enabled plugins using their advertised page properties
* Change page and module templates
* Set common HTML metatags (keywords and description)
* Rename pages
* Set page title
* Define parent pages

To remove the authoring interface you can click on the log off button or click on the orange X button on the top right to hide the authoring UI. To show the UI again, just append "admin" again to the URL.






