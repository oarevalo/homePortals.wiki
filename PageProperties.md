# Page Properties

Page properties are way to provide user-defined settings that can be used by a HomePortals application.

You can define properties both at a [wiki:homePortals-config.xml#property global level] (available for all pages), and the [wiki:HomePortalsPageElements#PageProperties page level] (available only for the current page)

Global page properties are automatically injected into a pageBean object whenever it is rendered (via the [wiki:HomePortalsPages#ThePageRenderer PageRenderer object]), however whenever there is a global property of the same name as a page-level property, the one defined at the page level will always overwrite the global-level one. 

Also, keep in mind that if you instantiate a pageBean object without going through the pageRenderer then any page properties defined at the global level will not be available. To access those, you need to use the `getPageProperty()` method on the `homePortalsConfigBean` object.

To access a page property use the `getProperty()` method on a `pageBean` instance. You can add, remove, modify and read page properties. See the API for all available methods.