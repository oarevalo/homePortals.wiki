[[PageOutline]]
# Overview

This plugin provides a framework for user management and personalization features to a HomePortals application.

With the accounts plugin, pages can be grouped in multiple accounts; each of which is associated with a username and password, as well as other profile information such as first name, last name, and email address.

Accounts data can be stored on a database or in XML files.

[[br]]

# Enabling The Plugin

To enable this plugin, add the following line to the <plugins/> section of your [wiki:homePortals-config.xml homePortals-config.xml.cfm] file:
	
	#!xml
	<plugin name="accounts" />
	

[[br]]

# Plugin Configuration
This plugin is configured by providing a configuration file. This file must be named `accounts-config.xml.cfm` and must be placed within a directory named `config` under your Application's root directory.

This file should contain the following elements (all optional, except the root node):
||*Element_'||'_Description*||
||<homePortalsAccounts>||The root node (required)||
||<accountsRoot>||Directory where account files are stored (relative to contentRoot)||
||<defaultAccount>||Account to load when no page has been provided. If not provided, defaults to 'default'||
||<storageType>||Storage mechanism used to store account's data. Can be either 'xml' (for file system based storage) or 'db' for database-backed storage||
||<dataRoot>|| (Only required when storageType is xml) A web accessible path where to store the account's data files. Be aware that the datafiles are publicly accessible, so it is recommended to use a database to store your account data securely||
||<datasource>, <username>, <password>, <dbtype>|| (Only required when storageType is db) These are used to provide the necessary information to connect to a database. The dbtype element can be either mysql or mssql. Note that when using mssql, the required tables will not be created automatically and you would need to create them manually.||
||<newAccountTemplate>||Path to a HomePortals page used as the template for the initial page when creating a new account. If empty, no page will be created automatically.||
||<newPageTemplate>||Path to a HomePortals page used as the template when adding a new page to an account. If empty, no page will be created automatically.||
||<siteIndexableProperties>||A list of page property names that will be indexed as part of a site. These properties are available when calling site.getPages() on an account's Site instance. ||

[[br]]

# Using The Plugin
When requesting a HomePortals page, the plugin will check the page path to see if it should be served as an account page. All page paths that fall within the accounts root path will be treated as account pages, being the first level above the account root considered the account name and anything after that will be the account page. 

To interact with accounts, your application needs to get a reference to the Accounts Service object (`homePortals.plugins.accounts.components.accounts`). This object provides methods for account login and logout, account creation, searching accounts, managing 'friendship' relationships between accounts and more.

You get a reference to the Accounts Service like this:
	
	#!xml
	accountsService = application.homePortals.getPluginManager().getPlugin("accounts").getAccountsService();
	


