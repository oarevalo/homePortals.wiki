[[PageOutline]]
# Overview
Displays a list of available image resources.

[[br]]

# Properties
||*Name_'||'''Type'''||'_Description*||
||orderBy||string||Indicates the sorting order for content entries. By default entries are displayed in alphabetical order by their ID property||
||itemHREF||string||Use this field to provide an optional URL to trigger when selecting an item from the list. To indicate the ID of the selected entry, use the token %id||
||pagingHREF||string||URL format to use for paging. Use %pageNumber for the page number value||
||itemsPerPage||string||The number of resources to display at a time||
||startRow||string||Defaults to 1||
||showLabel||string||Display a label for each image?||
||groupBy||string||Groups results by the given field||
||itemProperties||string||List of resource properties to display for each item||
||package||string||Use this field to limit the list to only a specific package||
||searchTerm||string||Filter resources||
||searchFields||string||Which fields to use for filtering resources. Defaults to id, package and description||
||searchFilter||string||A sql expression used to filter the resources||
||width||string||Width in pixels for the thumbnails. Can be empty.||
||height||string||Height in pixels for the thumbnails. Can be empty.||
||thumbnails||string||Indicates whether to automatically generate the thumbnails for the images. Defaults to True||
||thumbnailsPath||string||When thumbnails are created automatically, this setting tells which folder within the app root will be used to store the generated images||

[[br]]

# Usage Notes
_None_
