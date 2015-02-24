[[PageOutline]]
The HomePortals environment can be configured either by providing a configuration XML file, or by programmatically creating a configuration bean object.

When initializing the homePortals component (homePortals.components.homePortals), it will do these steps in order:

1. Read a base configuration from `/homePortals/config/homePortals-config.xml.cfm`. This file contains the default values for all configurable settings in HomePortals. The settings in this document will be used as defaults for all homePortals instances created on the same server.

1. Check if there is a subdirectory named "config" within the application directory (the argument to the init() method) and then see if contains a file named [wiki:homePortals-config.xml homePortals-config.xml.cfm]. If the file is found, then homePortals will read and apply whatever settings are defined there. The settings found on the application's config will always override (or extend) the settings found on the main homePortals directory.

1. If no config file is found on the config directory, it will try to look for a [wiki:homePortals-config.xml homePortals-config.xml.cfm] file on the application directory. If found, it will read its settings from there.

Another option is to provide the configuration as a parameter to the `init()` method. This method takes a second (optional) parameter named *config* which can be either an instance of `homePortals.components.homePortalsConfigBean` or an XML object or string with the configuration settings. If the config is provided as a parameter, HomePortals will NOT look in the application for a config file.

Once the homePortals engine has been initialized, the configuration settings are stored on an instance of homePortals.components.homePortalsConfigBean. The current settings can be obtained using:

	
	#!xml
	<cfset config = homePortalsApp.getConfig() />
	

where homePortalsApp is the current instance of the HomePortals engine.

You can use the setter/getters on this object to modify the configuration of the current homePortals instance. However, some settings are only used during the initialization phase of homePortals, to force a reinitialization based on the current state of the config bean do:

	
	#!xml
	<cfset homePortalsApp.initEnv() />
	

initEnv() takes a boolean parameter that is used to indicate whether to initialize the plugins or not. By default is TRUE. This flag is useful for whenever its a plugin who is making the call to initEnv() so it avoids going on an endless loop.

[[br]]

# XML-based Configuration

This is the standard way for configuring HomePortals. All server-wide settings are configured in `/homePortals/config/homePortals-config.xml.cfm`. Individual applications can also use their own config file to override settings defined on the global config. See [wiki:homePortals-config.xml homePortals-config.xml.cfm] for more details about the available settings and their function.

*IMPORTANT:* Please note that if an application does not provide a [wiki:homePortals-config.xml homePortals-config.xml.cfm] file, then it will inherit all config settings from the global config file; however some settings will automatically be set to avoid possible conflicts.
* The contentRoot will be set to the application directory
* If there are no resourceLibrary paths defined, then resourceLibrayPath will be set to the application's directory.

[[br]]

# CFC-based Configuration

Alternatively, a HomePortals application can be configured entirely using CFC instances. This way you are not required to provide a config file in your application.

To configure your application programmatically, you need first to obtain an instance of the HomePortals config object (`homePortals.components.homePortalsConfigBean`).

Now you can use the available methods on this cfc to configure your application.

As a convenience, all setter methods on the config bean always return a reference to the same instance. This way you can easily 'chain' setter calls to provide a more cohesive way of configuring the application.

After configuring the bean, now you can instantiate the HomePortals engine with your custom config object.

The following example illustrates how to instantiate and configure a HomePortals application programmatically:

	
	#!xml
	<cfset conf = createObject("component","homePortals.components.homePortals").init() />
	<cfset conf.setDefaultPage("home")
	           .setContentRoot("/myApp/pages")
	           .addBaseResource("style","/myApp/assets/style.css")
	           .addBaseResource("script","/myApp/assets/main.js")
	           .addBaseResource("header","/myApp/includes/globalHeader.cfm") />
	
	<cfset myApp = createObject("component","homePortals.components.homePortals").init("/myApp", conf) />
	

Also note that configuration parameter can also be an XML representation of a config bean.
 