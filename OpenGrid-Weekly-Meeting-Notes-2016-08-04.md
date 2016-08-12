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

#### ii. Review 'Ready' and 'In Progress' OpenGrid issues for Milestone v1.2.0
See the Kanban board at https://waffle.io/Chicago/opengrid
* Relative time [#237](https://github.com/Chicago/opengrid/issues/237)
  * @rladines 
* Base Map [#204](https://github.com/Chicago/opengrid/issues/204)--COMPLETE, in Alpha
  * @rladines 
  * Peter Raber from OEMC likes MapBox, Hydda.Full, and OpenStreetMap.BlackandWhite.  He found Thunderforest and CartoDB 
to be too light.  He is asking if it is possible if the user could choose between color map, B&W map, and an aerial map.
  * Team decided that we won't implement BlackandWhite and @tomschenkjr to look into licensing costs
* Map Extent by Default [#223](https://github.com/Chicago/opengrid/issues/223)--COMPLETE, in Alpha
  * @rladines 
* Submit and Reset buttons to always show [#222](https://github.com/Chicago/opengrid/issues/222)--COMPLETE, in Alpha
  * @rladines
* Display all available datasets by default [#221](https://github.com/Chicago/opengrid/issues/221)--COMPLETE, in Alpha  
  * @rladines 
* Map icons are inaccessible on desktop version [#177](https://github.com/Chicago/opengrid/issues/177)--COMPLETE, in Alpha  
  * @rladines 
* Make grid view more prominent[#224](https://github.com/Chicago/opengrid/issues/224)  
  * @rladines 
* Dynamic Legend [#157](https://github.com/Chicago/opengrid/issues/157)  
  * @rladines 
* More accessible language [#216](https://github.com/Chicago/opengrid/issues/216)--COMPLETE, in Alpha 
  * @rladines 
* Trim space above Color and Opacity Options [#234](https://github.com/Chicago/opengrid/issues/234) 
  * @rladines 
* Retract Advanced Search Pane after executing Query [#232](https://github.com/Chicago/opengrid/issues/232)--COMPLETE, in Alpha 
  * @rladines 
* Improvements to design in showing selected items [#217](https://github.com/Chicago/opengrid/issues/217)--COMPLETE, in Alpha  
  * @rladines 
* Display message to refine query if more than max [#156](https://github.com/Chicago/opengrid/issues/156)  
  * @rladines
* Add "tour of site" with small pop-ups and guides [#138](https://github.com/Chicago/opengrid/issues/138)  
  * @rladines
* Unable to query arrays [#235](https://github.com/Chicago/opengrid/issues/235)   
  * @rladines to work with @himaniravella on the effort and to see if this could go with v1.2.0.  Mostly UI related work.
* Integrate OpenGrid builds with Coverity Scan [#165](https://github.com/Chicago/opengrid/issues/165)  
  * @rladines
* Add way for users to color code their search results [#215](https://github.com/Chicago/opengrid/issues/215) 
  * @reve0716

### 2. Review of recent and upcoming UTurn Work 

#### i.  v1.1.0 Released on 7/18/16

#### ii. Issues detected after release
* Chicago.Opengrid.io should allow for "between" for date fields [#236](https://github.com/Chicago/opengrid/issues/236)
* Default colors look off - OpenGrid 1.1.0 in Chicago,opengrid.io [#228](https://github.com/Chicago/opengrid/issues/228)
* Environmental Permits, Environmental Inspections not displaying correctly [#202](https://github.com/Chicago/opengrid/issues/202)
  * @nfspeedypur to look into the issue with draw map extent.  This currently works in AMI, investigating this in the Smart Chicago Branch. 
* Relocated Vehicles [#208](https://github.com/Chicago/opengrid/issues/208) 
  * @nfspeedypur; same lat/long issues as [#202](https://github.com/Chicago/opengrid/issues/202).  
* Mobile>Advanced Search does not open on First try [#184](https://github.com/Chicago/opengrid/issues/184)
* Mobile>Android>Advanced Search Appears and then disappears [#188](https://github.com/Chicago/opengrid/issues/188)

#### iii.  Review 'Ready' and 'In Progress' OpenGrid issues
* Typo - Commonly User Query [#230](https://github.com/Chicago/opengrid/issues/230)
  * @nfspeedypur 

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
 

### 3. Backlog Items

#### i. New
None

#### ii. Existing
* Query -- "Street Cleaning This/Next Week" [#231](https://github.com/Chicago/opengrid/issues/231)
* Query -- "Nearby Goods and Services [#229](https://github.com/Chicago/opengrid/issues/229)
* Natural Language Processing Suggestions [#227](https://github.com/Chicago/opengrid/issues/227)
* Make Quick Search not case sensitive [#225](https://github.com/Chicago/opengrid/issues/225)
* Use simpler naming conventions for chicago.opengrid.io [#192](https://github.com/Chicago/opengrid/issues/192)
  * @UTURN to prioritize this for the future.
* More responsive filtering on map [#210](https://github.com/Chicago/opengrid/issues/210) 
* Table view arrow disappears on mobile when viewing an open table [#212](https://github.com/Chicago/opengrid/issues/212) 
* Add context to dataset [#214](https://github.com/Chicago/opengrid/issues/214) 
* Time datatype [#218](https://github.com/Chicago/opengrid/issues/218) 
* Improve user initial experience: help docs and/or "?" button for query bar on right [#219](https://github.com/Chicago/opengrid/issues/219) 
* Add "want to help improve this tool?" link on chicago.opengrid.io, to this github repo [#220](https://github.com/Chicago/opengrid/issues/220) 


### 4. Review of recent and upcoming  Plenario work

@willengler to discuss

* Increase in result limit

### 5. Other items
* Public Engagement
  * OpenGrid working group at www.chihacknight.org
