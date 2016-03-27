#SDS - Software Design Specification

## 1. Introduction Document Goals

This document serves us as a documentation and a guideline of implementation of our project.
Diagrams attached to this document provide analytic design of each part of the whole system and connecting all the diagrams constitutes the architecture of the system.
It supplies a snapshot of the intended system from multiple points of view.
Finally, it is the “how will we do it” part after we wrote the “what will we do” part, which is the SRS.

## 2. Main Product Features & Capabilities

|Capability| Risk Level if not implemented|Capability Description|
| ------------- |:-------------:|:-----|
| Add an image      | Critical  | Convert an image to a map|
| Add a new marker to the map      | Critical       |   Marker will indicate an activity |
| Edit activity information (name, date, etc) | Critical      |    Know the activity’s information and the ability to classify the activities |
| Delete a marker| Critical |Manage old and irrelevant activities |
|Sort  activities by category | Medium | Show the relevant activities only|
|Manage activities |Medium|Implement a management page with deletion/editing activities.|

## 3. Introduction Document Goals

* [Risk Management](http://)
* [user manual](http://)
* [SDS Review Summary](http://)

## 4. [Deployment Diagrams](https://github.com/talshi/Yerushalmit/wiki/UML-Modeling)
The deployment diagram describe the hardware devices and software that our program is based upon.

## 5. CRC Cards & [Class Diagrams](https://cloud.githubusercontent.com/assets/17564508/14064039/105ed488-f3f9-11e5-87d2-19c24474500d.png)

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

##Behaviour : Sequence and/or State Diagrams

[Sequence Diagram](https://github.com/talshi/Yerushalmit/wiki/sequence-diagram)
##Persistence

##Non-functional Requirements

##Initial Test Plan (optional)
