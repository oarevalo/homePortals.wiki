[[PageOutline]]
# Overview
This content renderer displays the contents of an RSS feed.

[[br]]

# Properties
||*Name_'||'''Type'''||'_Description*||
||feedID||resource:feed||Use this property to select an RSS feed from the resource library||
||rssurl||string||The URL for the RSS feed. Use this property to explicitly enter the URL of the feed. This is ignored when indicating a feed from the resource library.||
||maxitems||numeric||Maximum number of feed items to display. Defaults to 10||
||titlesonly||boolean||Determines whether to display only the title and link for each item, or to display an excerpt along with the title. Defaults to True||
||readMoreURL||string||If not empty displays a Read More link pointing to this URL||
||showRSSTitle||boolean||Controls whether to display the feed title above the feed items. Defaults to True.||

[[br]]

# Usage Notes
RSS Feeds are cached using the same cache settings defined for the Catalog.
