<div align="left"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/eki.gif"> </div>
<div align="right"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/combine13.jpg"> </div>
<br>
<H2 align="center"><B>OpenGrid 1.0</B></H2>
<H3 align="center">Functional Design</H3>
<H4 align="center">Version 1.2</H4>
<br>
<H5 align="center"><i>Submitted for Review and Approval To</i></H5>
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/image1.jpg"> </div>
<p align="center">Department of Innovation & Technology</p>
<p align="center"><i>Submitted By</i></p> 
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/eki.gif"> </div>
<p align="center">Electronic Knowledge Interchange</p>
<p align="center">May, 2015</p>
<br>
# Table of Contents

* [Revision History](#revision-history)
    * [Acceptance](#acceptance)
* [Background and Overview](#background-and-overview)
    * [Document Purpose](#document-purpose)
* [System Access](#system-access)
    * [User Roles](#user-roles)
    * [Login/Logout](#login-logout)
    * [Session Timeout](#session-timeout)
* [Application Home/Landing Page](#application-homelanding-page)
    * [Page Layout](#page-layout) 
        * [Map](#map)
        * [Base Map](#base-map)
        * [Layers](#layers)
        * [Map Navigation](#map-navigation)
        * [Measurement Tools](#measurement-tools)
* [Queries](#queries)
    * [Quick Search](#quick-search)
    * [Advanced Search](#advanced-search)
    * [Saved Queries](#saved-queries)
    * [Data Views](#data-views)
* [Administration](#administration)
    * [User Administration](#user-administration)
    * [Group Administration](#group-administration)
* [System Help](#system-help)

## **Revision History**

|**Revision**|**Date**  |**Author** | **Notes**  
|------------|----------|-----------|--------------------
|1.0         |07/28/2015| EKI       |Initial Version 

**Acceptance**
---------------------------------------------------------------------------------
The signatures below indicate that the **City of Chicago** concurs with
the functional design described in this document prepared by Electronic
Knowledge Interchange.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Department of Innovation & Technology Date

## Background and Overview
<p>OpenGrid is an enterprise geographical information system. Developed to support situational awareness, incident monitoring and responses, historical data retrieval, and real-time advanced analytics. OpenGrid utilizes MongoDB, a NoSQL database optimized to handle big spatially-enabled data. From the application layer, users may query data by type, time and distance from a point or within a boundary, while retrieving real-time or historical data. Queries and data flow through a web service to ensure data security. </p>

<p>OpenGrid (1.0) has a HTML/JavaScript interface modernized to support usage on mobile devices and terminals in public safety vehicles. The user interface is clean, intuitive, and again, translates well to mobile devices.</p>


### Document Purpose

This document provides the detailed Functional Design for the
**OpenGrid 1.0 application**. This design document is one of the
deliverables in the Design Phase of the project and is the basis for
application low-level design.

## System Access

OpenGrid has to be customized to an end user security systems in order to gain access.

### User Roles

##### Functional Requirements Ref: 2.1

The 5 roles below will be used to restrict user access to certain
functions as shown in the table below. This is the same way WindyGrid’s user roles are structured today.

|**Role Name**|**Privileges**|  |  |  |  | | | | |  |  |
|---------------|---------------|----------|-------|---------|-------|------|-------|-------|-------|-----|----|
||Add/Remove Users to AD Group|View Real-time Data|View Non/Near-Real-time Data|Subscribe to Group|Add Group|Modify Group|Add/Remove Group Owner|Modify User Email|Manage Email Alerts|Manage Pending Group Members|Add/Remove Group Member
|Administrator  |√|√|√|√|√|√|√|√|√|√|√|
| Group Owner || | | √|||||√|√|√|
|Full-access - Real-time (a.k.a. Level 1 Real-time)|||√|√|
| Full-access – Reporting (a.k.a. Level 1 - Reporting)|||√|√|

### Login/Logout

##### Functional Requirements Ref: 2.2.1-2.2.4, 2.2.6

When the application is initially opened on the browser and no active
OpenGrid 1.0 session exists, a login window will be displayed. See
Figure 1 below.

<div align="center">
<img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image50.jpg"></div>
<div align="center">Figure 1. OpenGrid 1.0 Login Page</div>
<br>

<p>The Login button will be disabled until both User Name and Password have
been entered.<br> When the Login button is clicked, the user credentials
will be validated by the system.</p>

<p>If the login failed, an error message will be displayed saying “The
login failed due to invalid username/password or you do not have
permissions to access the system.” The system will allow the user to
enter the user name or password again. (Figure 2)</p>

<div align="center"><img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image96.jpg"></div><br>
<div align="center">Figure 2. Login Error Message</div>
<br> <br> If the login is successful, the main application page is displayed. See Section 4.1 for more details.

### Session Timeout

##### Functional Requirements Ref: 2.2.5

<p>When there has been no server activity on OpenGrid application after 15
minutes, the user will be logged out automatically and a message similar
to the one on Figure 3 below will be displayed.</p>

<div align="center">
<img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image52.jpg"></div>
<div align="center">Figure 3. Message when Session Expires</div>

## Application Home/Landing Page

### Page Layout
##### Functional Requirements Ref: 2.3.1-2.3.2

> The main application page is shown below.

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image53a.jpg) </center>
<p align="center"><b>Figure 4. OpenGrid 1.0 Landing Page</b></p>
<br><br>
<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/mobile4.jpg) </center>
<p align="center"><b>Figure 4A. Mobile OpenGrid 1.0 Main Page</b></p>
<br>
<table>
<tr>
<th>Page Element #</th>
<th>Element Name/Description</th>
</tr>

<tr>
<td>
<ol>
<li> 
</td>	
<td>
<p>Quick Search box; clicking on the quick hint icon will display a “cheat sheet” with all the available commands and syntax.</p>
</td>
</tr>

<tr>
<td>
<ol start="2">
<li> 
</td>	
<td>
<p>Command bar; “Clear Data” will clear the map (enabled only if there is data on the map/table) and table view; “Advanced Search” will bring up the search panel and “Manage”, the administration screens. The Manage button is only visible to administrators and group managers.</p>
</td>
</tr>

<tr>
<td>
<ol start="3">
<li> 
</td>	
<td>
<p>User panel, displaying the name of the currently logged in user with a dropdown arrow to the right of the username for logging out.</p>
</td>
</tr>

<tr>
<td>
<ol start="4">
<li> 
</td>	
<td>
Zoom-in/out controls <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image34.jpg">
</td>
</tr>

<tr>
<td>
<ol start="5">
<li> 
</td>	
<td>
Reset Map View and Area Zoom <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/rest.jpg">
</td>
</tr>

<tr>
<td>
<ol start="6">
<li> 
</td>	
<td>
Zoom specification Control <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image37.jpg"> <br> Full-Screen control <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image38.jpg"> <br>Geo-location control <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image36.jpg">.</p>
</td>
</tr>

<tr>
<td>
<ol start="7">
<li> 
</td>	
<td>
Layer control <img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image39.jpg"> will allow users to switch between:<br> Street View <br> Aerial View <br>And display list of available layers.
</td>
</tr>

<tr>
<td>
<ol start="8">
<li> 
</td>	
<td>
<p>Measurement Tools</p>
</td>
</tr>

<tr>
<td>
<ol start="9">
<li> 
</td>	
<td>
<p> Expandable table view panel</p>
</td>
</tr>

<tr>
<td>
<ol start="10">
<li> 
</td>	
<td>
<p>Map attribution; this will display a link for any copyright information, terms of use, etc.</p>
</td>
</tr>

<tr>
<td>
<ol start="11">
<li> 
</td>	
<td>
<p>Main map display</p>
</td>
</tr>
</table>

### Map
    
#### Base Map

>##### Functional Requirements Ref: 2.8.1.1-2.8.1.2

> The default map view will display the street basemap layer. Using the map
> layer controls, an aerial view can be selected as well. See figure
> below.

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image54.jpg)</center>

<p align="center"><b>Figure 5. Selecting Aerial View from the Layer Control</b></p>
#### Layers

##### Functional Requirements Ref: 2.8.1.3-2.8.1.5

In addition to the aerial view, the list of layers will be made
available via the Layer Control. The list will be built dynamically
based on what is available from the Map Service. Figure 5 above shows
the list of available layers as part of the Layer Control.

A dynamic legend will be displayed to indicate what the objects and
icons on the map represent, whenever one or more layers are selected. A
sample dynamic legend can also be seen in Figure 5 above.

#### Map Navigation

##### Functional Requirements Ref: 2.9

The initial map zoom level is configurable (OpenGrid has been configured to display the entire City Of Chicago by default.). Using the Map Navigation Controls, the user should be able to zoom
in/out, pan in any direction and reset the zoom level to default. Once
the map zoom has been customized by the user, it will not reset to the
default zoom until the user logs out and logs back in or the Reset Zoom
icon is clicked.

The user should also be able to zoom in on a specific rectangular area
by using the Zoom-In navigation tool. The Current Location tool can be
used to zoom where the user is currently located by using the Location
Services on the mobile device or laptop/workstation, if available and
with the user’s permission.

#### Measurement Tools

>##### Functional Requirements Ref: 2.15

> By Clicking on the Measurement Icon, measurement
> tools can be turned on to enable measurement of the following:

-   Distance between points

-   Distance around a point

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image55.jpg)</center>

<p align="center"><b>Figure 6. Measuring an Area Using Polygon Tool</b></p>

## Queries
  
### Quick Search

##### Functional Requirements Ref: 2.12.4, 2.4.1

> A Quick Search box can be used to perform common searches that will
> support the following commands/inputs:

<table>
    <col style="width:15%">
    <col style="width:30%">
    <col style="width:5%">
    <col style="width:5%">
    <col style="width:45%">
    <thead>   
   <tr>
        <th>Query Type</th>
        <th>Description</th>
        <th>Command Syntax</th>
	<th>Sample</th>
	<th>Display Columns on Search Result</th>
    </tr>
    <tr>
        <td width="10%">Address</td> <TD width="30%">Finds the specified address using the Map/GIS Service</TD>	<TD>&lt;number&gt;&lt;direction&gt;&lt;streetname&gt;</TD> <TD>50 W. Washington</TD> <TD>N/A; simply displayed as marker on the map</TD>     
    </tr>

	<tr>
        <td>Latitude and Longitude</td>	<TD>Displays a marker to show location of latitude and longitude entered</TD> <TD>&lt;latitude&gt;, &lt;longitude&gt;</TD> <TD>41.8270, -87.6423</TD> <TD>N/A; simply displayed as marker on the map</TD>       
    </tr>
	
	<tr>
        <td>Place Name</td> <TD>Shows location of the place specified</TD> <TD>&lt;name of place&gt;</TD> <TD>Daley Center</TD> <TD>N/A; simply displayed as marker on the map</TD>
    </tr>
	<tr>
        <td>Tweets</td> <TD>Displays recent tweets matching keyword, if provided. Keyword can be a bareword or a double-quoted set of words.</TD> <TD>tweet &lt;keyword&gt;</TD> <TD>tweet</TD> <TD><ul><li>Date</li> <li>Screen Name</li> <li>Text</li> <li>City</li></ul></TD>
    </tr>
	
	<tr>
        <td>Weather</td> <TD>Displays a point in the middle of the map showing weather information for the zip code</TD> <TD>weather &lt;zip code&gt;</TD> <TD>weather 60601</TD> <TD><ul><li>Temperature in (Fahrenheit)</li>  <li>Wind</li> <li>Conditions</li> <li>Humidity</li> <li>Forecast</li></ul></TD>
    </tr>
</table>

The search results for the above type of search will appear as either
points on the map or as custom icons, when applicable (a bus icon for a
bus search, for example). Quick search results will also be displayed in
the grid section as rows of data. In general, any type of query whether
performed via Quick search or Advanced Search will display on both the
map and the grid. <br><br>In some cases, there will only be one row of data on
the grid (weather or bus ID search, for example). Quick search results
can be cleared/reset by clicking on the Clear Data button from the
command bar. This action will also stop all data auto-refresh
activities, if any, happening in the background. See Figure 7 below.

Quick searches for the following datasets will be automatically
refreshed every set interval depending on the type of data:

-   Tweets (30 seconds)

Clearing Quick Search Results

Quick Search results can be cleared/reset by clicking on the Clear Data
button from the command bar. This action will also stop all data
auto-refresh activities, if any, happening in the background.

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image56.jpg)</center>
<p align="center"><b>Figure 7. Quick Search on Tweets</b></p>

Popups of tweets will have a link that, when clicked, will open in new
browser window so users can see tweeted content, such as articles or
photos of a location.

### Advanced Search

##### Functional Requirements Ref: 2.4, 2.10, 2.11-2.12 excluding 2.12.4
<p>Advanced Search is used to narrow searches by applying a series of different filters. A user has the ability to enter a combination of search criteria such as selecting and/or creating one or more datasets, adding rule/s or group/s to a dataset.</p>
<p>The user has the ability to customize the color, size and opacity of the resulting points.</p>

<p>To further filter the search results, a geo-spatial filter can be specified by drawing a polygon or selecting one of the pre-defined boundaries by utilizing the “Additional/Geo-spatial Filters feature (see images below). </p>

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/combine2.jpg) </center>
<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/combine3.jpg)</center>
<p align="center"><b>Datasets and Geo Spatial Features in Advanced Search Screen</b></p>

<p>On the advanced search screen, the user must be able to specify if the query will be auto-refreshed and by what interval in seconds (minimum of 20 seconds, maximum of 600 seconds or 10 minutes.).</p>
<p>When a query is submitted, the application will display a message when the query execution times out. It will also display a message when the search service returns no data.</p>

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/combine4.jpg) </center>

<p align="center"><b>Figure 8. Advanced Search Screen</b></p>

<p>Sometimes we find that users want to differentiate the data point colors within a dataset. Using food establishments as an example, a user can search for restaurants and food trucks in Chicago, each datatype is listed under the single dataset, Business Licenses. A user may want to represent each type on a map as two different colors. </p>

<p>What should a user do since there is a one color limitation per  Add a Dataset setup?</p>

<p>Simple, just add the Business Licenses dataset twice and set one with the filter License_description = “Retail Food Establishment” and the other License_description =“Mobile Food License”, and assign each of them a different color. </p>

<p>In the example below, it shows how the search was applied and how each data type are represented on the grid... Retail Food Establishments are red and Mobile Food Licenses are blue. </p>

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/BLexample.jpg)</center>

### Saved Queries

##### Functional Requirements Ref: 2.13

After search criteria has been entered, the user will have the option to
save the query by clicking on the Save button. The user can type in a
preferred name for the query (a default name of “My Query
&lt;mm/dd/yyyy&gt;” will be used but can be replaced). The user will
also be given the option to save the query using an existing name
(effectively updating the definition of the old query) on the same
window. The Cancel button will cancel the save action.

<div align="center">
<img src="https://github.com/Chicago/opengrid/blob/master/docs/media/combine9.jpg"></div>

<p align="center"> <b>Figure 9. Saved Queries Screen</b></p>

All previously saved queries are accessible from the Manage
Queries tab on the main. When this option is selected, a list of the
user’s Saved Queries is displayed where users can submit/run, share or
delete the query. The name of the query is an active link that will open
on the “Build Query” tab when clicked. Queries shared with the user (or
groups that the user belongs to) are indicated by the Group icon and
cannot be edited, re-shared or deleted.
<br>
<br>
Running a saved query will invoke the query and used the user options
saved along with the search criteria. See also Section 4.3.2 on what
user options are saved.
<br>
<br>
Recently saved queries can also be opened from the Manage Queries link located within the Advanced Search Panel.
Selecting a specific query from the Load Saved Query dropdown will load
the saved query. At this point the user can choose to submit the query
as-is or update the query definition to add more datasets or change the
query filter and save it as a query under a different name.

### Data Views

##### Functional Requirements Ref: 2.14

Query results will be limited to X rows (application-wide configuration,
to be determined based on performance testing) per data type. If there
are results more than X rows, a message is displayed asking the user to
refine the search criteria.

###### Map View

For any spatially relevant dataset, the resulting data points will be
displayed as dot/circles on the map, with the user-specified size, color
and opacity. Details on the data point will be displayed as the point is
clicked. Refer to figure below.
<br>
The user will be able to export the map (as displayed, including points,
currently selected layers and dynamic legend) as a PDF file by clicking
on Export button on the table view panel, and selecting PDF format
(Figure 11).

###### Tabular/Grid View

A tabular view will be displayed for each result set. The columns
displayed will vary by the type of dataset selected. The table columns
will be resizable, sortable and can be re-arranged to user’s liking. If
there are multiple datasets selected, the tab corresponding to the
selected dataset will use the same color as the data point color as
selected by the user. (This will help distinguish one dataset from
another of the same type, in cases where more than 1 dataset of the same
type is included in the query.)

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image59.jpg)</center>

The user will be able to export the tabular data into a CSV, Ms Excel or PDF 
file by clicking on the Export button and selecting the respective format.

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image60.jpg)</center>

<p align="center"><b>Figure 11. Sample Tabular View of Data</b></p>

###### Heat Map View

A heat map can be generated on-the-fly based on the data points
currently displayed on the map by clicking on the View Heat Map button.
The heat map will be based on the density of the data points.

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image64.jpg)</center>

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image65.jpg)</center>

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image66.jpg)</center>

<p align="center"><b>Figure 12. Heat map View of Data</b></p>

###### Graph/Chart View

A user must be able to generate a graph showing the data grouped using a column that the user has selected. The graph can be exported.

<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image67.jpg)</center>
<center>![](https://github.com/Chicago/opengrid/blob/dev/docs/media/image68.jpg)</center>

<p align="center"><b>Figure 13. 311 Graph Grouped by Status</b></p>

###### Tile Map View

A Tile Map can be generated on-the-fly based on the data currently
displayed in the table by clicking on the Tile Map button. The data
will be grouped by the selected predefined boundary from the dropdown (as
listed on Section 3.3.2) and will be based on the density of the data
points. See Figure 11 above.

###### Clearing Advanced Search Results

Advanced Search results can be cleared/reset by clicking on the Clear
Data tab from the command bar. This action will also stop all data
auto-refresh activities happening in the background.

## Administration

Administration screens can be accessed by clicking on the “Manage”
button on the application command bar. The “Manage” button will be made
visible only to Group Owners and Administrators.

A Group Owner will be able to perform the following tasks:

-   Add/remove group members
-   Add/Remove users to Active Directory group
-   Add a OpenGrid group
-   Modify an existing OpenGrid group
-   Add/remove group owner
   
### User Administration
   
##### Functional Requirements Ref: 2.16

<p>In the Manage tab, the user administrator should be able to do one of the following operations: </p>
- Add a new user
- Update an existing user
- Remove a user to/from an OpenGrid group (Security Group). 


<p>From the Manage panel, the Manage Users option is selected; displaying a list of all users and user information (User ID, First Name, Last Name and Groups).</p>

<div align="center"><img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image72.jpg"></div>
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image76.jpg"></div>

<p align="center"><b>Figure 15. Manager Users Screen<b></p>

### Group Administration

##### Functional Requirements Ref: 2.18-2.19

The administrator must be able to create a OpenGrid group and manage a group’s membership.

On the group administration screen, the administrator should also be
able to:

-   Add a new group
-   Update an existing group
-   Add one or more owners to a group

<div align="center"><img src="https://github.com/Chicago/opengrid/blob/dev/docs/media/image73.jpg"></div>


<p align="center"><b>Figure 16. Manage Groups Screen</b></p>

## System Help

##### Functional Requirements Ref: 2.20

The System Help will cover a list of topics as the current
OpenGrid application. Relevant screens will be refreshed from the
OpenGrid 1.0.
<br><br>

<a href="#top">Back to Top</a>
