[[PageOutline]]
Pages are the central component of a HomePortals applications. These are constructs that describe the layout, organization and content of a particular web page.

Pages in HomePortals can be expressed either as XML documents or in a more abstract way, as a collection of linked objects. Typically pages are saved as XML files for persistence, however a program can also assemble page objects programmatically.

The main component for a page object is `homePortals.components.pageBean`

The pageBean object also contains the logic to parse to and from a page's XML representation.

[[br]]

# Page Structure

A page in HomePortals is a hierarchical structure of multiple elements. Elements in a page are used to describe qualities such as page title, layout structure, contents, etc. Any page can be represented either as an XML document, or as an object tree. 

See HomePortalsPageElements for more about each page element.

[[br]]

# Parent Pages and Page Inheritance

Any page in HomePortals can extend another page on the same application. A page that extends another, will inherit all structure and properties of the parent page. Any featured defined on the child page will always override a feature defined on a parent page only when the feature uses the same name or identifier. For example if a both a child and parent page have a page property of the same name, the property definition on the child will always take precedence. In cases in which the feature denotes a collection (i.e. modules on the page), the features defined on the child page will be appended to the ones already defined on the parent.

Page inheritance is recursive, so a page can extend another, which in turn extends another root page. there is no limit to the number of pages that can be inherited.

A parent page is declared by using page properties. To set a parent page use the property "extends". See HomePortalsPageElements for examples on how this is done in both the XML and CFML forms.

*NOTE:* Properties inherited from a parent are only resolved by the pageRenderer, so they are not available if loading the page directly using the pageBean cfc.

[[br]]


# The Page Renderer

A pageBean by itself is only a container of the page structure and it does not know how to use that information to create actual HTML code. That is the job of the pageRenderer (`homePortals.components.pageRenderer`). This is a component that gets created by the HomePortals engine whenever it needs to actually render the output. In other words, the pageRenderer is the "runtime" representation of a page.

You obtain a reference to a pageRenderer object anytime you make a call to `homePortals.load()`,`homePortals.loadPage()` or `homePortals.loadPageBean()`.

[[br]]

# Storing Pages on a Database

By default pages are saved as XML files on the directory indicated by the _contentRoot_ setting. However you may prefer to not use the filesystem and use instead a database for storage. Using a database provides significant benefits such as scaling, performance, and they are easier to adapt for clustering and distributed environments.

To use a database you need to change the _pageProviderClass_ setting. This setting is used to indicate which [wiki:PageProvider pageProvider] to use. To use a database add this to your application's homePortals-config.xml.cfm file:
 
	
	#!xml
		<pageProviderClass>homePortals.components.dbPageProvider</pageProviderClass>
	
		<pageProperties>
			...
			<property name="pageProvider.db.dsn" value="_your_dsn_name_"/>
			<property name="pageProvider.db.tableName" value="_a_table_name_"/> (optional, defaults to 'hpcontent')
			<property name="pageProvider.db.username" value="_dsn_username_"/> (optional)
			<property name="pageProvider.db.password" value="_dsn_password_"/> (optional)
			<property name="pageProvider.db.dbtype" value="_db_type_identifier_"/> (optional)
		</pageProperties>
	

The DSN and the table to use to store the page data are set via [HomePortalsPageElements#PageProperties PageProperties].

The pageProvider will automatically create the database table if needed.

dbPageProvider will try to guess the database type, and at this moment only supports MySQL and Microsoft SQL Server databases. If you are using other db engines that you know are compatible with either syntax, you can use the dbtype property to force the dbPageProvider to think it's using a particular engine.

