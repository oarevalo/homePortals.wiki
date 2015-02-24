[[PageOutline]]
#!html
	<div style="border:1px solid silver;background-color:#ebebeb;padding:10px;">
	<b>NOTICE:</b> Since version 3.1.475 the main config file is now homePortals-config.xml.cfm
	</div>
	

This is the main HomePortals configuration file. It defines the main settings for the application, or in the case of the homePortals-config.xml.cfm in `/homePortals/config` it defines the default settings for all HomePortals applications.

The document is an XML document and has the following elements:

*NOTE:* _An application does NOT need to define all of these elements. Any element not defined will be ineherited from the main `homePortals-config.xml.cfm`_


## homePortals
* This is the root node, all other nodes must be children of this element.

## homePortalsPath
* The path from the webroot where the HomePortals code is located. By default is `/homePortals`. This should not be changed.

## contentRoot
* The path from the webroot where HomePortals pages are located. 

## defaultPage
* The name of a page within the content root that should be loaded by default when no page has been specified. By default is `default`

## pageCacheSize
* The maximum number of homeportals pages to cache at any given time. Default is 50.

## pageCacheTTL
* The maximum amount in minutes before an unchanged page is expelled from the cache. Default is 60 minutes.

## catalogCacheSize
* The maximum number of items to hold in the catalog cache. Default is 50.

## catalogCacheTTL
* Default TTL in minutes for content items on the catalog cache. Default is 60 minutes.

## pageProviderClass
* Path in dot notation for the class responsible for storing/retrieving HomePortals pages. This cfc must implement the {{homePortals.components.pageProvider}} interface

## baseResourceTypes
* List of the allowed types of base resource. These are resources used at a page template level by HomePortals. By default the resource types are:
  * _script_: Refers to JavaScript files to be included on a page
  * _style_: Refers to CSS documents to be included on a page
  * _header_: CFML includes used on the top section of a page
  * _footer_: CML includes used on the bottom section of a page
*NOTE:* The default base resource types are a guide of how to use them, however their actual usage and placement is controlled by the pageTemplate that is rendering a particular HomePortals page.

## baseResources
* This element is used to define all base resources that will be available to the page template for the current application. Base resources always point to existing resources on the file system. Use <resource> tags to list all resources in the order in which they should be loaded. The <resource> tag takes two attributes:
   - *href* : The path to the base resource file
   - *type* : One of the base resource types listed in <baseResourceTypes>

## renderTemplates
* Container element for <renderTemplate> tags. See HomePortalsTemplates

## renderTemplate
* This element is used to declare each of the templates that will be used by HomePortals to place the content in. There are two types of templates: page and module. Page templates handle the overall structure and markup for the final output to HTML. Module templates only provide the necessary markup for a container. You can define as many templates as you wish. Each template has the following attributes:
   - *name* : The name assigned to the template
   - *type* : Either module or page
   - *href* : The path to where the template is located
   - *default* : A true/false value to indicate whether to use that particular template as the default when none is explicitly requested.
  *NOTE:* Templates in HomePortals will not be processed for CFML code, so they should be HTML documents. A limited token-replacement capability is included when rendering a template.

## contentRenderers
* Use this tag to define the different types of modules or content renderers that will be supported on a page. This element is a container for <contentRenderer> tags. See ContentRenderers

## contentRenderer
* Declares an individual content renderer. Content Renderers are implemented as CFCs that inherit from homePortals.components.contentTagRenderer. This tag takes two arguments:
   - *moduleType* : the name to use for this renderer. When defining pages as XML documents, you can use moduleType as the name of the tag. 
   - *path* : the path in dotted notation to the CFC that implements that particular content renderer.

## plugins
* This is the container tag for the <plugin> tag. Plugins are a way to extend HomePortals functionality. See HomePortalsPlugins
 
## plugin
* This tag to declare a plugin. This tag takes 2 arguments: name and path. The path element is optional; when path is not given, homePortals will look for a cfc at `/homePortals/plugins/{name}/plugin.cfc` to use as the plugin. This is intended as a shorthand for using plugins that are shipped with HomePortals.

## property (plugins)
* This is a child element of the <plugin /> tag. It is used to provide custom properties that are used by each plugin. This tag takes two attributes, *name_' and '_value*.

## resourceTypes
* Use this tag to declare the available [wiki:ResourceTypes resource types]

## resourceLibraryPaths
* Container element for one or more resourceLibraryPath elements.

## resourceLibraryPath
* The path from the webroot where a ResourceLibrary is located. A HomePortals can have multiple resource libraries at any time.

## pageProperties
* Container element for property elements. 

## property (page property)
* Properties are global name/value pairs that are available on every page. If a page contains a property of the same name as a global property, then the local page property takes precedence. This tag has the following attributes:
   - *name* : the name of the property
   - *value* : the value of the property.

## resourceLibraryTypes
* Container element for resourceLibraryType elements

## resourceLibraryType
* This tag is used to define alternate resource library adapters. Resource library adapters are defined by their prefix. The adapter determines how homePortals will interact with a given resource library. Allowed attributes:
   - *prefix* : the prefix used to identify which resource library type to use when declaring a resource library for a site
   - *path* : path to the cfc that defines the resource library type. The cfc must implement the homePortals.components.resourceLibrary interface.
* This element can have any number of optional <property> elements to provide additional settings to the resource library adapter. Property elements have two attributes: name and value.

## defaultResourceLibraryType
* this setting determines the default resourceLibraryType to use when not indicating explicitly via prefix.

## errorHandlerClass
* use this setting to provide a class that will be invoked whenever an error occurs while rendering a page. The cfc needs to implement the `homePortals.components.IErrorHandler` interface.





