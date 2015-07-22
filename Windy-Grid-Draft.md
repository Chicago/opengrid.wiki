<p align="center">WindyGrid 2.0</p>
<p align="center">Functional Design</p>
<p align="center">Version 1.2</p>
<p align="center"><i>Submitted for Review and Approval To</i></p>
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/image1.png"> </div>
<p align="center">Department of Innovation & Technology</p>
<p align="center"><i>Submitted By</i></p> 
<div align="center"><img src="https://github.com/Chicago/opengrid/blob/master/docs/media/eki.gif"> </div>
<p align="center">Electronic Knowledge Interchange</p>
<p align="center">May, 2015</p>

# Table of Contents

* [Revision History](#revision-history)
    * [Acceptance](#acceptance)
* [Background and Overview](#background-and-overview)
    * [Document Purpose](#document-purpose)
* [System Access](#system-access)
    * [User Roles](#user-roles)
    * [Login/Logout](#login/logout)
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
    * [Tile Maps](#tile-maps)
    * [VidSys Camera](#vidsys-camera)
* [Administration](#administration)
    * [User Administration](#user-administration)
    * [Group Administration](#group-administration)
    * [Data Administration](#data-administration)
* [System Help](#system-help)


## **Revision History**

|**Revision**|**Date**  |**Author** | **Notes**  
|------------|----------|-----------|--------------------
|1.0         |05/11/2015| EKI       |Initial Version 
|1.1         |05/15/2015| EKI       |Updated based on feedback from review 
|            |          |           |Updated 2.1. User Roles with 
|            |          |           |Added new quick search commands granular privileges 
|            |          |           |Updated screenshots                                     
|1.2         |06/04/2015| EKI       |Updated based on feedback from review 
|            |          |           |Updated screenshots as needed 


**Acceptance**
---------------------------------------------------------------------------------
The signatures below indicate that the **City of Chicago** concurs with
the functional design described in this document prepared by Electronic
Knowledge Interchange.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Department of Innovation & Technology Date

## Background and Overview

The City of Chicago’s Department of Innovation & Technology (DoIT)
developed WindyGrid, an enterprise geographic information system, to
support situational awareness and incident monitoring and response. In
lieu of reviewing numerous and disparate reports, WindyGrid gives key
personnel access to 911 and 311 service calls, asset locations, building
information, tweets and other critical information all in one place.

Data from City source systems are regularly fed into WindyGrid’s
database layer, MongoDB, which is a NoSQL database optimized to handle
big spatially-enabled data. From the application layer, users may then
query data by type, time and distance from a point or within a boundary,
and retrieve real-time or historical data. Queries and data flow through
a web service to ensure that data is secure and that only authorized
users are accessing the information.

To further support situational monitoring, events entered into the
Office of Emergency Management & Communications’ WebEOC application and
camera feeds may also be accessed via WindyGrid. To identify potential
trends across the city, WindyGrid calculates expected call volume by
type for 911 and 311 service calls and identifies types with significant
variance between expected and actual values. Using these analytics
tools, City personnel can make quicker, smarter decisions and better
allocate resources.

This project (Windy Grid 2.0) will modernize the user interface, moving
it from a not well-supported and aging technology, Flash, to a
HTML/JavaScript interface. The same functionality currently available
through the Flash interface will be replicated in the modernized version
and will support use on mobile devices and terminals in public safety
vehicles. The updated user interface should be clean, intuitive, and
again, translate well to mobile devices.

### Document Purpose

This document provides the detailed Functional Design for the
**WindyGrid 2.0 application**. This requirements document is one of the
deliverables in the Design Phase of the project and is the basis for
application low-level design.

## System Access

The system, like the existing WindyGrid version, will allow access to
authorized users from both the City Network and Public Safety Network.
City staff will login to the system using the same username and password
they use to access their email while the Police staff will use their
Oracle ID and password (the same username and password they use to
access the CLEAR application).

### User Roles

##### Functional Requirements Ref: 2.1

The 5 roles below will be used to restrict user access to certain
functions as shown in the table below.

|**Role Name**|**Privileges**|  |  |  |  | | | | |  |  |
|---------------|---------------|----------|-------|---------|-------|------|-------|-------|-------|-----|----|
||Add/Remove Users to AD Group|View Real-time Data|View Non/Near-Real-time Data|Subscribe to Group|Add Group|Modify Group|Add/Remove Group Owner|Modify User Email|Manage Email Alerts|Manage Pending Group Members|Add/Remove Group Member
|Administrator  |√|√|√|√|√|√|√|√|√|√|√|
| Group Owner || | | √|||||√|√|√|
|Full-access - Real-time (a.k.a. Level 1 Real-time)|||√|√|
| Full-access – Reporting (a.k.a. Level 1 - Reporting)|||√|√|

This is the same way WindyGrid’s user roles are structured today.
Existing Windy Grid groups on the City’s Active Directory and Oracle
LDAP (used for authenticating police staff) will be leveraged.

### Login/Logout

##### Functional Requirements Ref: 2.2.1-2.2.4, 2.2.6

When the application is initially opened on the browser and no active
WindyGrid 2.0 session exists, a login window will be displayed. See
Figure 1 below.


<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image3.png)</center>

<p align="center">**Figure 1. WindyGrid 2.0 Login Page**</p>

*Figure X. Mobile: WindyGrid 2.0 Login Page (Mobile versions of the
screens will be provided later)*

The Login button will be disabled until both User Name and Password have
been entered. When the Login button is clicked, the user credentials
will be validated by the system.

If the login failed, an error message will be displayed saying “The
login failed due to invalid username/password or you do not have
permissions to access the system.” The system will allow the user to
enter the user name or password again. (Figure 2)

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image4.png)</center>

<p align="center">**Figure 2. Login Error Message**</p>

If the login is successful, the main application page is displayed. See
Section 4.1 for more details.

### Session Timeout

##### Functional Requirements Ref: 2.2.5

When there has been no server activity on WindyGrid application after 15
minutes, the user will be logged out automatically and a message similar
to the one on Figure 3 below will be displayed.

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image5.png)</center>

<p align="center">**Figure 3. Message when Session Expires**</p>

## Application Home/Landing Page

### Page Layout
##### Functional Requirements Ref: 2.3.1-2.3.2

> The main application page is shown below.

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image33.png) </center>)

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image7.png)</center>

<p align="center">**Figure 4. WindyGrid 2.0 Landing Page**</p>

|**Page Element #**|**Element Name/Description**|
|---------------------|-----------------------------|
| 1 | Quick Search box; clicking on the quick hint icon will display a “cheat sheet” with all the available commands and syntax
| 2 | Command bar; “Clear Data” will clear the map (enabled only if there is data on the map/table) and table view; “Advanced Search” will bring up the search panel; “Tile Maps” will display list of available tile maps and options and “Manage”, the administration screens. The Manage button is only visible to administrators and group managers.
| 3 | User panel, displaying the name of the currently logged in user, system data/time (not based on workstation date/time, source TBD) and Help link.
| 4 | Zoom-in/out controls ![](https://github.com/Chicago/opengrid/blob/master/docs/media/image34.png); Reset zoom ![](https://github.com/Chicago/opengrid/blob/master/docs/media/image35.png); Geo-location control ![](https://github.com/Chicago/opengrid/blob/master/docs/media/image36.png)
| 5 |Measurement tools
| 6 | Zoom box control ![](https://github.com/Chicago/opengrid/blob/master/docs/media/image37.png); Full-screen control ![](https://github.com/Chicago/opengrid/blob/master/docs/media/image38.png)
| 7 | Layer control ![](https://github.com/Chicago/opengrid/blob/master/docs/media/image39.png); this will let the user switch between Street View and Aerial View and display list of available layers
| 8 | Main map display
| 9 | Expandable table view panel
| 10 | Map attribution; this will display a link for any copyright information, terms of use, etc.

*Figure X. Mobile: WindyGrid 2.0 Main Page (to be supplied later)*

### Map
    
#### Base Map

>##### Functional Requirements Ref: 2.8.1.1-2.8.1.2

> The default map view will display the street base layer. Using the map
> layer control, an aerial view can be instead selected. See figure
> below.

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image8.png)</center>

<p align="center">**Figure 5. Selecting Aerial View from the Layer Control**</p>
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

The initial map zoom level should display the entire City of Chicago.
Using the Map Navigation Controls, the user should be able to zoom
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

> By Clicking on the Measure button on the command bar, measurement
> tools can be turned on to enable measurement of the following:

-   Distance between points

-   Distance around a point

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image9.png)</center>

<p align="center">**Figure 6. Measuring an Area Using Polygon Tool**</p>

## **Queries**
  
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
        <td>CMAT</td> <TD>Shows location of the CMAT asset; If asset id is omitted, current locations of all CMAT assets are displayed</TD> <TD>cmat &lt;asset ID&gt;</TD> <TD>cmat s10121</TD> <TD><ul><li>Direction</li> <li>ID</li> <li>Type</li> <li>Date</li> <li>Speed</li> <li>GPS Status</li> <li>GPS Fix</li></ul></TD>
    </tr>
	
	<tr>
        <td>CMAT Asset Type</td> <TD>Displays locations of CMAT assets with type specified</TD> <TD>cmat &lt;asset type name&gt;</TD> <TD>cmat suv</TD> <TD>See CMAT above</TD>
    </tr>
	
	<tr>
        <td>Buses</td> <TD>Shows current location of bus with ID entered; If bus id is omitted, current locations of all CTA buses are displayed</TD> <TD>bus &lt;bus number&gt;</TD> <TD>bus 6642</TD> <TD><ul><li>Direction</li> <li>Bus ID</li> <li>Route</li> <li>Speed</li> <li>Date</li></ul></TD>
    </tr>
	
	<tr>
        <td>Bus Route</td> <TD>Shows all buses for the specified bus route</TD> <TD>route &lt;bus route number&gt;</TD> <TD>route 85</TD>	<TD>See Buses above</TD>
    </tr>
	
	<tr>
        <td>Tweets</td> <TD>Displays recent tweets matching keyword, if provided. Keyword can be a bareword or a double-quoted set of words.</TD> <TD>tweet &lt;keyword&gt;</TD> <TD>tweet</TD> <TD><ul><li>Date</li> <li>Screen Name</li> <li>Text</li> <li>City</li></ul></TD>
    </tr>
	
	<tr>
        <td>Weather</td> <TD>Displays a point in the middle of the map showing weather information for the zip code</TD> <TD>weather&lt;zip code&gt;</TD> <TD>weather 60601</TD> <TD><ul><li>Temperature in (Fahrenheit)</li>  <li>Wind</li> <li>Conditions</li> <li>Humidity</li> <li>Forecast</li></ul></TD>
    </tr>
	
	<tr>
        <td>311</td> <TD>Displays 311 calls for the last hour</TD> <TD>311</TD> <TD>311</TD> <TD><ul><li>Creation Date/time</li> <li>Status</li> <li>Call Type (code)</li> <li>Call Description</li> <li>Address</li> <li> Ward</li></ul></TD>
    </tr>
	
	<tr>
        <td>911</td> <TD>Displays 911 calls (both Fire and Police) for the last hour</TD> <TD>911</TD> <TD>911</TD> <TD><ul><li>Creation Date/time</li> <li>Call Type</li> <li>Address</li> <li>Beat #</li> <li>District #</li></ul></TD>
    </tr>
	
	
	<tr>
        <td>Crimes</td> <TD>Display crime incidents for the previous day</TD> <TD>Crimes</TD> <TD>Crimes</TD> <TD><ul><li>Address</li> <li>Incident Date</li> <li>Primary</li> <li>Description</li> <li>Current IUCR</li> <li>Current IUCR Date</li> <li>Status</li> <li>Beat</li></ul></TD>
    </tr>
	
	<tr>
        <td>Fire Mobile Assets</td> <TD>Displays all fire mobile assets from CMAT by type; If asset type is omitted, all fire mobile assets from CMAT are displayed</TD> <TD>fire &lt;asset type&gt;</TD> <TD>fire &lt;asset type&gt;</TD> <TD><ul><li>Direction</li> <li>ID</li> <li>Type</li> <li>Date</li> <li>Unit</li> <li>Workstation Name</li> <li>Speed</li></ul></TD>
    </tr>
	
	<tr>
        <td>Business License</td> <TD>Displays business licenses; display last N most recent business licenses; if N is omitted, all business license for the last week is displayed  (Note: if new type of licenses are supported in the future, the type of license needs to be added as a qualifier e.g. “license business 10”</TD> <TD>license &lt;N&gt;</TD> <TD>license 10</TD> <TD><ul><li>Legal Name</li> <li>Doing Business As</li> <li>Address</li><li>Description</li> <li>Status</li> <li>Issued Date</li> <li>Expiration Date</li></ul></TD>
    </tr>
	
	<tr>
        <td>Permits</td> <TD>Displays recently issued Rights of Way Permits or Building Permits (for the last week) </TD> <TD>permit&lt; permit type&gt;</TD> <TD>permit row  permit building</TD> <TD><u><b>Building Permits</u></b> <ul><li>Permit Number</li> <li>Issued Date</li> <li>Address</li> <li>Permit Type</li></ul> <u><b>Row Permits</u></b> <p>In addition to above,</p><ul><li>Company</li> <li>Status Description</li> <li>Effective Date</li> <li>Expiration Date</li></ul></TD>
</tr>
</table>

The search results for the above type of search will appear as either
points on the map or as custom icons, when applicable (a bus icon for a
bus search, for example). Quick search results will also be displayed in
the grid section as rows of data. In general, any type of query whether
performed via Quick search or Advanced Search will display on both the
map and the grid. In some cases, there will only be one row of data on
the grid (weather or bus ID search, for example). Quick search results
can be cleared/reset by clicking on the Clear Data button from the
command bar. This action will also stop all data auto-refresh
activities, if any, happening in the background. See Figure 7 below.

Quick searches for the following datasets will be automatically
refreshed every set interval depending on the type of data:

-   Tweets (30 seconds)

-   911 service calls (30 seconds)

-   311 service calls (15 minutes)

Clearing Quick Search Results

Quick Search results can be cleared/reset by clicking on the Clear Data
button from the command bar. This action will also stop all data
auto-refresh activities, if any, happening in the background.


<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image10.png)</center>


<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image11.png)</center>

<p align="center"> **Figure 7. Quick Search on Tweets**</p>

Popups of tweets will have a link that, when clicked, will open in new
browser window so users can see tweeted content, such as articles or
photos of a location.

### Advanced Search

##### Functional Requirements Ref: 2.4, 2.10, 2.11-2.12 excluding 2.12.4

The user must be able to select one or more data sets to include in the
search. He/she must also be able to enter a combination of common
criteria such as date range and filters specific to the dataset: Service
Request Number for 311 data, for example.

To further filter the search results, a geo-spatial filter can be
specified by drawing a polygon or selecting one of the pre-defined
boundaries listed below and selecting one or more values from the list
of valid values:

-   Citywide

-   Census Block

-   Census Tract

-   CDOT Asphalt District

-   CDOT Electric District

-   Community Area

-   CPS Safe Passage

-   Fire Battalion

-   Fire District

-   Police Beat

-   Police District

-   Special Service Area

-   TIF District

-   Ward (2003)

-   Ward (2015)

-   ZIP Code

On the advanced search screen, the user must be able to specify if the
query will be auto-refreshed and by what interval in seconds (minimum of
20 seconds, maximum of 600 seconds or 10 minutes.).

The user must be able to customize the color, size and opacity of the
resulting points.

Finally, a query can be saved along with the selected options on how the
points are displayed and any customizations performed by the user to the
tabular view e.g. column sizes, column arrangement, etc.

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image12.png) </center>

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image13.png) </center>

<p align="center"> **Figure 8. Advanced Search Screen**</p>

When a query is submitted, the application will display a message when
the query execution times out (after X number of minutes
(application-wide setting). It will also display a message when the
search service returns no data.

### Saved Queries

##### Functional Requirements Ref: 2.13

After search criteria has been entered, the user will have the option to
save the query by clicking on the Save button. The user can type in a
preferred name for the query (a default name of “My Query
&lt;mm/dd/yyyy&gt;” will be used but can be replaced). The user will
also be given the option to save the query using an existing name
(effectively updating the definition of the old query) on the same
window. The Cancel button will cancel the save action.


<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image14.png)</center>

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image15.png)</center>

<p align="center"> **Figure 9. Saved Queries Screen**</p>

All previously saved queries are accessible from the Manage Saved
Queries tab on the main. When this option is selected, a list of the
user’s Saved Queries is displayed where he/she can submit/run, share or
delete the query. The name of the query is an active link that will open
on the “Build Query” tab when clicked. Queries shared with the user (or
groups that the user belongs to) are indicated by the Group icon and
cannot be edited, re-shared or deleted.

Running a saved query will invoke the query and used the user options
saved along with the search criteria. See also Section 4.3.2 on what
user options are saved.

Recently saved queries can also be opened from the Build query tab.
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

The user will be able to export the map (as displayed, including points,
currently selected layers and dynamic legend) as a PDF file by clicking
on Export button on the table view panel, and selecting PDF format
(Figure 11).

To playback data points over time, from the Advanced Search panel, go to
the Data Playback tab. From there the relevant dataset and filters can
be selected (similar to Build Query tab with restrictions imposed on
dataset selection). Playback will be limited to one day’s worth of data
and maximum of X data points per day. (Note that based on performance
tests, we will adjust restrictions on the maximum data points that can
be retrieved and displayed on the map during payback). When a Data
Playback is requested, playback navigation controls become visible. See
figure below.


<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image16.png)</center>

<p align="center"> **Figure 10. Map Showing Data Points and Playback Controls**</p>

|Playback Controls|                | 
|-----------------|----------------|
|1 – Date Time Display|This will display the date and time as the playback slider is moved (or whenever data is played back)|
|2 – Play Button/Time Slider|Play will "animate" the data over time within the day, while the Time Slider will let the user control the time manually.|

###### Tabular/Grid View

A tabular view will be displayed for each result set. The columns
displayed will vary by the type of dataset selected. The table columns
will be resizable, sortable and can be re-arranged to user’s liking. If
there are multiple datasets selected, the tab corresponding to the
selected dataset will use the same color as the data point color as
selected by the user. (This will help distinguish one dataset of from
another of the same type, in cases where more than 1 dataset of the same
type is included in the query.)

The user will be able to export the tabular data into a CSV or a
XLS/XLSX file by clicking on the Export button and selecting the
respective format.


<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image17.png)</center>

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image18.png)</center>

<p align="center">**Figure 11. Sample Tabular View of Data**</p>

###### Heat Map View

A heat map can be generated on-the-fly based on the data points
currently displayed on the map by clicking on the View Heat Map button.
The heat map will be based on the density of the data points.


<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image19.png)</center>

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image20.png)</center>

<p align="center">**Figure 12. Heat map View of Data**</p>

###### Graph/Chart View

A user must be able to generate a pie, line or bar graph showing the
data grouped using a column that the user has selected. The graph can be
exported as a PDF file.


<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image21.png)</center>

<p align="center">**Figure 13. 311 Graph Grouped by Status**</p>

###### Tile Map View

A choropleth map can be generated on-the-fly based on the data currently
displayed on the table by clicking on the View Tile Map button. The data
will be grouped by the selected predefined boundary from dropdown (as
listed on Section 3.3.2) and will be based on the density of the data
points. See Figure 11 above.

###### Clearing Advanced Search Results

Advanced Search results can be cleared/reset by clicking on the Clear
Data button from the command bar. This action will also stop all data
auto-refresh activities, if any, happening in the background.

### Tile Maps

##### Functional Requirements Ref: 2.14.2.4

Tile Maps will allow the user to visualize on the map high levels of
variance for 911 and 311 call volume analytics. To access available tile
views, from the command bar, click on the ‘Tile Maps’ button. This will
display the Tile Maps panel. See Figure 14 below.

From this screen, 911 or 311 can be selected from the Tile Map Type
dropdown. Selecting the view will populate available options. For 911
and 311, a Type dropdown is available for the user to specify the type
of calls. The user can pick the geographic boundary to view the data by
selecting an option from the View By field (currently only Census Tract
is available).

In addition, the user will have the ability to pick the color scheme for
the tile map. Clicking on the Submit button will generate the map.

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image22.png)</center>

<p align="center">**Figure 14. Tile Views Screen**</p>

### VidSys Camera

#### Functional Requirements Ref: 2.12.5

From the Layer control, the camera layer can be turned on. When turned
on, a dialog box appears asking for user credentials to login to the
VidSys application. Camera locations will show on the map as points.
Clicking on a certain point will display basic information about the
camera and a View Feed link that will allow them to access the video
feed from OEMC’s VidSys application.

## Administration

Administration screens can be accessed by clicking on the “Manage”
button on the application command bar. The “Manage” button will be made
visible only to Group Owners and Administrators.

A Group Owner will be able to perform the following tasks:

-   Manage email alerts

-   Manage pending group members – approve or deny subscription requests

-   Add/remove group members

In addition to the above tasks, an Administrator will be able to perform
the following tasks:

-   Add/Remove users to Active Directory group

-   Add a WindyGrid group

-   Modify an existing WindyGrid group

-   Add/remove group owner

-   Modify user email

   
### User Administration
   
##### Functional Requirements Ref: 2.16

On the application’s administration page, users with Administrator role
should be able to add and remove users from WindyGrid Active Directory
groups. From the Manage pane, when the Manage Users option is selected
from the menu, a user search screen is displayed where users can be
searched by typing in the user name (user ID) or given name (will
require both First and Last Name).

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image24.png)</center>

<p align="center">**Figure 15. Manager Users Screen**</p>

The results will be displayed on a list. From the list, the
administrator should be able to do one of the following operations:

a)  Add or remove the user to/from a WindyGrid Active Directory group
    (Security Group), if the user is a City user – only one group can be
    selected for a given user; the list of AD groups will be presented
    as radio buttons with “No Access” as one of the options.

b)  Update the user’ email address – if the user is from the Public
    Safety Network with Oracle credentials.

c)  Add the user to one or more WindyGrid groups (not AD group).

### Group Administration

##### Functional Requirements Ref: 2.18-2.19

The administrator must be able to create a WindyGrid group and manage a
group’s membership.

On the group administration screen, the administrator should also be
able to:

-   Add a new group

-   Update an existing group

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image25.png)</center>


<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image26.png)</center>

<p align="center">**Figure 16. Manage Groups Screen**</p>

-   Add one or more owners to a group

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image27.png)</center>

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image28.png)</center>

<p align="center">**Figure 17. Manage Group Owners Screen**</p>

-   View and approve/deny user requests to subscribe to a group

-   Update denial email response on-the-fly when denying user
    subscription requests individually or in bulk.

-   Create email alerts for the group

-   Designate a personal query as a group query

-   View all email alerts and enable/disable one or more alerts at a
    time (See Manage Alerts screen below)

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image29.png)</center>

<center>![](https://github.com/Chicago/opengrid/blob/master/docs/media/image30.png)</center>

<p align="center">**Figure 18. Manage Alerts Screen**</p>

## Data Administration

##### Functional Requirements Ref: 2.17

Note: this requirement, to be able to provide a user interface for
managing datasets, is mitigated by the new application architecture
where dataset configuration is all moved to the service side of the
system, making the process more streamlined and less error-prone.


## System Help

##### Functional Requirements Ref: 2.20

The System Help will cover the same list of topics as the current
WindyGrid application. Relevant screens will be refreshed from the
WindyGrid 2.0.