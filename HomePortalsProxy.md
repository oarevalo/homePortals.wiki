The proxy is a component that allows remote interaction with the homePortals engine instance of a running application. This component provides several _remote_ methods that can be called externally. The proxy is not available by default and must be explicitly enabled for each application that wishes to expose remote functionality.

[[br]]

# Enabling The HomePortalsProxy

To enable an application to be remotely accessed, create a component within the target application that extends `homePortals.components.homePortalsProxy`.
 
Within your new components, override the following variables as needed:

	
	#!xml
	<cfcomponent extends="homePortals.components.homePortalsProxy">
	  <!--- This variable contains the location where the homePortals application instance is stored.--->
	  <cfset variables.HOMEPORTALS_INSTANCE_VAR = "application.homePortals">
		
	  <!--- This variable points to the target application root --->
	  <cfset variables.APP_ROOT = "/_the_path_to_your_app">
	</cfcomponent>
	

[[br]]

# Available Remote Methods
||*Method_'||'_Description*||
||reset||Restarts the homePortals instance for the application||
||isLoaded||Returns whether the homePortals application has been initialized and loaded into memory||
||start||Initializes and loads into memory the HomPortals application||
||stop||Removes the HomePortals application from memory and clears all cached objects||
||getCacheNames||Returns an array with the names of all registered caches||
||getCacheInfo||Returns a struct with status information about the requested cache||
||clearCache||Removes the requested cache from memory||
||cleanupCache||Executes a reap on the requested cache to remove expired entries||
||listCache||Returns an array with the cache contents||
||flushCacheItem||Flushes an item from the given cache||
||renderPage||Returns the output generated from rendering the requested page||
||getJVMFreeMemoryPercent||Returns the amount of free memory on the JVM as a percentage of the total memory||
