
<center>WindyGrid 2.0</center> 

Functional Design 

Version 1.2

**Submitted for Review and Approval To** 

![COC](https://github.com/Chicago/opengrid/blob/master/docs/media/image1.png) 

Department of Innovation & Technology 

**Submitted By** 

![EKI](https://github.com/Chicago/opengrid/blob/master/docs/media/image2.png) 

Electronic Knowledge Interchange 

May, 2015 


**Table of Contents**
===========================

[Revision History 4](#_Toc419465231)

[Acceptance 5](#_Toc419465232)

[1. Background and Overview 6](#_Toc419465233)

[1.1 Document Purpose 6](#_Toc419465234)

[2. System Access 7](#system-access)

[2.1 User Roles 7](#_Toc419465236)

[2.2 Login/Logout 8](#_Toc419465237)

[2.3 Session Timeout 9](#session-timeout)

[3. Application Home/Landing Page 11](#application-homelanding-page)

[3.1 Page Layout 11](#page-layout)

3.2 Map 14

3.2.1 Base Map 14

3.2.2 Layers 15

3.2.3 Map Navigation 15

3.2.4 Measurement Tools 15

3.3 Queries 16

3.3.1 Quick Search 16

3.3.2 Advanced Search 21

3.3.3 Saved Queries 24

3.3.4 Data Views 27

3.4 VidSys Camera 32

4. Administration 33

4.1 User Administration 33

4.2 Group Administration 35

4.3 Data Administration 42

5. System Help 43

**This page intentionally left blank**

## **Revision History**
 -----------------------------------------------------------------------------------------------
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
-----------------------------------------------------------------------------------------------
The signatures below indicate that the **City of Chicago** concurs with
the functional design described in this document prepared by Electronic
Knowledge Interchange.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Department of Innovation & Technology Date

<span id="_Toc338278890" class="anchor"><span id="_Toc419465233" class="anchor"></span></span>1. Background and Overview
==================================================================================================================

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

## 1.1 Document Purpose

This document provides the detailed Functional Design for the
**WindyGrid 2.0 application**. This requirements document is one of the
deliverables in the Design Phase of the project and is the basis for
application low-level design.

# 2. System Access


The system, like the existing WindyGrid version, will allow access to
authorized users from both the City Network and Public Safety Network.
City staff will login to the system using the same username and password
they use to access their email while the Police staff will use their
Oracle ID and password (the same username and password they use to
access the CLEAR application).

## 2.1 User Roles

***Functional Requirements Ref: 2.1***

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

<span id="_Toc338278896" class="anchor"><span id="_Toc419465237" class="anchor"></span></span>2.2 Login/Logout
----------------------------------------------------------------------------------------------------------

***Functional Requirements Ref: 2.2.1-2.2.4, 2.2.6***

When the application is initially opened on the browser and no active
WindyGrid 2.0 session exists, a login window will be displayed. See
Figure 1 below.

![](https://github.com/Chicago/opengrid/blob/master/docs/media/image3.png)

<center>***Figure 1. WindyGrid 2.0 Login Page***</center>

*Figure X. Mobile: WindyGrid 2.0 Login Page (Mobile versions of the
screens will be provided later)*

The Login button will be disabled until both User Name and Password have
been entered. When the Login button is clicked, the user credentials
will be validated by the system.

If the login failed, an error message will be displayed saying “The
login failed due to invalid username/password or you do not have
permissions to access the system.” The system will allow the user to
enter the user name or password again. (Figure 2)


![](https://github.com/Chicago/opengrid/blob/master/docs/media/image4.png)

<center>***Figure 2. Login Error Message***</center>

If the login is successful, the main application page is displayed. See
Section 4.1 for more details.

2.3 Session Timeout
---------------

***Functional Requirements Ref: 2.2.5***

When there has been no server activity on WindyGrid application after 15
minutes, the user will be logged out automatically and a message similar
to the one on Figure 3 below will be displayed.

![](https://github.com/Chicago/opengrid/blob/master/docs/media/image5.png)

<center>***Figure 3. Message when Session Expires***</center>

## 3. Application Home/Landing Page

### 3.1  Page Layout
***Functional Requirements Ref: 2.3.1-2.3.2***

> The main application page is shown below.

![](https://github.com/Chicago/opengrid/blob/master/docs/media/image6.png)

![](https://github.com/Chicago/opengrid/blob/master/docs/media/image7.png)

<center>***Figure 4. WindyGrid 2.0 Landing Page***</center>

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

## 3.2 Map
#### 3.2.1 Base Map

>***Functional Requirements Ref: 2.8.1.1-2.8.1.2***

> The default map view will display the street base layer. Using the map
> layer control, an aerial view can be instead selected. See figure
> below.

![](media/image8.png)

<center>***Figure 5. Selecting Aerial View from the Layer Control***</center>

#### 3.2.2 Layers

***Functional Requirements Ref: 2.8.1.3-2.8.1.5***

In addition to the aerial view, the list of layers will be made
available via the Layer Control. The list will be built dynamically
based on what is available from the Map Service. Figure 5 above shows
the list of available layers as part of the Layer Control.

A dynamic legend will be displayed to indicate what the objects and
icons on the map represent, whenever one or more layers are selected. A
sample dynamic legend can also be seen in Figure 5 above.

#### 3.2.3 Map Navigation

***Functional Requirements Ref: 2.9***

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

#### 3.2.4 Measurement Tools

>***Functional Requirements Ref: 2.15***

> By Clicking on the Measure button on the command bar, measurement
> tools can be turned on to enable measurement of the following:

-   Distance between points

-   Distance around a point

<center>![](media/image9.png)</center>

<center>***Figure 6. Measuring an Area Using Polygon Tool***</center>

## **3.3 Queries**
  
### 3.3.1 Quick Search

***Functional Requirements Ref: 2.12.4, 2.4.1***

> A Quick Search box can be used to perform common searches that will
> support the following commands/inputs:

|**Query Type**|**Description**|**Command Syntax**|**Sample**| **Display Columns on Search Result**|
|--------------|---------------|------------------|----------|-------------------------------------|                                                                                                                                                                         
|Address |Finds the specified address using the Map/GIS Service|&lt;number&gt; &lt;direction&gt;&lt;streetname&gt;| 50 W. Washington|N/A; simply displayed as marker on the map|                                                                                                       
|Latitude and Longitude|Displays a marker to show location of latitude and longitude entered |                                    &lt;latitude&gt;, &lt;longitude&gt;|41.8270, -87.6423|N/A; simply displayed as marker on the map|
Place Name|Shows location of the place specified|                                                                                  &lt;name of place&gt;|Daley Center|N/A; simply displayed as marker on the map|
CMAT|Shows location of the CMAT asset; If asset id is omitted, current locations of all CMAT assets are displayed|                    cmat &lt;asset ID&gt;|- Direction -ID - Type - Date - Speed - GPS Status - GPS Fix|
CMAT Asset Type| Displays locations of CMAT assets with type specified|                                                          cmat &lt;asset type name&gt;|cmat suv|See CMAT above|
Buses|Shows current location of bus with ID entered; If bus id is omitted, current locations of all CTA buses are displayed|         bus &lt;bus number&gt;| bus 6642|  -   Direction  - Bus ID - Route  - Speed  - Date|
Bus Route|Shows all buses for the specified bus route|                                                                              route &lt;bus route number&gt;|route 85|See Buses above|
Tweets|Displays recent tweets matching keyword, if provided. keyword can be a bareword or a double-quoted set of words.|              tweet &lt;keyword&gt;|tweet| - Date - Screen Name - Text - City|
Weather|Displays a point in the middle of the map showing weather information for the zip code|weather &lt;zip code&gt;|weather 60601|-   Temperature in (Fahrenheit)  - Wind - Conditions - Humidity - Forecast|
311|Displays 311 calls for the last hour|311|311|-Creation Date/time - Status  - Call Type (code) -  Call Description -  Address -  Ward|
911|Displays 911 calls (both Fire and Police) for the last hour|                                                                   911|911|-  Creation Date/time  - Call Type  - Address  - Beat \#  - District \#|
crimes|Display crime incidents for the previous day| crimes|crimes|-   Address  - Incident Date  - Primary  - Description  - Current IUCR  - Current IUCR Date  - Status   - Beat|
Fire Mobile Assets|Displays all fire mobile assets from CMAT by type; If asset type is omitted, all fire mobile assets from CMAT are displayed|fire &lt;asset type&gt;|fire &lt;asset type&gt;|- Direction  - ID  - Type  - Date  - Unit  - Workstation Name  - Speed|
Business License| Displays business licenses; display last N most recent business licenses; if N is omitted, all business license for the last week is displayed  (Note: if new type of licenses are supported in the future, the type of license needs to be added as a qualifier e.g. “license business 10”|license &lt;N&gt;|license 10| -   Legal Name -   Doing Business As  -   Address  -   Description  -   Status  -   Issued Date -   Expiration Date| 
Permits|Displays recently issued Rights of Way Permits or Building Permits (for the last week)|permit &lt;permit type&gt;| permit row *Building Permits*  permit building|           -   Permit Number
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            -   Issued Date
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            -   Address
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            -   Permit Type
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            *RoW Permits*
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            In addition to above,
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            -   Company
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            -   Status Description
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            -   Effective Date
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            -   Expiration Date
                                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                            
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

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

![](media/image17.png)

***Figure 7. Quick Search on Tweets***

Popups of tweets will have a link that, when clicked, will open in new
browser window so users can see tweeted content, such as articles or
photos of a location.

### Advanced Search

***Functional Requirements Ref: 2.4, 2.10, 2.11-2.12 excluding 2.12.4***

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

![](media/image18.png)

***Figure 8. Advanced Search Screen***

When a query is submitted, the application will display a message when
the query execution times out (after X number of minutes
(application-wide setting). It will also display a message when the
search service returns no data.

### Saved Queries

***Functional Requirements Ref: 2.13***

After search criteria has been entered, the user will have the option to
save the query by clicking on the Save button. The user can type in a
preferred name for the query (a default name of “My Query
&lt;mm/dd/yyyy&gt;” will be used but can be replaced). The user will
also be given the option to save the query using an existing name
(effectively updating the definition of the old query) on the same
window. The Cancel button will cancel the save action.

![](media/image21.png)

***Figure 9. Saved Queries Screen***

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

***Functional Requirements Ref: 2.14***

Query results will be limited to X rows (application-wide configuration,
to be determined based on performance testing) per data type. If there
are results more than X rows, a message is displayed asking the user to
refine the search criteria.

-   Map View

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

![](media/image22.png)

***Figure 10. Map Showing Data Points and Playback Controls***

  Playback Controls
  ----------------------------- ---------------------------------------------------------------------------------------------------------------------------
  1 – Date Time Display
  2 – Play Button/Time Slider

-   Tabular/Grid View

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

![](media/image24.png)\
***Figure 11. Sample Tabular View of Data***

-   Heat Map View

A heat map can be generated on-the-fly based on the data points
currently displayed on the map by clicking on the View Heat Map button.
The heat map will be based on the density of the data points.

![](media/image26.png)

***Figure 12. Heat map View of Data***

-   Graph/Chart View

A user must be able to generate a pie, line or bar graph showing the
data grouped using a column that the user has selected. The graph can be
exported as a PDF file.

![](media/image27.png)

***Figure 13. 311 Graph Grouped by Status***

-   Tile Map View

A choropleth map can be generated on-the-fly based on the data currently
displayed on the table by clicking on the View Tile Map button. The data
will be grouped by the selected predefined boundary from dropdown (as
listed on Section 3.3.2) and will be based on the density of the data
points. See Figure 11 above.

-   Clearing Advanced Search Results

Advanced Search results can be cleared/reset by clicking on the Clear
Data button from the command bar. This action will also stop all data
auto-refresh activities, if any, happening in the background.

Tile Maps
---------

***Functional Requirements Ref: 2.14.2.4***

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

![](media/image28.png)

***Figure 14. Tile Views Screen***

VidSys Camera
-------------

***Functional Requirements Ref: 2.12.5***

From the Layer control, the camera layer can be turned on. When turned
on, a dialog box appears asking for user credentials to login to the
VidSys application. Camera locations will show on the map as points.
Clicking on a certain point will display basic information about the
camera and a View Feed link that will allow them to access the video
feed from OEMC’s VidSys application.

Administration
==============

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

    1.  User Administration
        -------------------

***Functional Requirements Ref: 2.16***

On the application’s administration page, users with Administrator role
should be able to add and remove users from WindyGrid Active Directory
groups. From the Manage pane, when the Manage Users option is selected
from the menu, a user search screen is displayed where users can be
searched by typing in the user name (user ID) or given name (will
require both First and Last Name).

![](media/image30.png)

***Figure 15. Manager Users Screen***

The results will be displayed on a list. From the list, the
administrator should be able to do one of the following operations:

a)  Add or remove the user to/from a WindyGrid Active Directory group
    (Security Group), if the user is a City user – only one group can be
    selected for a given user; the list of AD groups will be presented
    as radio buttons with “No Access” as one of the options.

b)  Update the user’ email address – if the user is from the Public
    Safety Network with Oracle credentials.

c)  Add the user to one or more WindyGrid groups (not AD group).

    1.  Group Administration
        --------------------

***Functional Requirements Ref: 2.18-2.19***

The administrator must be able to create a WindyGrid group and manage a
group’s membership.

On the group administration screen, the administrator should also be
able to:

-   Add a new group

-   Update an existing group

![](media/image32.png)

***Figure 16. Manage Groups Screen***

-   Add one or more owners to a group

![](media/image34.png)

***Figure 17. Manage Group Owners Screen***

-   View and approve/deny user requests to subscribe to a group

-   Update denial email response on-the-fly when denying user
    subscription requests individually or in bulk.

-   Create email alerts for the group

-   Designate a personal query as a group query

<!-- -->

-   View all email alerts and enable/disable one or more alerts at a
    time (See Manage Alerts screen below)

> ![](media/image35.png)

***Figure 18. Manage Alerts Screen***

Data Administration
-------------------

***Functional Requirements Ref: 2.17***

Note: this requirement, to be able to provide a user interface for
managing datasets, is mitigated by the new application architecture
where dataset configuration is all moved to the service side of the
system, making the process more streamlined and less error-prone.

System Help
===========

***Functional Requirements Ref: 2.20***

The System Help will cover the same list of topics as the current
WindyGrid application. Relevant screens will be refreshed from the
WindyGrid 2.0.