[[PageOutline]]
# Overview
Although HomePortals provides default templates for page and modules, you are not restricted to use the provided templates for all your pages. You can create your own custom templates that better fit your needs. This section will describe the basic steps required to create and use your own templates. We will assume that you want to create both a new Page template and a Module template.

[[br]]

# About Templates
It is recommeded that you first familiarize yourself with what Templates are in HomePortals. Read [wiki:HomePortalsTemplates this page] to do just that.

[[br]]

# Setting up The Sample Application
Before we get into building our own templates, first we need to make sure we have a functioning application where to test them. Follow the steps on [wiki:howtoSkeletonApp this guide] to build a very simple skeleton application.

[[br]]

# Creating the Templates
1. The first thing we need to do, is create the templates themselves. We will create two templates, one for pages and one for modules. Remember that templates are just plain HTML documents, so you can put in them anything that you can normally do on a pure HTML page; that is, you can css, javascript, any HTML tag you want, even HTML5.

Create your templates as follows:

*/myTestApp/templates/page.htm*
	
	#!xml
	<html>
	  <head>
	    <title>$PAGE_TITLE$</title>
	    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" /> 
	    $PAGE_HTMLHEAD$
	  </head>
	  <body>
	    <div style="width:800px;margin:0 auto;">
	      $PAGE_LAYOUTSECTION["Header"]["div"]$
	
	      <div style="float:left;width:200px;">
	        $PAGE_LAYOUTSECTION["LeftNav"]["div"]$
	      </div>
	
	      <div style="margin-left:210px;">
	        $PAGE_LAYOUTSECTION["Main"]["div"]$
	      </div>
	
	      <div style="clear:both;">
	        $PAGE_LAYOUTSECTION["Footer"]["div"]$
	      </div>
	    </div>
	  </body>
	</html>
	

*/myTestApp/templates/module.htm*
	
	#!xml
	<div id="$MODULE_ID$" class="$MODULE_CLASS$" style="$MODULE_STYLE$">
	  <h2>$MODULE_TITLE$</h2>
	  <div>
	    $MODULE_CONTENT$
	  </div>
	</div>
	

For an explanation of all the avalable tokens that can be used in templates, [wiki:HomePortalsTemplates#TemplateTokens read here].

2. Now we need to declare our templates on the app's configuration. Edit your homePortals-config.xml.cfm file like this:

	
	#!xml
	...
	  <renderTemplates>
	    <renderTemplate name="myPage" type="page" href="/myTestApp/templates/page.htm" />
	    <renderTemplate name="myModule" type="module" href="/myTestApp/templates/module.htm" />
	  </renderTemplates>
	...
	

This configuration will create two new templates that you can now use on your pages and modules. However, to use them you will need to explicitly tell HomePortals to use those modules. For example, to use the "myPage" template, you would need to include the following element on your page:

	
	#!xml
	...
	  <pageTemplate>myPage</pageTemplate>
	...
	

Alternatively, you can set your own templates to be used by default every time. To do so, just add the `default="true"` attribute to the <renderTemplate /> declaration.

3. Reinitialize the HomePortals engine to force a reload of the app configuration.

4. Now you can use your new templates on your site.
