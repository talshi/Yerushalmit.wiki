## Iteration Goals
- Building the whole wordpress website (i.e the rest of the content, other plugins the organization team require etc...)
- Wordpress template Installation.
- Building update DB functions.
- Plugin final Installation.
- Refactoring code.
- Final Tests.

## Roles
- Scrum Master: guybi

## Issues
- Open issues  

![](https://raw.githubusercontent.com/talshi/Yerushalmit/master/Doc/Iteration_4/open_issues.png)  

![](https://raw.githubusercontent.com/talshi/Yerushalmit/master/Doc/Iteration_4/open_issue_2.png)

![](https://raw.githubusercontent.com/talshi/Yerushalmit/master/Doc/Iteration_4/open_issue_3.png)

- Closed issues

## Iteration Result
We made code refactoring and now the code is organized and easy to edit.
All the tests were passed.
The plugin was installed on the server.  
We optimized and improved almost every page in the plugin.  
We added some DB functions for buttons we added in UI (remove selected and remove all).  
We also added page for managing activities images.  
The plugin is quite responsive (but not perfect). But it's not a problem because the plugin was not designed for easy mobile use (it is possible but not comfortable). We assume that the client will prefer to use the plugin with PC.
If there was a significant need for mobile use, we were planning the system UI differently.

## Team Cooperation
In this iteration, we worked together as much as we could (2-4 people at the time, at least one from the server's side and at least one from the client's side).  
We made the integration of all the components in the system (i.e. we connected the DB to the admin page and to the website). All of this will be explained in detail as follows.  

## Tasks Status
- The content will be entered by the organization. We just added some random content for visual impression.  
- We finished to install and configure the template (continued from iteration 3).  
- DB is finished. We connected all the components (buttons, tables, etc) with DB. We can save, update or remove data as we wish.  
- We installed the last version of the plugin in the server.  
- The most significant task we chose to do is code refactoring. Actually, in this iteration we optimized all what we can. We removed unnecessary code and notes, and we divided all files (CSS, JS, HTML, PHP) to seperated files for modularity.  
- We did final tests. It will be discussed in detail in [Testing](https://github.com/talshi/Yerushalmit/wiki/Itr4_Wordpress-template%2C-Plugin-installation-and-tests/_edit#testing) .

## Points Summary
- Wordpress template Installation - 8 points
- Building update DB functions -  10 points
- Plugin final Installation - 8 points
- Refactoring code - 10 points 
- Final Tests - 10 points

Total: 46

## Iteration Conclusion
The most important this we learned in this iteration is how to work together as a whole team.  
Until now, we divided to small teams (or sometimes alone). This week, we had to do the integration of everything, therefore we had to sit together.  
The work was professional, everyone knew their job and if there were problems during the integration, we fixed it very fast.  
In conclusion, the decisions we made during the iterations were considered enough, with thinking about each part of the process.  
For improvement we will mention that sometimes we over-estimated our time and sometimes tasks were not finished on time. Therefore, this caused unnecessary pressure.

## Demonstration
- Manage Map  
![](https://github.com/talshi/Yerushalmit/blob/master/Doc/Iteration_4/demonstration_1.png)  

## Code Review

[Server Side to Client Side (public)](https://github.com/talshi/Yerushalmit/issues/103) -When pointing the cursor on the map a logo should be shown.      
[Server side to Client side - admin](https://github.com/talshi/Yerushalmit/issues/104) -In Manage-Activity page change the text field type from text to date.   
[Server side to Client side - admin](https://github.com/talshi/Yerushalmit/issues/106) -After closing the form of adding new activity you should clean the text fields values.  
[Client side to server side](https://github.com/talshi/Yerushalmit/issues/105)-when you change the main image you should clean the activity table in order to determine a new marker.    

## Testing
Most of the tests were done on the UI.  
We make sure that all buttons (for add, update or remove) worked as well.  
We also made validation tests in all the forms, to make sure the user will not enter invalid information.    

- Database tests:
  - Insert/Update/Delete test for map table with real values from the client side.  
  - Insert/Update/Delete test for activities table with real values from the client side.  
  - Insert/Update/Delete test for categories table with real values from the client side.  
  - Insert/Update/Delete test for activities_image table with real values from the client side.  
  - Insert unvalid values in the text filed to the dataBase in the admin side.  
  - Press on the "save" button when fields are empty - required tests.
  - validation - try dropping unexist table.   

- Client side - admin
  - Validiation - we pressed on save image and upload image buttons with no values.  
  - Check the connection between the DB and the client - admin.
  - Check the sort by category name in manage category page.

- Responsive tests:
  Test the plugin in mobile - the test did not pass. There are issues we did not have time to solve. Read [Iteration Result](https://github.com/talshi/Yerushalmit/wiki/Itr4_Wordpress-template%2C-Plugin-installation-and-tests/_edit#iteration-result) for more details.

## Project Summary Report

#### Manuals:

- [User Manual](https://github.com/talshi/Yerushalmit/wiki/User-Manual) 
- [Developer Manual](https://github.com/talshi/Yerushalmit/wiki/Developers-manual)

#### Team's Spirit
At the beginning ,we have used the [Code of Conduct](http://) for the project being at progress. 

#### Developing Process
The develop progress was divided into 5 iterations:
- Iteration 0 - ZFR - Zero Feature Release. 
- Iteration 1 - MVP - Minimum Viable Project.  
- Iteration 2 - Database and Mapify Plugin.  
- Iteration 3 - Content, UI and Mapify.
- Iteration 4 - Wordpress template, Plugin installation and tests.  

summery for all iteration:
  
- Iteration duration - each iteration took two weeks, it was enough time to finish all iteration tasks.
- Number of iteration - the number of the iteration was enough, it enabled us to divide the main tasks into sub-tasks. Every iteration had a context, an unique milestone, that expresses a  main idea in the project.     
- Summery-points - We set the points to a scala from 8 to 13:  8- for easy task, 10- for medium task 13- for hard task. In that way we can manage our tasks by the time we have to spend for them, and the complexity of the tasks - if there are things we should learn before comitting the changes.
- Itreation conclusion -helped us plan our next iteration better, and learn what we've done wrong in previous iterations.      

#### Project Reflexion

- For DB mangement, we wanted to use mongoDB, and to established databse. But while re-thinking we learned that we can use wordpress's database. And eventually we started using mySQL.
- We had a problem that we didn't understand the connection between php and javascript and how it works together. It took us a long time to learn how these two languages communicate. Eventually, after a lot of effort and time we solved the problem using, among the rest , ajax.
- At the beginning, team's coopration was a bit hard for some of the team, afterwards, we have learned how to work together as a team, and acheived great results.  