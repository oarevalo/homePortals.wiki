[[PageOutline]]
# Overview
This renderer is used to facilitate the construction of contentRenderers based on pure HTML text and that don't require additional server-side processing. This renderer is ideal for wrapping common public javascript/html widgets found on the Internet. This cfc is itended to act as a base class and to be extended by the actual renderers that want to use it.

[[br]]

# Properties
||*Name_'||'''Type'''||'_Description*||

_None, but renderers that extend this component can define their own properties._

[[br]]

# Usage Notes
To create a renderer based on this component, you must create a CFC that extends `homePortals.components.contentTagRenderers.custom`. The renderer content is provided by two external files. One file will provide the content to display on <head> section and the other is for the content that should go on the <body> section of the generated HTML page. These files must be named with the same name as the CFC but appending `_head.inc` and `_body.inc` respectively.

For example, let's say you want to create a custom renderer named myWidget, so create a file named `myWidget.cfc` like this:
	
	#!xml
	<cfcomponent extends="homePortals.components.contentTagRenderers.custom">
	  <!-- no method definitions are required -->
	</cfcomponent>
	

The head content would go in a file named `myWidget_head.inc` and the body content would go in `myWidget_body.inc`. These files must be located on the same directory where `myWidget.cfc` is located.

Both head and body files are optional and will be used only if they exist. Plesae note that these files can only contain text or html content that will be sent directly to the browser. They cannot contain CFML code as it will not be processed by the CFML engine.

Also, you can use tokens to reference the values of any module arguments used on the container page. For example, if the module is used like this on a page:
	
	#!xml
	...
	  <myWidget state="OR" zipCode="97007" />
	...
	

Your head/body files can use these values like this:
	
	#!xml
	I live in <b>$MODULE_state$</b> and my zip code is <b>$MODULE_zipCode$</b>
	

