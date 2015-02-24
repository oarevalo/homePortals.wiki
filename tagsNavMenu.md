[[PageOutline]]
# Overview
This content renderer displays a simple navigation menu.

[[br]]

# Properties
||*Name_'||'''Type'''||'_Description*||
||type||string||Indicates the type of menu to display. Accepted values are: Horizontal, Vertical and Plain. Default is 'horizontal'. Use 'plain' to display the menu as an unstyled list||
||pages||string||List of pages to display on the menu. If empty, includes all pages in the current folder. You can use the format: page|title to provide a custom nav title for each page.||
||folder||string||Use this attribute to list all pages on the given folder. This is only used if the 'pages' argument is empty.||
||exclude||string||List of pages to exclude from the menu. This only takes effect when the 'pages' argument is empty.||
||fontcolor||string||Used to indicate the font color on the menu items. Only used for 'Horizontal' and 'Vertical' list types. To fall back to the current page's style, use 'none'.||
||bgcolor||string||Used to indicate the background color on the menu items. Only used for 'Horizontal' and 'Vertical' list types. To fall back to the current page's style, use 'none'.||
||hovercolor||string||Used to indicate the background color on the menu items when hovering over them. Only used for 'Horizontal' and 'Vertical' list types. To fall back to the current page's style, use 'none'.||
||pageHREF||string||Use this field to provide the format for the page URLs on the menu. To indicate the page name of the selected item, use the token %pageName. By default is '?page=%pageName'||

[[br]]

# Usage Notes
_none_
