Enable plugin first !!!

{articlesofcategory=CATEGORY ID, |COLUMNS|, |START|, |LIMIT|, |ORDER BY|,|SHOW/HIDE Active Items|,|Separator|,|Value Field|,|Exclude ID list|,|CSS Style|,|Recursive|}

    CATEGORY ID: Category ID

And optional parameters:

    COLUMNS - optional, to show the list in columns
    ORDER BY - (optional) is an any field of #__content table (where articles are stored) to order by. You may reverse order (descending order) by adding DESC after field name.
        fields to order by (articles): title, ordering, created
        fields to order by (menu Joomla 2.5): title, lft (it's for ordering)
    SHOW/HIDE Active Items

    Values:
        show - Show the link to the page even if the visitor is on it
        showinactive - Show the title only - no link
        hide or blank(no value) - Hide the link if the visitor is currently on this page
    Separator: Is a character to put between item
    Value Field: Is #__content or #__menu table field to get value from:
        title
        created or "created:Y-m-d" PHP date format.
        modified or "modified:Y-m-d" PHP date format.
        publish_up or "publish_up:Y-m-d" PHP date format.
        ordering
        metadata
        metakey
        featured
        hits
    It is also posible to get a parameter value: "params:menu_image" or "params:menu_image_css" etc. A parameter depends on a component (Menu Item Type)
    A list of vield values also accepted, example: "params:menu_image,title"
    Another example: "params:menu_image:button" - a buttomwith the image and menu title
    Special Value fields:
        button - will render a button with the menu title and an image is exists.
        linkandtitle - will render a link tag with the title.
        encodedlink - will return urlencoded link to a menu item.

 

    Exclude ID list: Article or Menu Items to hide, list of IDs

 

List of fields for example: title, created, modified, ordering

example:

{menuitemsoftype=main-menu,0,0,0,title,showinactive}
Articles,Documentation,Forum,Home,My Downloads

{menuitemsoftype=main-menu,0,0,0,title,showinactive,"

","link"}
/articles
/documentation?view=catalog
/support-forum
/?view=catalog
/my-downloads?view=catalog

{menuitemsoftype=main-menu,1,0,0,title,showinactive}

    Articles
    Documentation
    Forum
    Home
    My Downloads