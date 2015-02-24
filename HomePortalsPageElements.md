[[PageOutline]]
Pages in HomePortals can be defined either as XML documents or programatically as an instance of `homePortals.components.pageBean`

When building a page as an XML document, the root element must be <Page/>

To create a page object, you need to create an instance of `homePortals.components.pageBean`. The constructor takes an optional _pageXML_ argument, which can be either an XML object or an XML string. If no argument is given, the constructor will return a blank page object.

	
	#!xml
	<cfset pageBean = createObject("component","homePortals.components.pageBean").init() />
	

*NOTE:* Plugins (or applications) can provide support for additional elements that are not part of the standard page bean.


[[br]]

## Page Title
Title of the page.

XML:
	
	#!xml
	<title>This is the page title</title>
	

CFML:
	
	#!xml
	<cfset pageBean.setTitle("this is the title") />
	<cfset title = pageBean.getTitle() />
	

## Page Template 

Use this to provide the name of registered [wiki:HomePortalsTemplates page template] to use when rendering this page. If no template is given, HomePortals uses the default page template.

XML:
	
	#!xml
	<pageTemplate>template_name</pageTemplate>
	

CFML:
	
	#!xml
	<cfset pageBean.setPageTemplate("template_name") />
	<cfset template = pageBean.getPageTemplate() />
	

## Layout 

This section is used to describe the overall layout regions of the page. Layout regions are the top-level containers for modules or content renderers. The actual position of a layout region on the generated output is given by the pageTemplate structure.

All layout regions (or 'locations') must have a name and type. Optionally you can provide a CSS class and style declaration for the container element of the layout region. Also you can provide an ID attribute. This ID will be used when creating the HTML output.

If the layout section is missing, HomePortals will create an [wiki:HomePortalsTemplates#PageTemplatesandImplicitLayouts implicit layout] based on the current pageTemplate structure. When using implicit layout, the location attribute of modules refer to the name used on the template for each layout section.

XML:
	
	#!xml
	<layout>
	   <location name="region_name" type="region_type" class="region_css_class" style="region_css_style" id="region_id" />
	   ...
	</layout>
	

CFML:
	
	#!xml
	<cfset pageBean.addLayoutRegion("region_name","region_type","region_css_class","region_css_style","region_id") />
	<cfset regionsArray = pageBean.getLayoutRegions() />
	<cfset regionExists = pageBean.hasLayoutregion("region_name") />
	<cfset pageBean.removeLayoutRegion("region_name") />
	<cfset pageBean.removeAllLayoutRegions() />
	


## Stylesheets 

Pages can also reference specific CSS stylesheets using their actual location. A page can use any number of stylesheets. 
*NOTE:* When a page contains multiple references to the same stylesheet either because they are defined on the same page, or they are inherited from a parent page or from the global configuration, only one stylesheet reference is generated when the page is rendered.

XML:
	
	#!xml
	<stylesheet href="stylesheet_uri" />
	

CFML:
	
	#!xml
	<cfset pageBean.addStylesheet("stylesheet_uri") />
	<cfset stylesArray = pageBean.getStylesheets() />
	<cfset styleExists = pageBean.hasStylesheet("stylesheet_uri") />
	<cfset removeStylesheet("stylesheet_uri") />
	<cfset removeAllStylesheets() />
	


## Javascript files 

Use this element to add a reference to any external javascript file. A page can have any number of external javascript files.
*NOTE:* When a page contains multiple references to the same script file either because they are defined on the same page, or they are inherited from a parent page or from the global configuration, only one script reference is generated when the page is rendered.

XML:
	
	#!xml
	<script src="script_uri" />
	

CFML:
	
	#!xml
	<cfset pageBean.addScript("script_uri")>
	<cfset scriptsArray = pageBean.getScripts() />
	<cfset scriptExists = pageBean.hasScript("script_uri") />
	<cfset removeScript("script_uri") />
	<cfset removeAllScripts() />
	


## Metatags 

This element is used to add any <meta /> tag to the generated HTML output. All metatags will be rendered on the <head /> section of the output document. 

*NOTE:* If you create a metatag with a name of "RSS", then HomePortals will render it instead as a <link /> element to indicate an associated RSS feed on the generated page. The value of the metatag in this case is used as the RSS location; additionally you can include a user friendly title for the feed by using the pipe ("|") character inside the metatag value to separate the RSS location and the title.

XML:
	
	#!xml
	<meta name="metatag_name" content="metatag_value" />
	

CFML:
	
	#!xml
	<cfset pageBean.addMetaTag("metatag_name", "metatag_value") />
	<cfset metatagsArray = pageBean.getMetaTags() />
	<cfset pageBean.removeMetaTag("metatag_name") />
	<cfset pageBean.removeAllMetaTags() />
	


## Page Properties 

Page properties are user-defined name/value pairs that can be added to a page. You can use these properties on your templates, content renderers or on any CFM code through the corresponding pageBean instance. When rendering a page, homePortals will inject any page attributes defined both at global level or by a parent page (in case the current page is extending another)

XML:
	
	#!xml
	<page prop_name="prop_value" ...>
	   ...
	</page>
	

CFML:
	
	#!xml
	<cfset pageBean.setProperty("prop_name", "prop_value") />
	<cfset prop = pageBean.getProperty("prop_name") />
	<cfset propsArray = pageBean.getProperties() />
	<cfset propExists = pageBean.hasProperty("prop_name") />
	<cfset removeProperty("prop_name") />
	


## Page Body 

This section is used to describe the contents of the page. The page content is given as a series of modules or widgets. Modules are instances of [wiki:ContentRenderers content renderers]. A content renderer is a specific component that knows how to render a particular type of content. See ContentRenderers for more information.

All page API operations that deal with modules use the `homePortals.components.moduleBean` cfc to represent a module.

In the XML representation, all module properties (standard or user defined) are always represented via name/value pairs as node attributes.

XML:
	
	#!xml
	<body>
	   <module_type arg1_name="arg1_value" arg2_name="arg2_value" ... />
	   ...
	</body>
	

CFML:
	
	#!xml
	<cfset pageBean.addModule(module_bean, "location_name") />
	<cfset pageBean.setModule(module_bean, "location_name") />
	<cfset aModuleBean = pageBean.getModule("module_id") />
	<cfset moduleBeanArray = pageBean.getModules() />
	<cfset pageBean.removeModule("module_id") />
	<cfset pageBean.removeAllModules() />
	

