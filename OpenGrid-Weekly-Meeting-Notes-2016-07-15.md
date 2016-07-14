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

* Base Map [#204](https://github.com/Chicago/opengrid/issues/204)
  * @rladines 
  * Peter Raber from OEMC likes MapBox, Hydda.Full, and OpenStreetMap.BlackandWhite.  He found Thunderforest and CartoDB 
to be too light.  He is asking if it is possible if the user could choose between color map, B&W map, and an aerial map.
  * Team decided that we won't implement BlackandWhite and @tomschenkjr to look into licensing costs
* Environmental Permits, Environmental Inspections not displaying correctly [#202](https://github.com/Chicago/opengrid/issues/202)
  * @nfspeedypur to look into the issue with draw map extent.  This currently works in AMI, but it may have gotten lost in the Smart Chicago Branch.  Looking to get this corrected for the v1.1.0 release.
* Relocated Vehicles [#208](https://github.com/Chicago/opengrid/issues/208) 
  * @nfspeedypur; same lat/long issues as [#202](https://github.com/Chicago/opengrid/issues/202).  
* Unable to query arrays [#7](https://github.com/Chicago/opengrid-svc-template/issues/7)  
  * @rladines to work with @himaniravella on the effort and to see if this could go with v1.2.0.  Mostly UI related work.
* Add "tour of site" with small pop-ups and guides [#138](https://github.com/Chicago/opengrid/issues/138)  
  * @rladines
* Display message to refine query if more than max [#156](https://github.com/Chicago/opengrid/issues/156)  
  * @rladines
* Integrate OpenGrid builds with Coverity Scan [#165](https://github.com/Chicago/opengrid/issues/165)  
  * @rladines -- Work in Progress
* Map icons are inaccessible on desktop version [#177](https://github.com/Chicago/opengrid/issues/177)  
  * @rladines 
* Improvements to design in showing selected items [#217](https://github.com/Chicago/opengrid/issues/217)  
  * @rladines 
* Display all available datasets by default [#221](https://github.com/Chicago/opengrid/issues/221)  
  * @rladines 
* Submit and Reset buttons to always show [#222](https://github.com/Chicago/opengrid/issues/222)  
  * @rladines 
* Add way for users to color code their search results [#215](https://github.com/Chicago/opengrid/issues/215) 
  * @reve0716

#### iii. v1.1.0 Release 
* UTurn shooting for 7/11/16

#### iv. Effort to move to a single codebase
To be worked on over time:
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
 

### 2. Backlog Items

#### i. New
* Natural Language Processing Suggestions [#227](https://github.com/Chicago/opengrid/issues/227)
* Date inconsistency - filter not working [#226](https://github.com/Chicago/opengrid/issues/226)
  * @nfspeedypur 
* Make Quick Search not case sensitive [#225](https://github.com/Chicago/opengrid/issues/225)

#### ii. Existing
* Use simpler naming conventions for chicago.opengrid.io [#192](https://github.com/Chicago/opengrid/issues/192)
  * @UTURN to prioritize this for the future.
* More responsive filtering on map [#210](https://github.com/Chicago/opengrid/issues/210) 
* Table view arrow disappears on mobile when viewing an open table [#212](https://github.com/Chicago/opengrid/issues/212) 
* Add context to dataset [#214](https://github.com/Chicago/opengrid/issues/214) 
* More accessible language [#216](https://github.com/Chicago/opengrid/issues/216) 
* Time datatype [#218](https://github.com/Chicago/opengrid/issues/218) 
* Improve user initial experience: help docs and/or "?" button for query bar on right [#219](https://github.com/Chicago/opengrid/issues/219) 
* Add "want to help improve this tool?" link on chicago.opengrid.io, to this github repo [#220](https://github.com/Chicago/opengrid/issues/220) 


### 3. Review of recent and upcoming  Plenario work

@willengler to discuss

* Now will work on quick fixes instead of big ticket items.  For example, "or" vs "and" column filters; most common values in table for Filtered searches. [#197](https://github.com/Chicago/opengrid/issues/197)
  * @Jessie will enable this sometime the week of 7/4.
* Revamp of API doc by end of 7/11/16.

### 4. Other items
* Public Engagement
  * OpenGrid working group at www.chihacknight.org
