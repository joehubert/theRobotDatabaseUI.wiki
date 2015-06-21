## Overview
This page describes application functionality that will automatically link submitted URIs with records in the Robot Database.

## Requirement Details
### Use Case Summaries
#### Admin User Submits Link
1. From the UI, the user clicks the action: Submit Link
1. The system displays the Submit Link page
1. The user enters the link and selects the types of objects that should be linked
1. The user indicates if the results should be verified
1. The user clicks the Auto Link action
1. The system returns the objects that will be associated to the link
1. The user removes objects that should not be associated to the link
1. The user adds objects that should be associated to the link
1. The user selects the action: Complete
1. The system persists the link and the associated objects

##### Alternate Use Case Detail
* If the link is already in the database, the system will indicate so and display the currently linked items
* The user can remove and add links as per the standard use case

#### Non-Authenticated User Searches for Articles
1. The user clicks the News and Info menu link
1. The system displays the News and Info main page and defaults to the recently added links tab
1. The user clicks a link
1. The system displays the content in the app's containing window that includes ad panel and the links from the article to database objects
1. The user clicks an object link. The system displays the link in a new window

##### Alternate Use Case Detail
* The user clicks the Search tab on the News and Info main page
* The user enters search criteria and clicks the action: Search
* The system returns links that match the criteria
* Refer to use case above for details on clicking links

#### Non-Authenticated Reader Reads News Feed
In this use case, the user browses the list of posts, most recent first...
But the added value to using the Robot Database feed as to other feeds, is the "glossary type" linking for each article:
* When the user clicks an article link, the article content is displayed in an inner div.
* The outer div contains links to organizations, persons, and robot records stored in the robot database
* So if an article mentions a particular organization, the reader can click that link and display the Robot Database page for that organization...

##### Use Case Supporting Details
###### Submit Link Page
(wireframe)





