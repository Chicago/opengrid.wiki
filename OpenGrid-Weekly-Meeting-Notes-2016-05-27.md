# Weekly meeting 
##  Materials
*	OpenGrid Kanban Board: https://waffle.io/Chicago/opengrid 
*	OpenGrid repo: www.github.com/Chicago/opengrid 
*	OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template 
*	Plenar.io Q1 Roadmap: https://github.com/UrbanCCD-UChicago/plenario/wiki/Roadmap-February-through-April-2016 

##  Agenda

### 1. Review of existing work

#### i. Review existing OpenGrid pull requests 

*	None. 

#### ii. Review 'Ready' and 'In Progress' OpenGrid issues
See the Kanban board at https://waffle.io/Chicago/opengrid

*	[Service layer API] Geo-location Filtering is still in progress - opengrid-svc-layer [#3](https://github.com/Chicago/opengrid/issues/3) 
  * @rladines complete and pushed to issue branch; @tomschenkjr to make a quick fix
* Mobile: Add hyperlinks to show links to additional pages [#178](https://github.com/Chicago/opengrid/issues/178)  
  * @tomschenkjr fixed the issue; @adamdillman to provide Tom with access to S3 account.
* [JSON service layer] Querying arrays [#7](https://github.com/Chicago/opengrid-svc-template/issues/7)
* Mobile>Advanced Search does not open on First try [#184](https://github.com/Chicago/opengrid/issues/184)
  * UTurn- Mohan to fix; lower priority
* Mobile>Android>Advanced Search Appears and then disappears [#188](https://github.com/Chicago/opengrid/issues/188)
  * UTurn- Mohan to fix; lower priority
* Geolocation error on Chrome: "Only secure origins are allowed" [#183](https://github.com/Chicago/opengrid/issues/183)
  * UTurn- Mohan to fix; lower priority
* Create documentation for adding datasets to Plenar.io [#174](https://github.com/Chicago/opengrid/issues/174)
  * Adam D. already sent the instructions and we are going to combine them with Rod's documentation
* chicago.opengrid.io/opengrid help link formatting is off [#152](https://github.com/Chicago/opengrid/issues/152)
  * CLOSE and @tomschenkjr to open a new issues.
* Describe how to configure new data sets for the application [#166](https://github.com/Chicago/opengrid/issues/166)
  * @rladines will work on this after the completion of #190
* Images in /docs/media slow down clone [#145](https://github.com/Chicago/opengrid/issues/145)
  * @rladines to push to prod after Regina deletes .png files.
* Update Advanced Search to support service-side geoSpatial filtering [#190](https://github.com/Chicago/opengrid/issues/190)
  * @rladines-- Complete and will go as a part of OG 1.1.0
* Update OpenGrid Service API documentation with new geo-spatial filtering feature  [#191](https://github.com/Chicago/opengrid/issues/191)
  * @rladines 
* Use queries with relative dates [#147](https://github.com/Chicago/opengrid/issues/147)
  * @rladines 

### 2. New Issues

#### i. Effort to move to a single codebase
* Map library Options: Center Lat/Long  [#193](https://github.com/Chicago/opengrid/issues/193)
  * @nfspeedypur to push code
* Grid View>Tile Map  [#194](https://github.com/Chicago/opengrid/issues/194)
  * @nfspeedypur to push code
* Grid View>Heat Map  [#195](https://github.com/Chicago/opengrid/issues/195)
  * @nfspeedypur to push code
* Help Button as configurable  [#196](https://github.com/Chicago/opengrid/issues/196)
  * @nfspeedypur to push code
* Admin Configurabilty [#198](https://github.com/Chicago/opengrid/issues/198)
  * Are Managed and Saved Queries tied to the login flag?
* Test Login Screen Configuration [#199](https://github.com/Chicago/opengrid/issues/199)
  * @UTURN to discuss with @rladines on how admin functionality works
* Backend Service End Point [#200](https://github.com/Chicago/opengrid/issues/200)
  * Need to discuss this further.

#### ii. Enhancement Request
* Use simpler naming conventions for chicago.opengrid.io [#200](https://github.com/Chicago/opengrid/issues/192)

#### 3. Update on AWS AMI Deployment
* UTURN working on version 2 of AMI.

#### 4. Review of recent and upcoming  Plenario work

* Now will work on quick fixes instead of big ticket items.  For example, "or" vs "and" column filters; most common values in table for Filtered searches.  Timeline: Throughout the summer. 

* ETL work has been de-prioritized, but most work has been completed.

### 5. CUTGroup Planning

* @smarziano and @reve0716 will review CUTGroup test results on TBD.

### 6. Other items
* Tom to present OG at Amazon Public Sector Summit in DC.
* Release 1.1.0 by the end of May