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

* Integrate OpenGrid builds with Coverity Scan [#165](https://github.com/Chicago/opengrid/issues/165)  
  * @tomschenkjr -- Work in Progress
* Describe how to configure new data sets for the application [#166](https://github.com/Chicago/opengrid/issues/166)  
  * will prioritize this after 1.1.0 release
* [JSON service layer] Querying arrays [#7](https://github.com/Chicago/opengrid-svc-template/issues/7)
  * will prioritize this after 1.1.0 release
* Mobile>Advanced Search does not open on First try [#184](https://github.com/Chicago/opengrid/issues/184)
  * UTurn- Mohan to fix for v1.1.0 release
* Mobile>Android>Advanced Search Appears and then disappears [#188](https://github.com/Chicago/opengrid/issues/188)
  * UTurn- Mohan to fix for v1.1.0 release
* Geolocation error on Chrome: "Only secure origins are allowed" [#183](https://github.com/Chicago/opengrid/issues/183)
  * UTurn- Mohan to fix for v1.1.0 release; needs https-- City of Chicago to provide a certificate
* Environmental Permits, Environmental Inspections not displaying correctly [#202](https://github.com/Chicago/opengrid/issues/202)
  * @nfspeedypur
* Base Map [#204](https://github.com/Chicago/opengrid/issues/204)
  * @rladines to prototype two samples in INT and QA

#### iii. Review Milestones for v1.1.0 Release
https://github.com/Chicago/opengrid/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.1.0
- [x] @rladines to prepare release notes and post to https://github.com/Chicago/opengrid/releases 


### 2. New Items

* Relocated Vehicles [#208](https://github.com/Chicago/opengrid/issues/208) 
  * @nfspeedypur to add to chicago.opengrid.io
* Map marker is counted as "1 record" [#209](https://github.com/Chicago/opengrid/issues/209) 
* Use simpler naming conventions for chicago.opengrid.io [#192](https://github.com/Chicago/opengrid/issues/192)
  * @UTURN to prioritize this for the future.

#### ii. Effort to move to a single codebase
- UTurn to do a full push of the items below and then debug issues from there. Will discuss this again after 6/20.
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
 
#### 3. Update on AWS AMI Deployment
* Version 2 of AMI to release on 6/20

#### 4. Review of recent and upcoming  Plenario work

* Now will work on quick fixes instead of big ticket items.  For example, "or" vs "and" column filters; most common values in table for Filtered searches. [#197](https://github.com/Chicago/opengrid/issues/197)

### 5. Other items
* Release 1.1.0 sometime before 6/20
* Next round of planning for v1.2.0 on 6/24.
* Tom to present OG at Amazon Public Sector Summit in DC.
* Public Engagement
  * OpenGrid working group at www.chihacknight.org
  * Public developer calls
