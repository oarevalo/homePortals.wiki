[[PageOutline]]
# Overview
Displays a list of available Content resources with a customizable URL.

[[br]]

# Properties
||*Name_'||'''Type'''||'_Description*||
||orderBy||string||Indicates the sorting order for content entries. By default entries are displayed in alphabetical order (A to Z). Possible values are: A to Z,Z to A,Older first,Newer first||
||showIntro||boolean||Toggles whether to display a small intro paragraph for each entry. Defaults to False||
||itemHREF||string||Use this field to provide an optional URL to trigger when selecting an item from the list. To indicate the ID of the selected entry, use the token %id. You can also use the tokens %package and %startRow||
||pagingHREF||string||URL format to use for paging links. Use %pageNumber for the page number value||
||itemsPerPage||numeric||The number of resources to display at a time. Defaults to 10||
||startRow||numeric||The initial row to display. Defaults to 1||
||package||string||Use this to show only content resources from a given package||

[[br]]

# Usage Notes
_none_