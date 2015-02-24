The HomePortals engine uses extensively caching as a feature to improve performance and response times. HomePortals caches the following items:

* Pages
* Resources
* Templates

Each of these items is stored on a separate cache, with its own limits and conditions.

In the case of page cache, HomePortals will always check the last modified date for any page requested. If the cached copy is still fresh, it will be served from there; otherwise it will be read again using the pageProvider.

The caching mechanism is integrated into the HomePortals engine instance. This means that it gets reinitialized every time the engine instance gets recreated or reinitialized.

[[br]]

# Configuring The Cache

You can configure how much (or how little) to cache via the configuration settings. The [wiki:homePortals-config.xml homePortals-config.xml.cfm] file provides the following elements to configure each cache instance:

* *pageCacheSize*: The maximum number of homeportals pages to cache at any given time. Default is 50.
* *pageCacheTTL*: The maximum amount in minutes before an unchanged page is expelled from the cache. Default is 60 minutes.
* *catalogCacheSize*: The maximum number of items to hold in the catalog cache. Default is 50.
* *catalogCacheTTL*: Default TTL in minutes for content items on the catalog cache. Default is 60 minutes.

Caching of templates cannot be configured by the user. HomePortals will store the contents of a template file the first time it is read from the filesystem. Template content will remain in memory until the HomePortals engine is reinitialized.

