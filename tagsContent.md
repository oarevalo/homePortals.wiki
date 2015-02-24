[[PageOutline]]
# Overview
Inserts a block of HTML-formatted content into the page. Content can be located on the same server or retrieved from an external URL. Content can also be obtained from the resource library.

[[br]]

# Properties
||*Name_'||'''Type'''||'_Description*||
||resourceID||resource:content||This is the ID of the resource of type Content that should be displayed.||
||resourceType||string||You can use this property to use a resource type other than Content. If this property is not provided, then it will default to 'Content'||
||href||string||Either a full URL or a relative web-accessible path for where to find the content to display. If the location is given as a full URL, the renderer will make an HTTP request for the resource, otherwise it will read the file from the local filesystem. This property is optional||
||cache||boolean||When using the href property to indicate the content location, this flag determines whether to cache the retrieved content or not. By default external content is not cached||
||cacheTTL||numeric||The time to live for cached entries (only applies for external content)||


[[br]]

# Usage Notes
_none_