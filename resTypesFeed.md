[[PageOutline]]
# Overview
Feeds are either RSS or Atom feeds from external sources that you can use with feed-enabled modules to display their contents on your site.

# Resource Definition
This is how the resource is declared on the global [wiki:homePortals-config.xml homePortals-config.xml.cfm]

	
	#!xml
	  <resourceType name="feed">
	    <folderName>Feeds</folderName>
	    <description>Feeds are either RSS or Atom feeds from external sources that you can use with feed-enabled modules to display their contents on your site</description>
	    <property name="rssurl" type="string" hint="Location of the source of the feed" label="Feed URL" />
	    <property name="htmlurl" type="string" hint="Location of the website associated with this feed" label="Website URL" />
	  </resourceType>
	
