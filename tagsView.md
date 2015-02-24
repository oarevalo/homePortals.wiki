[[PageOutline]]
# Overview
Use this content renderer to include an existing CFML view or template on a page.

[[br]]

# Properties
||*Name_'||'''Type'''||'_Description*||
||href||string||The location of the template to include. You can use a full path starting from the webroot or use an available mapping.||

[[br]]

# Usage Notes
If the view location does not start with '/' then it is assumed to be a relative location from the application's root

The referenced template is called as a <cfinclude /> within the context of this renderer (`homePortals.components.contentTagRenderers.view`) so it will have access to any available methods on that CFC.
