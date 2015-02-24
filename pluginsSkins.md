[[PageOutline]]
# Overview
This plugin provides a way of 'skinning' site pages. Skins are created as regular Resources and stored on the resource library. Skins are used on a per-page basis, but can be defined for the entire application by using a page property.

[[br]]
# Enabling The Plugin
To enable this plugin, add the following line to the <plugins/> section of your [wiki:homePortals-config.xml homePortals-config.xml.cfm] file:
	
	#!xml
	<plugin name="skins" />
	
[[br]]

# Plugin Configuration
To define a skin to be applied globally, add the following property to your [wiki:homePortals-config.xml homePortals-config.xml.cfm]:
	
	#!xml
	<pageProperty name="skinID" value="__ID_of_a_resource_of_type_Skin__ />
	

All pages will inherit this property and apply the given skin, however a page can override this page property to use a different one.

[[br]]

# Using The Plugin
To set a skin for a page, set a page property named "skinID" to the ID of the resource of 
type "Skin" that you want to apply to the page. You can set the "skinID" page property on the app's 
config file so that it is applied by default to all pages.

To create your own Skins, add a folder named "Skins" to a Resource Library and create a file of the same name containing the CSS stylesheet that you wish to use for the skin.


