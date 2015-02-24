[[PageOutline]]
In HomePortals, [wiki:Resources resources] are collections of objects that can be reused by many pages. Typical resources are content fragments, skins, RSS feeds, and images. Resources are always grouped in Resource Libraries. A Resource Library, then, is a collection of different types of resources.

A HomePortals application can use resources from any number of resource libraries, as long as they are declared on the application configuration.

All [wiki:ResourceTypes resource types] are also defined on the application's configuration. Thus, application developers can create their own types of resources. However the base HomePortals configuration already contains some resource types defined.

A resource library can contain any number of resource types. See ResourceTypes for more information.

When declaring a resource library on the HomePortals configuration, you must indicate the path to where the library is contained. Optionally you can indicate a prefix to determine the Resource Library Type. If no prefix is given, HomePortals will use the value of the *defaultResourceLibraryType* config setting to determine which library type is used by default.

[[br]]

# Resource Library Types
HomePortals supports multiple types of resource libraries. The type dictates how resources are stored and accessed. The default library type is based on the file system, which means that all resources are stored as files on a web accessible path along with your site files. HomePortals also provides support for a database-backed resource library. Additionally you can also create your own resource library type implementations.

## Default Resource Library Type (file)
When using this type all resources and associated files are stored in the file system. The resource library path then must point to the folder in the file system where the resources are located. The path can be either an absolute file system path, or a relative URL. The package for each resource is the path from the resource library root to the directory where the resource is stored.

This resource library type is implemented by the component `homePortals.components.defaultResourceLibrary`.

## Database Resource Library Type (db)
When using this library type all resources are stored on a database. To use this library type, prepend the string "db:" to the resource library path in the <resourceLibraryPath/> element on the config. Like:
	
	#!xml
	...
	<resourceLibraryPath>db://your_dsn_name</resourceLibraryPath>
	...
	
All necessary tables will be created automatically when needed. 

Further customization and settings can be provided by using a [wiki:homePortals-config.xml#resourceLibraryType <resourceLibraryType />] element on your config file. This library type supports the following optional properties:

||*Property Name_'||'_Description*||
||username||datasource username, if needed||
||password||datasource password, if needed||
||dbtype||type of database, if empty then is obtained from the JDBC driver. Supported values are mysql and mssql||
||tblPrefix||a prefix to prepend to table names used to store resource types||
||resFilesPath||a web-accessible path to store resource files||

This resource library type is implemented by the component `homePortals.components.dbResourceLibrary`.

## Legacy Resource Library Type (legacy)
This type is the same default resource library used by HomePortals 3.1 and below, and is provided to support backward compatibility. In this library type all resources must be divided on folders for each resource type, and each resource must be located in a subdirectory ('package') of the res type's directory. To use this library type, prefix your library path with `legacy://`


## Creating Your Own Resource Library Types
All resource libraries must implement the `homePortals.components.resourceLibrary` interface.

Each custom library type must be defined on the application's config file using the [wiki:homePortals-config.xml#resourceLibraryType <resourceLibraryType />] tag. 


[[br]]

# Declaring Resource Libraries

Resource Libraries are declared in the HomePortals-config.xml file under the <resourceLibraryPaths/> section:

	
	#!xml
	<resourceLibraryPaths>
	    <resourceLibraryPath>/path/to/library/</resourceLibraryPath>
	    ...
	</resourceLibraryPaths>
	

A HomePortals application can have any number of libraries defined. When using the catalog to request or query for resources, HomePortals will traverse all declared libraries in order until it finds the requested resource.

HomePortals will use all resource library paths defined on the application's config file in addition to the ones defined on the main [wiki:homePortals-config.xml] in the /homePortals/config directory.


[[br]]

# Declaring Resource Types

Resource Libraries can contain one or more types of resources. See ResourceTypes for more information on how to define each type.



