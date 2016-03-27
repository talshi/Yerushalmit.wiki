# SDS - Software Design Specification

## 1. Introduction Document Goals & Capabilities

This document serves us as a documentation and a guideline of implementation of our project.
Diagrams attached to this document provide analytic design of each part of the whole system and connecting all the diagrams constitutes the architecture of the system.
It supplies a snapshot of the intended system from multiple points of view.
Finally, it is the “how will we do it” part after we wrote the “what will we do” part, which is the SRS. 

|Capability| Risk Level if not implemented|Capability Description|
| ------------- |:-------------:|:-----|
| Add an image      | Critical  | Convert an image to a map|
| Add a new marker to the map      | Critical       |   Marker will indicate an activity |
| Edit activity information (name, date, etc) | Critical      |    Know the activity’s information and the ability to classify the activities |
| Delete a marker| Critical |Manage old and irrelevant activities |
|Sort  activities by category | Medium | Show the relevant activities only|
|Manage activities |Medium|Implement a management page with deletion/editing activities.|

## 2. [Deployment Diagrams](https://github.com/talshi/Yerushalmit/wiki/UML-Modeling)
The deployment diagram describe the hardware devices and software that our program is based upon.

## 3. CRC Cards & [Class Diagrams](https://github.com/talshi/Yerushalmit/wiki/Class-Diagrams)

#### Activity
|Responsibilities|Collaborators|
| ------------- | ------------- | ----- |
|Know details about the activity|Category|
|Know its category|Category|
|Edit activity||
|Does the activity is shown on map?|Category|

#### Mapify
|Responsibilities|Collaborators|
| ------------- | ------------- | ----- |
|Init the objects module|Map, activityList, categoryList, DBController|
|Add new object|activityList, categoryList|
|Remove an object |Activity, Category|
|Get the activities depending on the category|Activity, Category|

#### DBController
|Responsibilities|Collaborators|
| ------------- | ------------- | ----- |
|Get data from the DB|DB|
|Set data in DB|DB, activity properties, Category properties, Map properties|

## 4. [Sequence Diagram](https://github.com/talshi/Yerushalmit/wiki/sequence-diagram)
![seq diagram](https://raw.githubusercontent.com/talshi/Yerushalmit/master/UML/seq.jpg)
## 5. Persistence

#### Website:
The website based on wordpress, therefore it is based on wordpress database. All pages, content and any kind of data in website will be stored in our own wordpress database.

#### Plugin:
The information about the activities will be stored in database placed at organization’s server.
Temporary information, which may be extracted from the database by sorting and classification, will be stored in data structure (it can be a list or array, but it is not necessary it supports any kind of sorting). This data structure will be used as temporary storage for data which will be shown on map.

###### Note:
plugin data might be stored in different way, e.g in file as JSON/XML data. The exact way to store plugin data will be decided in the implementation stage.

## 6. Non-functional Requirements
* External interfaces
  * Mailchimp - install this plugin on the wordpress website.
  * Donation management system - the organization uses an external donation system. The requirement is to continue use it.
* Wordpress website based requirement
  * All system’s components are based on wordpress, as required.
  * Wordpress CMS provides simple management interface which does not require any knowledge in software development or programming languages.
  * The plugin is also based on wordpress. It is installed by using wordpress’ plugin installation manager.
* Mobile compatibility / Responsive website
  * Wordpress supports mobile compatibility as default.
  * As already said, the plugin based on wordpress, therefore it will be also responsive.

## 7. Risks Management
| Risk | Explanation | Severity | Probability | Lowering the risk | Competing |
| ---- | ----------- | -------- | ----------- | ----------------- | --------- |
|      |             |          |             |                   |           |
|      |             |          |             |                   |           |
|      |             |          |             |                   |           |
|      |             |          |             |                   |           |
|      |             |          |             |                   |           |
|      |             |          |             |                   |           |
|      |             |          |             |                   |           |

## 8. [User Manual](https://github.com/talshi/Yerushalmit/wiki/User-Manual)

## 9. Initial Test Plan
* Wordpress Test Plan
  * Wordpress is an external system, which has its own updates and upgrades.
  * Therefore, this unit will not be tested in depth.
  * However, trivial checks will be tested. e.g create new page/edit existing page/delete page or add any kind of content.
* Plugin Test Plan
  * Installation test.
  * Management setting test.
    * Add a picture test (and a non-image file).
    * Add markers to map with all information required. Check they saved to database.
    * Delete markers from map. 
    * Edit markers.
  * Using plugin test.
    * Open markers and check the information is valid. It should open a bubble with all the information (Google Maps style).