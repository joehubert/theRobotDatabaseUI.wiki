Back to [[Application Requirements|Application-Requirements]]

## Overview
This page describes the basic page constructs that will be used in the application.
### Page Type Summary
There will be a set of page types that the application will utilize in different contexts. These pages which will be detailed in the appropriate sections include:
* List page
* Detail page
* Create/edit page

### Page Details
* Pages will typically include a navbar component at the top of the page.
* The navbar will display the context (Organizations, Robots, etc) at the left of the panel
* The navbar will commonly display links to these pages types per context:
    * List: displays paginated list of objects
    * Search: displays a fieldedsearch criteria page
    * Results: displays the results of the latest search
    * Random: displays the detail page for a random object within the context
    * Create: displays the create/edit page for the current context object
    * Latest: displays list of the latest news and information
    * Auto-Link: initiates the URL auto-link process feature for the application

#### List Pages
* List pages display tabular information. Each object (organization, robot, etc) will define the table
* Tables should be sortable by all columns
* List pages will include a left-hand filter panel that will include fields that allow the user to constrain the rows displayed.
* Double-clicking a list item will deliver the user to the detail page for that object
* The list will include an edit action icon for authorized admin users
* These pages will be implementations of a list page
    * Results: a list page displaying objects resulting from the last search
    * Latest: a list page of links sorted by published date or date added 

#### Detail Pages
* These pages will display read-only details for the selected item.
* These pages are reached from
    * List views
    * Search result views
    * Random navbar item selection
* For objects like organizations and robots that have many categories of properties, the details page will have a right-hand pinned table of contents that will link to and indicate the current section of detail (see materializecss example) 

#### Create/Edit Pages
* These pages are only used by the authorized admin user
* These pages will allow the admin user to create a new object or edit an existing one
* For properties that could have more than five options (for example, robot applications), the application will support a lookup dialog to associate the relevant property values.
* The uniqueness and required aspects of values for objects will be driven by the rules defined in the database structure.
