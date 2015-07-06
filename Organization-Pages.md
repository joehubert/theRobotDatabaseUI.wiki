Back to [[Application Requirements|Application-Requirements]]

## Overview
To do...(pages related to companies and organizations in the robotics business...)

## Organization Pages
* The Organization pages will have a navbar with these link options:
    * List
    * Search
    * Results
    * Random
    * Create

### Organization List
* This link delivers the user to a paginated display of all organizations.
* The default sort is by organization name ascending.
* The last column in the table will be an edit action icon for the authorized admin users only. Clicking this icon will deliver the user to the Edit page.

#### Table
| Field | Database | Notes |
|-----|-----|-----|-----|
|Name||||
|Type||||
|Sector||||
|URL||||

#### Left-Hand Filter Panel
| Field | Type | Filter |
|-----|-----|-----|
|Name|String|Match contains|
|Type|Multi-Value|Match in list|
|Market Segments|Multi-Value|Match in list|
|Attributes|Multi-Value|Match in list|
|Locations In|Location Properties|See notes below|

### Search
For the initial release, the search page will display the same fields used in the left-hand filter panel for the list page.

### Results
* The results page will have the same structure as the List page.
* The page will display the organizations matching the most recent search.
* If no search has been submitted, the link will be disabled.
* Results will be paginated.

### Random
* The random page is an instance of the Detail page.
* The system will select and display an organization at random.

### Detail Page
* The detail page displays the details for the selected (or random) organization.
* The organization detail page will have these sections
    * General
    * Attributes
    * Market Segments
    * Robots
    * Locations
    * Persons
    * Event History
    * Links
* The organization detail page will have a right-hand table of contents panel that tracks and links to the sections listed above.

#### Section Details
##### General
* This section will be a card with this organization information:
    * Name
    * URL
    * Type
    * Sector

##### Attributes
* This section will be a card listing all the linked attributes for the organization

##### Market Segments
* This section will be a small table indicating
    * Market Segment
    * Percent of Business
* Sorted by Percent of Business descending

##### Robots
* This section will be a table of the robots associated to the organization, sorted by rank ascending
* Table will include
    * Robot name
    * Org involvement

##### Locations
* This section will be a table of the locations associated to the organization, sorted by rank ascending
* Table will include
    * Location Type
    * Address 1
    * Address 2
    * Address 3
    * City/Locality
    * State/Region
    * Postal Codess
    * Country

##### Persons
* This section will be a table of the persons associated to the organization, sorted by rank ascending
* Table will include
    * First + Middle + Last Name
    * Title
    * Start Date
    * End Date

##### Event History

source query first, target second

##### Links
* Title
* Link Type
* Published Date


### Create
