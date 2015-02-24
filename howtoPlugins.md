[[PageOutline]]

# Overview
[wiki:HomePortalsPlugins Plugins] are a mechanism provided by the HomePortals platform to allow custom behaviors and extensions. The basic idea is that the platform provides specific hooks or extensions points in which it can call arbitrary code that you provide. Plugins can do a lot of things during runtime, such as modifying the app configuration, modify the page after it has been rendered, apply custom logic when a page is called, etc. A common use for plugins is also to encapsulate or bundle together a specific configuration and apply it to an existing app, such as adding a new resource type, resource library and content renderer that work together. This guide will cover the steps required to create a plugin as well as some best practices and conventions. 


## About Plugins
A plugin at its core is just a common CFC that extends the _homePortals.components.plugin_ component. The base plugin provides a set of methods that different plugins can override to provide custom behavior. The HomePortalsPlugins page provides more information about plugins.


# The Security Plugin
To illustrate how to create a plugin we will go through the steps required to build a sample plugin. The purpose of this plugin will be to restrict access to pages on a site to only authenticated users.

# Setting up The Sample Application
Before we get into building our plugin, first we need to make sure we have a functioning application where to test it. Follow the steps on [wiki:howtoSkeletonApp this guide] to build a very simple skeleton application.

# Writing the Plugin
Let's dive right into it and start by writing an initial version of our plugin. As we said above, we want to use our plugin to make sure that the user is logged in before accessing any page on our application. Therefore, whatever we do, it needs to be done BEFORE a page is displayed. To accomplish this, we will take advantage of the onBeforePageLoad() method of a plugin. This method takes the page location as a parameter and its return value is also another page location. These two locations can be the same or different, however the page that will actually be loaded and displayed is whatever the onBeforePageLoad() returns.

Let's see how it looks:

*_/myTestApp/securityPlugin.cfc_*
	
	#!xml
	<cfcomponent extends="homePortals.components.plugin">
	  <cffunction name="onBeforePageLoad" access="public" returntype="string">
	    <cfargument name="eventArg" type="string" required="true" hint="the page to load">
	    <cfif arguments.eventArg neq "login" and (not structKeyExists(session,"isLoggedIn") or not session.isLoggedIn))>
	       <cfset arguments.eventArg = "login" />
	    </cfif>
	    <cfreturn arguments.eventArg>
	  </cffunction>
	</cfcomponent>
	

To enable our plugin we need to add it to the app's configuration file. Add the following plugins block to your config like this:

*_/myTestApp/homeportals-config.xml.cfm_*
	
	#!xml
	<config>
	  ...
	  <plugins>
	     <plugin name="security" path="test.securityPlugin" />
	  </plugins>
	  ...
	</config>
	

After you reinitialize your app, everytime you try to access a page, the plugin will redirect you to a page named "Login". Of course, you would need to create a "login" page that provides login form and then handle authentication as you would normally do on a regular app. The plugin assumes that after a succesful login there will be a session variable named "isLoggedIn" that will be either True or False and will indicate if the user has logged in. From this sample plugin it's easy to see how it can be adapted to whatever authentication process is required.

