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

* Mobile>Advanced Search does not open on First try [#184](https://github.com/Chicago/opengrid/issues/184)
  * UTurn- Mohan to fix after v1.1.0 release
* Mobile>Android>Advanced Search Appears and then disappears [#188](https://github.com/Chicago/opengrid/issues/188)
  * UTurn- Mohan to fix after v1.1.0 release
* Geolocation error on Chrome: "Only secure origins are allowed" [#183](https://github.com/Chicago/opengrid/issues/183)
  * UTurn- Mohan to fix for v1.1.0 release; UTURN to setup a temp email service in AWS to confirm and apply the cert via the Smart Chicago account.  CoC will need to reapply an SSL cert when they eventually move OpenGrid.io to the CoC AWS account.  In the meanwhile, HTTP is now redirected to HTTPS.
* Environmental Permits, Environmental Inspections not displaying correctly [#202](https://github.com/Chicago/opengrid/issues/202)
  * @nfspeedypur
* Add "tour of site" with small pop-ups and guides [#138](https://github.com/Chicago/opengrid/issues/138)  
  * @rladines
* Display message to refine query if more than max [#156](https://github.com/Chicago/opengrid/issues/156)  
  * @rladines
* Display message to refine query if more than max [#156](https://github.com/Chicago/opengrid/issues/156)  
  * @rladines
* Integrate OpenGrid builds with Coverity Scan [#165](https://github.com/Chicago/opengrid/issues/165)  
  * @rladines -- Work in Progress
* Map icons are inaccessible on desktop version [#177](https://github.com/Chicago/opengrid/issues/177)  
  * @rladines 
* Improvements to design in showing selected items [#217](https://github.com/Chicago/opengrid/issues/217)  
  * @rladines 
* Base Map [#204](https://github.com/Chicago/opengrid/issues/204)
  * @rladines to prototype two samples in INT and QA
* Display all available datasets by default [#221](https://github.com/Chicago/opengrid/issues/221)  
  * @rladines 
* Submit and Reset buttons to always show [#222](https://github.com/Chicago/opengrid/issues/222)  
  * @rladines 

#### iii. v1.1.0 Release 
- [ ] @rladines to prepare release notes and @priya to post to https://github.com/Chicago/opengrid/releases 


### 2. New Items

* Use simpler naming conventions for chicago.opengrid.io [#192](https://github.com/Chicago/opengrid/issues/192)
  * @UTURN to prioritize this for the future.
* Relocated Vehicles [#208](https://github.com/Chicago/opengrid/issues/208) 
  * @nfspeedypur to add to chicago.opengrid.io
* More responsive filtering on map [#210](https://github.com/Chicago/opengrid/issues/210) 
* Table view arrow disappears on mobile when viewing an open table [#212](https://github.com/Chicago/opengrid/issues/212) 
* Add context to dataset [#214](https://github.com/Chicago/opengrid/issues/214) 
* Add way for users to color code their search results [#215](https://github.com/Chicago/opengrid/issues/215) 
* More accessible language [#216](https://github.com/Chicago/opengrid/issues/216) 
* Improvements to design in showing selected items [#217](https://github.com/Chicago/opengrid/issues/217) 
* Time datatype [#218](https://github.com/Chicago/opengrid/issues/218) 
* Improve user initial experience: help docs and/or "?" button for query bar on right [#219](https://github.com/Chicago/opengrid/issues/219) 
* Add "want to help improve this tool?" link on chicago.opengrid.io, to this github repo [#220](https://github.com/Chicago/opengrid/issues/220) 

#### ii. Effort to move to a single codebase
- Mohan to work on some of the items below the weekend of 6/18 for the v.1.1.0 release.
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
 
### 3. Review of recent and upcoming  Plenario work

* Now will work on quick fixes instead of big ticket items.  For example, "or" vs "and" column filters; most common values in table for Filtered searches. [#197](https://github.com/Chicago/opengrid/issues/197)

### 4. Other items
* Public Engagement
  * OpenGrid working group at www.chihacknight.org
  * Public developer calls
