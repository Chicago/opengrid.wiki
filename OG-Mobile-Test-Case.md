<br>
<div align="left"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/eki.gif"></div>
<div align="right"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/combine13.jpg"></div> 

<H1 align="center"><b>Open Grid 1.0</b></H1>
<H2 align="center"><b>OpenGrid Mobile Test Case</b></H2>
<H2 align="center"><b>Version 1.0</b></H2>
<br>
<H3 align="center"><b>Submitted By:</b></H3>
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/eki.gif"></div>
<H4 align="center"><b>September 2015</b></H4>

<br>
# Table of Contents

* [ACCEPTANCE](#acceptance)

* [REVISION HISTORY](#revision-history)

* [PROJECT OVERVIEW](#project-overview)

 	* [Document Purpose](#document-purpose)

* [SETUP](#setup)

 	* [Test environment and client](#test-environment-and-client)

* [OPENGRID MOBILE APPLICATION TEST CASES](#opengrid-mobile-application-test-cases)

 	* [User Roles](#user-roles)

 	* [Authentication and Authorization](#authentication-and-authorization)

	  * [Login and Logout](#login-and-logout)

 	  * [Session Time-Out](#session-time-out)

 	* [Page Layout](#page-layout)

	* [Quick Search](#quick-search)

	* [Monitor mode of Quick Search](#monitor-mode-of-quick-search)

	* [Advanced Search](#advanced-search)

	* [Table Functions](#table-functions)

	* [Manage saved queries](#manage-saved-queries)

* [ADMINISTRATION “MANAGE” FUNCTION](#administration-manage-function)

	* [User Administration](#user-administration)

	* [Group Administration](#group-administration)
<br>
<br>

# Acceptance

The signatures below indicate that the City of Chicago’s Department of
Innovation and Technology concurs with the test plan described in this
document prepared by Electronic Knowledge Interchange.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Department of Innovation & Technology Date

## **Revision History**

<html>
<table>
<tr>
<th>Revision</th>
<th>Date</th>
<th>Author</th>
<th>Notes</th>
</tr>

<tr>
<td>1.0</td> <td></td> <td>Diana Clem</td><td><li>Initial Version</td></tr>

<tr>
<td>1.0</td> <td></td> <td>Regina Hightower</td><td></td></tr>
</table>
</html>

<br>
## Project Overview

<p>The City of Chicago’s Department of Innovation & Technology (DoIT)
developed OpenGrid, an enterprise geographic information system, to
support situational awareness, incident monitoring and responses. In
lieu of reviewing numerous and disparate reports, OpenGrid  provides
access to service calls, asset locations, building information,
tweets and other critical information.</p>

<p>The OpenGrid architecture consists of three primary parts: the user
interface, service layer, and data layer. The user interface is design
to remain unchanged. The service layer is meant to be flexible to any
data source. The data layer will be implemented based on client
specifications. From the application layer, users may then query data by
type, time and distance from a point or within a boundary, and retrieve
real-time or historical data.</p>

### Document Purpose

<p>This document contains scenario based test scripts for Mobile device (IOS and Android)
that will walk a user through the possible paths that's presented 
while navigating the application and the expected results of each
action. The document also contains sample data-sets that can be used
to conduct testing.</p>

## Setup

<p>Test Cases can be completed by accessing the application in <b>DoIT’s</b>
quality assurance environment. </p>

### Test environment and client

<p>These tests have been performed in the QA environment using the Open
Grid client application.</p>

## OpenGrid Mobile Application Test Cases

<p>This section specifies the test cases that should be executed in order
to complete Quality Assurance Test of the <b>Open Grid 1.0 (OG1.0)</b>
application.</p>

<p>The <b>‘Execution Steps’</b> on each <b>‘Test Case’</b> outline the actions to
be taken to complete the test case. For each execution step, please
confirm that the actual results match the expected results identified in
the <b>‘Expected Results’</b> column.</p>

### User Roles 

<p>The test cases below cover the user roles identified in requirement 2.1</p>

- Administrator: Are able to add and remove users to and from the system.

- Full Access-Real-time: public safety users; may access data in real-time.

- Full Access-Reporting: public safety users; may accept slight delay in data freshness.

- Basic Access-Reporting: non-public safety users: may accept slight delay in data freshness.

## Authentication and Authorization 
###  Login and Logout
<font color="red"><b>Precondition:</font> User has unique User ID and password.</b>
 
<table>
<tr>
<th>Execution Steps</th>
<th>Expected Results</th>
<th>Actual Result</th>
<th>Comments</th>
</tr>

<tr>
<td><b> 1. Login</b> <br><br> Launch app: https:xxxxxxxxxxxxxxxxxx</td>	

<td>
<p>When the application is initially opened on the browser and no active OpenGrid 1.0 session exists, a login window will be displayed.<br><br> Id and password fields should be enterable.<br><br> Login button should appear only after id and password are entered.</p> 
</td> <td></td>	<td></td>
</tr>

<tr>
<td> <b>2. Valid login</b> <br><br> <p>Execute step 1. Use an userid with access to OpenGrid</p>   
<ol type="a"><li>Type in valid userid and password. Select login button.</li></ol></td>
<td><ol type="a"><li> Type in valid userid; remove the additional space from the userid by hitting the backspace button.<br> In the Password textbox enter the user password. Click the Login button. Application landing page should appear. Logoff </li></ol></td> 
<td></td> 
<td>Open Grid uses its own database.</td>
</tr>

<tr>
<td><b>3. Invalid login</b> 
<p>Execute step 1.</p>
<ol type="a"><li>Type in invalid userid and/or password, then click on the login button.</li><ol></td> <td>
<p>User should get an error message -</p> 
<ol type="a"><li>“The login failed due to invalid username/password.”</li>
</ol></td> 
<td></td> <td></td>
</tr>

<tr>
<td><b>4. Logout</b>
<p>Execute step 2.</p>
<p>Go to the command bar; click the box on the right side. From the dropdown list select your name, click on the down arrow dropdown list, and select Logout.</p></td> 
<td><ul type="none"><li>Logout should be in the name dropdown list.</li><br>
<li>Upon execution of Logout, the login screen should display. A message should appear “You have been logged out”.</li></ul></td> 
<td></td> <td></td>
</tr>
</table>

## Session Time-out

#### Functional Requirements

<b>Session Timeout</b>

<p>After the application has been idle for 30 minutes, the user will be
logged off. The next action on the screen will result in display of
login page with a message indicating that the session has expired.</p>

<font color="red"><b>Precondition:</font> Establish valid login session.</b> 
<html> 
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Results</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>

<tr>
<td> 
<ol type="b"><li>Login and then have 30 minutes of inactivity. Attempt any command on OG 1.0 (The number of minutes is configurable).</li> <br>
<li>Type in invalid id and password.</li><br> 
<li>Login, perform quick search of tweet data “Tweet xxxx” to invoke the monitoring refresh. Have 35 minutes of no keyboard activity.</li>
</ol></td> 

<td>
<ol type="b"><li>Login page should be presented with message: “Your session has timed out. For your security, you were logged off”.</li><br>
<li>Message should be replaced with “The login failed due to invalid username/password.”</li><br>
<li>Session should not time-out.</li></ol> </td> 
<td></td> <td></td>
</tr>
</table>
</html> 

## Page Layout

***Functional Requirements Ref: 2.3.1-2.3.2*** <br>
***Page should match Functional Design section 3.1***
<br>
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/2015-12-01_1211.jpg"></div>
<div align="center"><b>User with Administrative Rights</b></div>
<div align="center"><b>Android and Iphone</b></div>
![](https://github.com/Chicago/opengrid/blob/master/docs/media/combine10.jpg)
<br>
<br>
<div align="center"><b>User without Administrative Rights</b></div>
<div align="center"><b>Android and Iphone</b></div><br>
![](https://github.com/Chicago/opengrid/blob/master/docs/media/combine11.jpg)

<br>
<br>
<html>  
<table>
 <tr>
  <th>Execution Steps <br> Page Element#, Element Name/Description</th>
  <th>Expected Results</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>

<tr>
<td> 
<ol><li>Quick Search Bar;clicking on the quick search hint icon will display a “cheat sheet” with all the available commands and syntax.</td> 

<td>
<ol type="a"><li><p>Should be able to type a value into the in quick search bar.</p></li>
<li><p>Clicking on the hint icon should bring up the “cheat sheet” with available syntax to run a quick query. This box should not block the quick search and should remain visible until closed.</p></li></ol></td> 
<td></td> <td></td>
</tr>

<tr>
<td> 2. Command bar</li><br> 
<ol type="a"><li>Click the icon <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/manage.jpg"> to the right, a drop list will appear. Select “Advanced Search” to bring up the advanced search panel. </li> 
<li>Click on “Clear Data” under advanced search this will clear the map and table view.</li>
<li>Userid with admin rights. Click the dropdown icon to the right, Click on “Manage” to bring up the administration screens.</li>
<li> Userid without admin rights. “Manage” should not be an option within the Command Bar.</li></ol></td> 

<td><ol type="a"> <li> Side panel should expose with the Advanced Search menu. Values already on map remain.</li> <br> <li> All values on the map grid and search panel are reset. Monitoring is turned off.</li> <br>
<li> Side panel should expose with Admin screen and options.</li><br> 
<li> “Manage” button should not be on command bar</li></ol> </td> <td></td> <td></td>
</tr>

<tr>
 <td>3. User panel, displaying the name of the currently logged in user with a drop down arrow to right of the username for logging out.</td> <td>Display as Described. </td> <td></td> <td></td>
</tr>

<tr>
<td>4. Zoom-in/out controls <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image34.jpg">
</td><td>Map should zoom in and zoom out.</td> <td></td><td></td>
</tr>

<tr>
<td>5. Reset Map view and Area Zoom<img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/rest.jpg"></td><td>Map should reset to original view.<br> Map should redirect to include all query results.</td> <td></td><td></td>
</tr>

<tr>
<td>6. Zoom specification control <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image37.jpg"><br> 
Full-Screen control <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image38.jpg"> <br> Geo-location control <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image36.jpg"></td> <td>Map zooms within specific area when a location is selected .<br> Full screen control returns map to full screen mode. <br>Current location of a user is pinned on the map. </td>
<td></td><td></td>
</tr>

<tr>
<td>7. Layer control <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image39.jpg"> will allow the user to switch between:
<ol type="a"><li>Street View</li> 
<li>Aerial View</li> 
<li> Display list of available layers</li></ol></td>

<td><ol type="a"><li>Street View</li> 
<li> Aerial View</li> 
<li>Display list of available layers</li></ol></td> 
<td></td><td></td>
</tr>

<tr>
<td>8. Measurement Tools <br><ol type="a"> <li>Distance between points.</li> <br> <li> Distance around a point.</li> <br><li>Turn off measurement tool by clicking on icon again.</li></ol></td> <td><ol type="a"> <li> Cursor should measure from point to point on the map.  Measurement in feet, miles, yards, meters, or kilometers.</li> <br><li> Create circle around point in feet, miles, yards, meters, or kilometers.</li><br><li>Clear measurement mode.</li></ol></td><td></td><td></td>
</tr>

<tr>
<td><p>9. Expandable table view panel.</p> <p>Perform any quick search</p></td>
<td><p>Bottom panel shows.</p>
<p>Results of data search with displayable fields for each data point.</p></td> 
<td></td> <td></td>
</tr>

<tr>
<td>10. Main map display</td> <td>Default is City of Chicago </td> <td></td> <td></td>
</tr>
</table>
</html>

## Quick Search

*Functional Requirements Ref: 2.12.4, 2.4.1*

> *A Quick Search box can be used to perform common searches that will
> support the following commands/inputs:*

<font color="red"><b>Precondition:</font> Valid Login</b> 
<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Result</th>
  <th>Actual Result</th>
 <th>Comments</th>
</tr>
<tr> 
<td>
<p>Address</P>

<ol type="a"> <li>Type “50 W. Washington” in quick search</li> 
<li>Type in “50 Washington”</li></td>

<td><ol type="a"> <li>Finds the specified address on map and in grid.</li>
<li>Finds 50 East Washington on map and in grid.</li></ol></td>
<td></td> 
<td></td>
</tr>

<tr> 
<td>
<p>Latitude and Longitude</p>
<ol type="a"><li>Type in 41.8270, -87.6423</li> 
<li>Type in 418270, - 87.6423</li></ol></td>

<td><ol type="a"><li>Displays a marker to show location of latitude and longitude entered. Nothing in grid.</li>
<li> No marker on map or in grid.</li></ol></td> 
<td></td> <td></td>
</tr>

<tr> 
<td>
<p>Place Name</p>
<ol type="a"><li>Type “Daley Center” </li>
<li>Type “Eiffel Tower”</li></ol></td>
<td><ol type="a"><li>Shows location of Daley Center, 50 W. Washington. Nothing in grid.</li>
<li> Finds all data points for Eiffel Tower and centers on the map. Data in grid.</li></ol></td>
<td></td> <td></td>
</tr>

<tr> 
<td>
<p>Tweet</p>
<ol type="a"><li>Type "tweet"</li>
<li>Type tweet coupon</li></td>
<td><ol type="a"><li>Pulls up all tweets throughout the grid.</li>
<li>Pull up tweets that have key phrase coupon.</li></ol></td>
<td></td> <td></td>
</tr>

<tr> 
<td>
<p>Weather</p>
<ol type="a"><li>Type “weather 60602”</li>
<li>Type “weather 60611”</li></td>
<td><ol type="a"><li>Displays a point in the middle of the zip code showing weather information. Data also in grid.</li>
<li>Displays a point in the middle of zip code showing weather information. Data also in Grid.</li></ol></td> <td></td> <td></td>
 </tr>
</table>
</html>  

## Monitor mode of Quick Search

<font color="red"><b>Precondition:</font> Valid login to OpenGrid.</b> 
<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Result</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>
<tr> 
<td>
<ol type="b"><li><b>Quick Search auto refresh</b></li>
</ol><ol type="a"> <li>Type in “tweets”. Leave on screen for 35 seconds</li></ol></td>
<td><ol type="a"> <li>After 35 seconds, the screen should refresh the data.</li></ol></td>
<TD></TD> <TD></TD>
 </tr>
</table>
</html>

## Advanced Search
Functional Requirements Ref: 2.4, 2.10, 2.11-2.12 excluding 2.12.4

<font color="red"><b>Precondition:</font> Valid login to OpenGrid.</b>
<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Result</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>

<tr> 
<td>
<p>Existing Queries</p>
<ol>
<li type="a">Click the dropdown box on the right. Go to Advanced Search; <br> Existing Queries: In the commonly used query drop down list select one of the commonly used queries, then click submit.</li>
<li type="a"> Load saved query drop down select the saved query, click submit.</li></ol>

<p>Adding data sets and Standard filters</p>

<ol type="a" start="3">
<li> Click on add datasets, select the saved dataset from the list (for ex: twitter). Click submit.
</li>
</ol>

<p>Add a rule or group to your dataset</p>
<p>Adding a rule gives you the option to query by date, city, screen name or text.</p>
<p>Additional/Geo-spatial filters</p>
<p>There are two filters to search by “Within” and “Near”</p>

<ol type="a" start="4">
<li> Select within, the dropdown menu consist of Map Extent, Drawn Extent, Citywide, Zipcode and Ward. Click on Drawn Extent and submit.</li>
<li type="a"> Clear Data - On the command bar to the right select the icon and click on the Clear Data button.</li>
<li type="a">Reset on advance search</li>
<li type="a">Modify the color, size and opacity of the points using icons in advanced search.</li>
<li type="a">Select Near, there are options to have “Me” or "Near Marker".  Select Near me, select “Me”, and then submit.</li>
<li type="a">Select Marker, place markers on the map to specify points, click submit.</li>
</ol></td>

<td> 
<ol>
<li type="a"> The results from the commonly used query should appear.</li>

<li type="a">The results from the saved query should appear.</li>

<li type="a">The results from the dataset should appear on the map.</li>

<li type="a">Map, table and advance search are all reset as if initially logging on.</li>
<li type="a">Map and table do not change. Criteria on advance search panel are removed (as if initial time to Advanced Search).
</li>

<li type="a">Attributes should change as specified.</li>

<li type="a">Attributes should appear or change as specified after submit button.</li></ol>

<p>Note: Make sure the location services is set to ON for the Near Option to function.</p>

<ol type="a" start="8">
<li>The Near Me function should display a marker near your location.</li>
<li type="a">The results from the query should appear.</li>
</td>

<td></td> <td></td>
</tr>
</table>
</html> 

## Table functions
<font color="red"><b>Precondition:</font> Valid login to OpenGrid.</b>

<p>Complete an Advanced Search with results. At the bottom of the screen, pull up the table grid. The table consists of standard columns: Date, Screen Name, Text, City, Latitude and Longitude. When the phone is held vertically - to the right under the menu bar there is a search text box. If the phone is held horizontally - to the left next to the menu bar the
search textbox will display.</p>

<p>The menu bar holds functions for Columns, Exportation, Graph, Heat Map, Tile Map and Refreshing. The columns in the table grid are interchangeable; allows the user to add or remove columns suitable to the end user preference.<br> <br>The export function is a drop down format that gives you the option to export the data from the table into csv, pdf or excel format. <br><br> The graph icon allows the user to place the data into a graph based off the query data-set results. <br><br>The Heat Map gives you a graphical representation of data where the values contained in a matrix are represented as colors. The refresh function allows you to pause, resume or refresh data within the grid. The Tile Map presents an overview of selected data in tile format.</p>

<html>
<table>
<tr>
  <th>Execution Steps</th>
  <th>Expected Result</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>

<tr> 
<td>
<ol type="a"><li>Click on one of the Rows. Click on another Row.</li>
<li>Save query with special characters. Maximize the number of characters.</li>
<li>Save the query with a new name but have the new query name the same as the original query name.</li>
<li>Set multiple color attributes and save query, Clear Data and rerun the save query.</li>

<td>
<ol type="a"> <li> Selected column from the table should highlight on the map. Data bubble should open. On the second click, the first data bubble should close and new one will open.</li>

<li>Saved queries have a maximum character length of over 230 characters. Please be advised when saving a query to create a query name of reasonable length to maintain the appearance of the editing functions in the manage queries panel.</li>

<li>Should get error message within a textbox “A query with name 'Happy Tweets' already exists. This will overwrite the existing query. Continue?” </li>

<li>Colors should display as set. Map and table will clear with the “clear data”. Running the saved query should result in same results. </li>
</ol></td>
<td></td> <td></td>
 </tr>
</table>
</html>

## Manage Saved Queries
<p>All previously saved queries are accessible from the Manage Queries Panel. When this option is selected, a list of the user’s Saved Queries are displayed where user can delete or rename the query. The name of the query is an active link that will perform the search when clicked.</p>

<p>Opening a saved query will invoke the query and used the user options
saved along with the search criteria.</p>

<p>Recently saved queries can also be opened from the Manage Queries Panel. Selecting a specific query from the Load Saved Query dropdown will load the saved query. At this point the user can choose to submit the query as-is or update the query definition to add more datasets or change the query filter and/or save it as a query under a different name.</p>

<font color="red"><b>Precondition:</font> Valid login to OpenGrid.</b>

<html>
<table>
<tr>
<th>Execution Steps</th>
<th>Expected Result</th>
<th>Actual Result</th>
<th>Comments</th>
 </tr>

<tr> 
<td>
<ol type="#"><li>Click the icon on the right; Then click on Advanced Search.</li>
<li>Create a query,name and save it.<br><i><small> (Note: Please create a query name of reasonable length to maintain the appearance of the editing functions in the manage queries panel.)</br></i></small></li></ol>

<ul>
<li>Go to Datasets and Standard Filters</li>
<li>Click on Add datasets; select the dataset from drop down.</li>
<li>Add rule, group or color.</li>
<li>Add additional Geo Spatial Filters (optional).</li>
<li>Create new query name in the "Save Query As" text box; click save.</li></ul>
 
<ol start="3">
<li>Click on “Load saved query”.  A list of saved queries including any new queries added should display from dropbox. Select save query and click Submit.</li>
<li>Click on Manage Queries.</li>
<li>Select from the list of saved queries.</li>
<li>Click on the Search link to return back to Advanced Search options.</li>
<li>Modify color on dataset tab by selecting a color preference; click submit.</li>
<li>Save modified color in dataset, click save.</li>
</ol></td>

<td><ol type="#"> <li>Advanced Search panel displays.</li>
<li>Should display message "Success: Query was saved successfully."</li>
<li>Validate new saved query displays.</li>
<li>New page should display all of your saved queries.</li>
<li>Saved query should be clickable.  </li>
<li>Query should load; query should display in the "Load Save Query" section.</li>
<li>New color should be displayed on the map. </li>
<li>New color should be saved and results of saved query (new color) should display on the map.</li>
</ol></td>
<td></td> <td></td>
</tr>
</table>
</html>

# Administration “Manage” function
## User Administration

<font color="red"><b>Precondition:</font> Valid login to OpenGrid. User has been given access as an administrator.</b>
<p><b>Functional Requirements Ref: 2.16</b></p>

<p>On the application’s administration page, users with Administrator role should be able to add and remove users from OpenGrid Active Directory groups. From the Manage pane, when the Manage Users option is selected from the menu, a user search screen is displayed where users can be searched by typing in the user name (user ID) or given name (will require both First and Last Name).</p>

<p>On the User administration screen, the administrator should also be able to:</p>

-  Add a new User
-  Add a group or groups to a User
-  Update an existing User
-  Delete A User

<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Results</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>
<tr> 
<td>
On the command bar click the icon on the right hand side. <br><br>
Select “Manage”
<br>Select “Manage Users”</td>
<td>
<ol type="a">
<li>Should navigate to Manage Users tab</li></ol>
</td>
<td></td>
<td></td>
</tr>

<tr> 
<td>
<p>Select “New user”</p> 
<ol type="a">
<li> New Users text box consist of:</li></ol>
<ul>
<li>User ID</li>
<li>First Name</li>
<li>Last Name</li>
<li>Groups (Name of Group)</li></ul>

<ol type="a" start="2">
<li>Enter a User ID, Password, First and Last Name</li>
<li>Click on the submit button</li></ol></td>
<td><ol type="a"> <li>New User textbox appears</li>
<li>If ID already exists in the database, a message “user id already exists” should appear upon submission.  If not, continue to save the id.</li>
<li>Data should be retained in the new user text box.</li>
<li>New User should appear in the User ID column under Manage Users.</li></ol>
</td>
<td></td> 
<td>For OpenGrid type in any ID</td>
</tr>

<tr> 
<td>
<p>Add a group/s to a User</p>
<ol type="a"><li>Select from dropdown list. Select each separately and all of them on different user ids and test functionality by logging on as each user.</li></ol></td>

<td><ol type="a"> <li>Each user id should only have the access granted. Each group can have different dataset access. If a user does not have access to a particular dataset, a message will be returned stating that they do not have access to xxx dataset. This occurs for both quick search and advance search data. The dataset will be on the list of available datasets but will return no values and a message.</li></ol></td> <td></td> <td></td>
 </tr>

<tr> 
<td>
<p>Update a User</p>
<p>To the left of the UserID column there is an edit function.</p>
<ol type="a"><li>Click on the small square icon.</li>
<li>Create any updates to the User:</li></ol>
<ul type="none"><li>Update Password</li>
<li> Update First and Last Name</li></ul>
<ol type="a" start="3"><li>Click OK</li></ol></td>

<td><ol type="a">
<li>The Update Item text box appears</li><br>
<li>The updated information should replace the old data.</li></ol>
<ul type="none"><li>The User ID is not be editable.</li>
<li>The Password, First and Last Name are editable.</li></ul>
<ol type="a" start="3"><li>The changes should appear in the columns where updates were submitted.</li></ol>
</td>
<TD></TD> <TD></TD>
</tr>

<tr> 
<td>
<p>Delete a User</p> 
<ol type="a"><li>Click on the circle with the (x) in the middle on the first left column before the User ID column.</li></ol>
<ul type="none"><li>Click Cancel</li>
<li>Click OK</li></ul></td>
<td><ol type="a"> <li>The Manage Users textbox will appear with a question “All queries saved by this user will be deleted as well. Continue?” </li></ol>
<ul type="none"><li><p>If click cancel the User will remain within the list.</li>
<li>Click OK the User will be removed from the list.</li></ul></p></td>
<td></td> <td></td>
</tr>
</table>
</html>                           

## Group Administration
**Precondition:** Valid login to OpenGrid. ID has been given access as
an administrator.

***Functional Requirements Ref: 2.18-2.19***

<p>The administrator must be able to create an OpenGrid group and manage a
group’s membership.</p>

<p>On the group administration screen, the administrator should also be
able to:</p>

- Add a new group
- Add functions and data types to a group
- Update an existing group
- Delete a Group

<html>
<table>
 <tr>
  <th>Execution Steps</th>
  <th>Expected Results</th>
  <th>Actual Result</th>
 <th>Comments</th>
 </tr>
<tr> 
<td>
On the command bar click the icon on the right hand side. <br>
Select “Manage”
<br>Select “Manage Groups”
<ol type="a"><li>Manage Group consist of: 
<ul type="none"><li>Group Details (Group Overview)</li>
<li>Functions (Types of functionality assigned to the Group)</li>
<li>Data Types (The types of datasets)</li></ul></ol>
</td>

<td>Manage screen should appear. The default screen is the Manage Group tab.</td>
<td></td> <td></td>
</tr>

<tr> 
<td>
Select “New group”<br>
New Group text box consist of:<br>
<ul type="none"> <li>ID (Userid)</li> 
<li>Name (Name of Group)</li> 
<li>Description (Type of Group)</li>
<li>AdminGroup checkbox</li>
<li>Enabled checkbox</li></ul> 

To add a New Group:

<ol type="a"><li>Select the green new group button.
<p>Create a GroupID</p>
<ul><li>Enter Name</li> 
<li>Description of new group</li> 
<li>AdminGroup</li> 
<li>Enabled</li></ul>
<li>Click the Submit button.</li></ol></td>

<td><ol type="a"> <li> New Group textbox appears.</li><br>
<li>The new group is saved; added group should appear in the group details column under "Manage Groups".</li></ol></td>
<td></td> 
<td></td>
 </tr>

<tr> 
<td>
<p>Add functions and data types to groups</p>

<p>Functions and Data Types columns are both drop down boxes.</p>
 
<p>Functions column consist of the application functionality (i.e. Quick Search, Advanced Search).</p>

<p>Data Types column consist of datasets within the application (i.e. Twitter, Weather).</p>

<p>To add function/s and/or data types you will need to know the group you want to add a function and/or datatypes towards.</p>

<ol type="a"><li>Scroll to either the functions or data types column.</li>

<li>Click on the dropdown arrow in either the functions or data types column.</li>
<li>Select a function and/or data type/s applicable to the group. <i><b><small>(Note: In order to add a group you must have admin rights.)</i></b></small></li>
</ol></td>

<td>
<ol type="a">
<li>Scroll makes either the function column or data types column visible.</li>

<li>Drop box appears with selection options. <i><b><small>(Note: A group can have more than one function or datatypes.)</i></b></small)</li>
<li>Check mark will appear next to the function or datatypes.</li>
</ol></td> 
<td></td> <td></td>
</tr>

<tr> 
<td>
<p>Update an Existing Group</p>
<p>To the left of the Group Details column there is an edit function.</p>
<ol type="a"><li>Click on the small square icon.</li>
<li>To create any updates to a group:</li></ol>
<ul type="none"><li>Group ID</li>
<li> Update Name </li>
<li>Update Description</li>
<li> Remove or add Admin Group</li>
<li>Remove or add Enabled function</li></ul>
<ol type="a" start="3"><li>Click the Submit button.</li></ol></td>

<td><ol type="a"><li>The Update Item text box appears.</li>
<li>The updated information should replace the old data.</li></ol>

<ul type="none"><li>The ID should not be editable.</li>
<li>The Name and Description can be updated.</li></ul>

<ol type="a" start="3"><li>The changes should appear in the group details columns after the updates are submitted.</li></ol>
</td>
<td></td> <td></td>
</tr>

<tr> 
<td>
<p>Delete a Group</p> 
<ol type="a"><li>Click on the circle with the (x) icon on the left of the Group Details column.</li></ol>
<ul type="none"><li>Click cancel</li>
<li>Click OK</li></ul></td>

<td><ol type="a"> <li>The Manage Groups textbox will appear with a question “ Are you sure you want to delete this group?" </li></ol>
<ul type="none"><li><p>If click cancel, the Group will remain within the list.</li><li>Click OK, the Group will be removed from the list.</li></ul></p></td>
<td></td> <td></td>
</tr>
</table>
</html>  
<br> 
<a href="#top">Back to top</a>                           