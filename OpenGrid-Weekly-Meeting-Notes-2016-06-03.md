# Weekly meeting 
##  Materials
*	OpenGrid Kanban Board: https://waffle.io/Chicago/opengrid 
*	OpenGrid repo: www.github.com/Chicago/opengrid 
*	OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template 
*	Plenar.io Q1 Roadmap: https://github.com/UrbanCCD-UChicago/plenario/wiki/Roadmap-February-through-April-2016 

##  Agenda

### 1. Review of existing work

#### i. Review existing OpenGrid pull requests 

*	Support for service-based geospatial filtering + minor changes [#201](https://github.com/Chicago/opengrid/issues/201) -- COMPLETE

*	Supported relative dates and fixed code for default data point colors [#203](https://github.com/Chicago/opengrid/issues/203) -- COMPLETE

#### ii. Review 'Ready' and 'In Progress' OpenGrid issues
See the Kanban board at https://waffle.io/Chicago/opengrid

* Integrate OpenGrid builds with Coverity Scan [#165](https://github.com/Chicago/opengrid/issues/165)  
  * @tomschenkjr 
* Describe how to configure new data sets for the application [#166](https://github.com/Chicago/opengrid/issues/166)  
  * @rladines will work on this after the completeion of #190; join this with #174
* Mobile: Add hyperlinks to show links to additional pages [#178](https://github.com/Chicago/opengrid/issues/178)  
  * @tomschenkjr fixed the issue; @adamdillman to provide Tom with access to S3 account by 5/31.
* [JSON service layer] Querying arrays [#7](https://github.com/Chicago/opengrid-svc-template/issues/7)
* Mobile>Advanced Search does not open on First try [#184](https://github.com/Chicago/opengrid/issues/184)
  * UTurn- Mohan to fix; lower priority
* Mobile>Android>Advanced Search Appears and then disappears [#188](https://github.com/Chicago/opengrid/issues/188)
  * UTurn- Mohan to fix; lower priority
* Geolocation error on Chrome: "Only secure origins are allowed" [#183](https://github.com/Chicago/opengrid/issues/183)
  * UTurn- Mohan to fix; lower priority
* Update OpenGrid Service API documentation with new geo-spatial filtering feature  [#191](https://github.com/Chicago/opengrid/issues/191)
  * @rladines 
* Environmental Permits, Environmental Inspections not displaying correctly [#202](https://github.com/Chicago/opengrid/issues/202)
  * @levyj to check if the LOCATION_1 column is being geocoded by us or Socrata?
* Base Map [#204](https://github.com/Chicago/opengrid/issues/204)
  * group to review options to see what looks best

#### iii. Review Milestones for v1.1.0 Release
https://github.com/Chicago/opengrid/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.1.0
- [ ] @rladines to prepare release notes and post to https://github.com/Chicago/opengrid/releases 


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
  * @UTURN to investigate if managed and Saved Queries are tied to the login flag
* Test Login Screen Configuration [#199](https://github.com/Chicago/opengrid/issues/199)
  * @UTURN to discuss with @rladines on how admin functionality works
* Backend Service End Point [#200](https://github.com/Chicago/opengrid/issues/200)
  * Need to discuss this further.


#### ii. Enhancement Request
* Use simpler naming conventions for chicago.opengrid.io [#192](https://github.com/Chicago/opengrid/issues/192)

#### 3. Update on AWS AMI Deployment
* UTURN working on version 2 of AMI.

#### 4. Review of recent and upcoming  Plenario work

* Welcome, Jesse!

* Now will work on quick fixes instead of big ticket items.  For example, "or" vs "and" column filters; most common values in table for Filtered searches. [#197](https://github.com/Chicago/opengrid/issues/197)

* ETL work has been de-prioritized, but most work has been completed.

### 5. CUTGroup Planning

* @smarziano reviewed CUTGroup results on 6/2.  Sonja will add the enhancement requests into GitHub and Product Owners will assess and prioritize. 

### 6. Other items
* Tom to present OG at Amazon Public Sector Summit in DC.
* Public Engagement
  * OpenGrid working group at www.chihacknight.org
  * Public developer calls
* Release 1.1.0 6/10 or 6/13