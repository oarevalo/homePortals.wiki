[[PageOutline]]
# Overview
Plugins are a mechanism provided by the HomePortals platform to allow custom behaviors and extensions. The basic idea is that the platform provides specific hooks or extensions points in which it can call arbitrary code that you provide. Plugins can do a lot of things during runtime, such as modifying the app configuration, modify the page after it has been rendered, apply custom logic when a page is called, etc. A common use for plugins is also to encapsulate or bundle together a specific configuration and apply it to an existing app, such as adding a new resource type, resource library and content renderer that work together.

[[br]]

# Adding a Plugin to Your App
All plugins must be declared on the HomePortals configuration. This can be done either by explicitly adding it to your application's config file, or by adding it programmatically to the homePortalsConfigBean object.

On the [wiki:homePortals-config.xml homePortals-config.xml.cfm] config file, plugins are declared using the <plugin/> element. This element must always be contained within a <plugins /> block. For example:

	
	#!xml
	<plugins>
	   <plugin name="pluginName" path="path.to.plugin.component" />
	   ...
	</plugins>
	

Or, programmatically:

	
	#!xml 
	config = application.homePortals.getConfig();
	config.setPlugin("pluginName", "path.to.plugin.component");
	

Each declared plugin must contain a name and a path to the CFC that implements the plugin. If you omit the path attribute, HomePortals will look for a cfc at `/homePortals/plugins/{pluginName}/plugin.cfc`. HomePortals comes with a number of plugins included. They are all located in the /homePortals/plugins directory.

[[BR]]

# Building Your Own Plugins
A plugin is a component that inherits from _homePortals.components.plugin_.

The way plugins interact with the HomePortals environment is by injecting functionality at specific points during the application and page processing lifecycle. A plugin must override stub methods defined on the base plugin cfc in order to provide their own functionality at each point. The plugin only needs to override only those methods for which the plugin needs to provide custom functionality.

The following table describes the plugin injection points:

||*Method Name_'||'''Return Type'''||'_Description*||
||onConfigLoad()||homePortalsConfigBean||this method is executed when the HomePortals configuration is being loaded and before the engine is fully initialized. This method should only be used to modify the current configBean.||
||onAppInit()||void||this method is executed when the HomePortals application is initialized||
||onBeforePageLoad()||string||this method is executed before a call to loadPage(). The argument is the path to the requested page, and its return value is also a page path||
||onAfterPageLoad()||pageRenderer||this method is executed right before the call to loadPage() returns. The input is the pageRenderer object corresponding to the page loaded. This method also returns a pageRenderer object||

[[BR]]

# Plugin Methods

## init()
This is the cfc constructor. This method is required by HomePortals and should not be overridden by your own plugins.

## onConfigLoad()
This method is called when the engine is loading the config file but before initializing any of the platform components. This method is ideal for plugins to append their own configuration settings, specially when there is no processing involved. The parameter to this method is the config bean provided by the application.

## onAppInit()
This method is called during the application initialization. Plugins are initialized in the order they are declared. Any plugin initialization code needs to go here. Note that plugin instances are kept in memory during the lifetime of the application, so any instance variables set during the init will retain their values. 

## onBeforePageLoad()
This method is called when a request to load a page is received. This method receives the path of the requested page as an argument. The return value should also be a string value that identifies a path. The page that is ultimately loaded is the one returned by this plugin. This method can be used whenever you need to modify the path of the page, for example if you want to conditionally redirect the user, or if you want to reformat the page path.

## onAfterPageLoad()
This method is called after the page has been loaded and parsed into a pageRenderer (`homePortals.components.pageRenderer`) object. The argument to this method is the pageRenderer object that corresponds to the page that has been loaded. You can use the pageRenderer to access or modify any property of the parsed page. This method returns the same pageRenderer reference.

## getHomePortals()
This method returns the instance of the current HomePortals environment. You can use this reference to access any part of the running application. The object returned is of type `homePortals.components.homePortals`

## getProperty()
This method returns a plugin property. Plugin properties are defined on the application's configuration.

## getPluginName()
This method returns a the name under which this plugin was registered on the current application.

## loadConfigFile()
This is a helper method that loads a plugin-specific HomePortals config file. Loading plugin settings through this method allows the config file to use any plugin properties as tokens for dynamic values. Additional tokens supported are {appRoot} for the application root and {pluginName} for the name under which this plugin has been registered on the application. Also, you can use {pluginPath} to indicate a web accessible path to the plugin directory. If pluginPath is not given as a plugin property, then it will be guessed based on the plugin cfc path.


[[br]]
# Best Practices
## Modify App Configuration Via Plugin
Plugins sometimes require to modify the application configuration in order to add features. For example, the Modules plugin, when activated in an application, modifies the configuration to add a new resource type, a new content renderer, inject additional css and javascript resources on every page and add a few page properties used to define some plugin settings.

The recommended way of doing this is by providing the additional config settings as an XML file that follows the same syntax as the main `homePortals-config.xml.cfm`. This extra config file is loaded during the plugin initialization.

You can use the following `onConfigLoad()` implementation in your plugins to load your own settings to be applied to the calling application. This assumes that your settings are stored on a file named `plugin-config.xml.cfm` and located on the same directory as your plugin.

	
	#!xml
	<cffunction name="onConfigLoad" access="public" returntype="homePortals.components.homePortalsConfigBean">
	  <cfargument name="eventArg" type="homePortals.components.homePortalsConfigBean" required="true" />	
	  <cfset loadConfigFile( getDirectoryFromPath(getcurrentTemplatePath()) & "plugin-config.xml.cfm" ) />
	  <cfreturn arguments.eventArg />
	</cffunction>
	

## Using Page Settings for Plugin Customization
It's always a good practice to provide a way for developers using a plugin to customize its behavior without requiring them to modify the plugin code directly. The recommended way of doing this is by using [wiki:pageProperties Page Properties]. Your plugin can look for specific properties definitions in order to obtain some settings or values that can be application-specific. Also, its recommendable that you define sensible default values for each of these properties using an external config file for your plugin (see previous section)

You can add the following getPluginSetting() method to your plugin cfc to have a convenient method of retrieving settings and also relay on default values.

	
	#!xml
	<cffunction name="getPluginSetting" access="private" returntype="string">
	  <cfargument name="settingName" type="string" required="true">
	  <cfset var propValue = "">
	  <cfset var key = ".... your plugin name here ...">
	  <cfset var stProps = getHomePortals().getConfig().getPageProperties()>
	  <cfif structKeyExists(stProps,"plugins.#key#." & arguments.settingName)>
	    <cfset propValue = stProps["plugins.#key#." & arguments.settingName]>
	  <cfelseif structKeyExists(stProps,"plugins.#key#.defaults." & arguments.settingName)>
	    <cfset propValue = stProps["plugins.#key#.defaults." & arguments.settingName]>
	  </cfif>
	  <cfreturn propValue>
	</cffunction>
	

Then, define the property default values on your plugin's config file:
	
	#!xml
	...
	  <pageProperties>
	    <property name="plugins.{_your_plugin_name_}.defaults.some_property_name" value="__some_property_value__"/>
	    ...
	  </pageProperties>
	...
	

And finally you can use your own application's config xml to define your custom settings (that will override the default setting):
	
	#!xml
	...
	  <pageProperties>
	    <property name="plugins.{_your_plugin_name_}.some_property_name" value="__some_property_value__"/>
	    ...
	  </pageProperties>
	...
	

Furthermore, if you have properties that you want to advertise as available to the host application, you can take advantage of the <cfproperty /> tags of your plugin cfc. The cfproperty tags provides helpful metadata that can be introspected by authoring tools like the CMS plugin or any other app. 





