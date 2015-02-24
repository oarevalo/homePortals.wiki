The page provider is the part of the HomePortals platform that is responsible for accessing the [wiki:HomePortalsPages page] documents. All access to pages (reading, storing, deleting, etc) is only done through the page provider.

HomePortals defines the page provider as an interface that must be implemented by any component that wishes to act as a provider. The implementation class is given by the `<pageProviderClass/>` element on the config file (or its equivalent in the HomePortalsConfigBean object)

HomePortals provides a default implementation (`homePortals.components.defaultPageProvider`) that uses the file system to store pages. Each page is stored as an xml document.

Alternatively, there is also another implementation that stores pages on a database. To enable this you must use `homePortals.components.dbPageProvider` as the `<pageProviderClass />` setting. You can read more about storing pages on a database [wiki:HomePortalsPages#StoringPagesonaDatabase here].

[[br]]

# Interacting with Pages On Your Application
If you want to do any kind of interaction with pages on your app (other than just rendering them), then you need to do this through the current page provider instance. This is to ensure that your app will work regardless of what page provider implementation is being used.

To get a reference to the current page provider, use:

	
	#!xml
	pageProvider = application.homePortals.getPageProvider();
	
