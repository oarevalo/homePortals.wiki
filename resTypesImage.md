[[PageOutline]]
# Overview
This resource type is used to represent an image document.

[[br]]
# Resource Definition
This is how the resource is declared on the global [wiki:homePortals-config.xml homePortals-config.xml.cfm]

	
	#!xml
	  <resourceType name="image">
	    <folderName>Images</folderName>
	    <description>This resource type is used to represent an image document</description>
	    <property name="label" type="string" hint="Image title" />
	    <property name="url" type="string" hint="An URL address associated to this image" />
	    <fileTypes>gif,png,jpg,jpeg,pjpg,bmp</fileTypes>
	  </resourceType>
	
