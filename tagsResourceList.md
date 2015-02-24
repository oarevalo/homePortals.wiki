[[PageOutline]]
# Overview
Displays a list of available resources of the given type.

[[br]]

# Properties
||*Name_'||'''Type'''||'_Description*||
||resourceType||string||Resource Type||
||orderBy||string||Indicates the sorting order for content entries. By default entries are displayed in alphabetical order by their ID property||
||itemHREF||string||Use this field to provide an optional URL to trigger when selecting an item from the list. To indicate the ID of the selected entry, use the token %id. Can also use %startRow, %type and %package||
||pagingHREF||string||URL format to use for paging. Use %pageNumber for the page number value||
||itemsPerPage||string||The number of resources to display at a time. Defaults to 10||
||startRow||string||Starting row to display. Defaults to 1||
||itemTitle||string||Resource property to use as label||
||showDescription||string||Display a description for each item?||
||showCreateDate||string||Display the creation date for each item?||
||groupBy||string||||
||itemProperties||string||List of resource properties to display for each item||
||package||string||Display only resources for the given package||
||searchTerm||string||Use to filter resources by name||
||searchFields||string||Indicates which resource properties to use when filtering by name. Defaults to id, package and description||
||searchFilter||string||A custom sql expression to filter resources||

[[br]]

# Usage Notes
_None_
