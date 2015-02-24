[[PageOutline]]
All [wiki:Resources resources] in a HomePortals application are classified according to their type. Resource types are used to describe the different properties or characteristics that a resource can have.

[[br]]

# Defining Resources Types

Resource Types are defined on the HomePortals configuration. As any configuration setting, it can be done on the [wiki:homePortals-config.xml] file, or programmatically on the homePortalsConfigBean object.

When using the XML configuration option, resource types are defined on the <resourceTypes> section.

The following is a sample resource type definition for a resource of type 'image'

	
	#!xml
	<resourceType name="image">
		<description>This resource type is used to represent an image document</description>
		<property name="label" type="string" hint="Image title" />
		<property name="url" type="string" hint="An URL address associated to this image" />
	</resourceType>
			

* Resource types are declared using the <resourceType/> element.
* Each resource type must have a *name* attribute.
* The <resourceType/> element can contain the following child nodes:

||*Node Name_'||'''Min.'''||'''Max.'''||'_Description*||
||description||0||1||A description of this resource type||
||fileTypes||0||1||A file extension to use for resources that have an associated external file.||
||property||0||unlimited||Use this to declare a property or characteristic of resources belonging to this resource type.||

The <property/> element can contain the following attributes:

||*Name_'||'''Required'''||'''Default'''||'_Description*||
||name||Yes|| ||Property name||
||description||No|| ||A description or hint for this property||
||type||No||text||Property type. Allowed values are: 'text','list','boolean', and 'resource:xyz'. Where xyz is the name of any resource type||
||values||No|| ||When the property type is *list*, then this attribute is used to identify the allowed values of the property||
||required||No||false||Whether this property is required or not||
||default||No|| ||A default value for this property||
||label||No||property name||A user-friendly label for this property to use in authoring tools||


