[[PageOutline]]
# Overview
Use this content renderer to creates a simple form on the page.

[[br]]

# Properties
||*Name_'||'''Type'''||'_Description*||
||elements||string||The elements on the form as a comma delimited list.||
||action||string||Action URL for form submission. Defaults to same page.||
||method||string||Form submission method: Get or Post. Defaults to 'Post'.||
||submitLabel||string||The label to use for the Submit button. Defaults to 'Submit'||

[[br]]

# Usage Notes
Each element on _elements_ attribute can be either a single string value or a list delimited with the "|" character.

Each element can have any of the following formats:

* field_name|field_type|field_label|field_value
* field_name|field_type|field_label  (value is empty)
* field_name|field_type   (name is used as a label, value is empty)
* field_name  (name is used as a label, type is 'text' and value is empty)
