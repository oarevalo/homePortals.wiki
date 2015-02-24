[[PageOutline]]
Resources are collections of objects that can be reused by many pages. Typical resources are content fragments, skins, RSS feeds, and images. 

Resources are always grouped in [wiki:ResourceLibraries Resource Libraries].

The different kinds of resources are called [wiki:ResourceTypes Resource Types].

An application can have any number of resource libraries, and can also define its own resource types. Typically these tasks are done within the application configuration.

[[br]]

# Resource Beans
A resource bean (`homePortals.components.resourceBean`) is a component that represents a resource in an application. These beans are used mostly as containers for all the properties that a resource can have.

You can provide custom behavior and properties to your own resources by implementing your own resource bean components (must extend `homePortals.components.resourceBean`) and declaring it within the [wiki:ResourceTypes resource type] declaration on your app config.

[[br]]

# Resource Properties
All resources have the following standard properties, accessible through the Resource Bean object via getter/setter methods. 

||*Property Name_'||'_Description*||
||ID||Provides a unique ID for the resource. A resource ID only needs to be unique for its type.||
||Type||Indicate the resource's [wiki:ResourceTypes resource type]||
||Package||Packages are used to group resources together.||
||Description||An optional string that can be used to describe the resource.||
||CustomProperties||An optional struct that holds custom properties. Custom resource properties are defined by the resource's [wiki:ResourceTypes resource type]||
||ResourceLibrary||The [wiki:ResourceLibrary Resource Library] to which this resource belongs. All resources always belong to a library.||
||createdOn|| The date/time in which this resource was created.||

[[br]]

# Resource Files
All resources have an optional associated file. There can only be one linked file per resource. For example in the case of an 'image' resource, the associated file would be the actual image file.

Files can be either binary or text-based.

The Resource Bean object provides several methods to access and manipulate the associated file. It is recommended that you always access this file using the methods provided on the resourceBean object, since that allows for custom resource storage mechanisms (i.e. filesystem, database, etc).

You can use the method `resourceBean.getFullHref()` to get the web-accessible path to the resource file (if any), and use the method `resourceBean.readFile()` to get its contents.


[[br]]

# The Catalog
The catalog (`homePortals.components.catalog`) provides an index of all the resources available on an application. The catalog caches every resource that is used and also keeps an index of the contents of all the resource libraries in an app. 

It is recommended that you access resources in your app via the catalog in order to improve performance by benefiting from the caching features provided by HomePortals. 

You can get a reference to the application's catalog from the HomePortals engine instance:

	
	#!xml
	catalog = application.homePortals.getCatalog();
	

Use the method `catalog.getIndex()` to retrieve a query object with the catalog contents. You can provide the optional arguments `resourceType` and `packageName` to narrow the returned resultset. When querying for a specific resource type, the recordset will contain all the custom properties defined for that resource type. 

Be aware that since the catalog caches resource data, it's important that you tell it whenever a resource has changed. This can be done in several ways:

* using `catalog.index([resourceType],[package])`: Use this method to refresh the current resources index. Calling `index()` without arguments will force a complete reindex of the entire catalog. Alternatively, you can restrict the indexing by using the resource type and package arguments. *NOTE:* Depending on the amount of resource libraries and the number of resources on each one, a full indexing can take a while, so it's not recommended unless you provide a mechanism in which the user experience is not impacted. For example you can do this on a separate thread or in a scheduled task.

* using `catalog.getResource()`: This is the standard method used to obtain a reference to a resource. Resources are cached the first time they are requested through the catalog, and any subsequent request will return the cached resource. However, you can force a reload of the resource by using the `forceReload=true` argument. This is helpful when you need to refresh one specific resource that you know has changed. For the opposite case, in which you know that the resource no longer exists and you need to remove it from the catalog, you can use the method `catalog.index()`

[[br]]

# The Resource Library Manager
The Resource Library Manager (`homePortals.components.resourceLibraryManager`) is the object responsible for managing and controlling access to all the resource libraries available to an application.

You can get a reference to the resource library manager from the HomePortals engine instance:

	
	#!xml
	rlm = application.homePortals.getResourceLibraryManager();
	

The resource library manager does NOT cache the contents of each resource library. That's the job of the Catalog.


