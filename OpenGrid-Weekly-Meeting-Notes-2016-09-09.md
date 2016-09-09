# Weekly meeting 
##  Materials
*	OpenGrid Kanban Board: https://waffle.io/Chicago/opengrid 
*	OpenGrid repo: www.github.com/Chicago/opengrid 
*	OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template 
*	Plenar.io Q1 Roadmap: https://github.com/UrbanCCD-UChicago/plenario/wiki/Roadmap-February-through-April-2016 

##  Agenda

### 1. Review of existing work

#### i. Review existing OpenGrid pull requests 

* Milestone v1.2.0 merged into dev branch [#244](https://github.com/Chicago/opengrid/issues/244)--DONE
* @tomschenkjr to review the latest dev commits and then @rdladines can initiate a pull request into master. 

#### ii. Review 'Ready' and 'In Progress' OpenGrid issues for Milestone v1.2.0
See the Kanban board at https://waffle.io/Chicago/opengrid
* Integrate OpenGrid builds with Coverity Scan [#165](https://github.com/Chicago/opengrid/issues/165)  
  * @himani to work with @tomschenkjr

#### iii. Review 'Ready' and 'In Progress' OpenGrid issues for Milestone v1.3.0
The focus of this release will be to research the feasibility of more responsive querying (i.e., is it possible to refresh the query as the user moves the map or adds additional addresses/points of interest in the quick search)? Additional milestones include:

* The Ability to Query Arrays[#235](https://github.com/Chicago/opengrid/issues/235)
* Possible Leaflet upgrade if available (this will take care of the dots disappearing when zooming in) [#106](https://github.com/Chicago/opengrid/issues/106)-- In Progress
* Improve Quick Search to display multiple quick search results. Also will support Quick Search to function with Advanced Search as opposed to only allowing the user to use one or the other search functions.[#233](https://github.com/Chicago/opengrid/issues/233)
* More responsive filtering on map[#210](https://github.com/Chicago/opengrid/issues/210)
* Relative Time Documentation [#242](https://github.com/Chicago/opengrid/issues/242)

### 2. Review of recent and upcoming UTurn Work 

#### i. Issues detected after v1.1.0 release
* Chicago.Opengrid.io should allow for "between" for date fields [#236](https://github.com/Chicago/opengrid/issues/236)
* Default colors look off - OpenGrid 1.1.0 in Chicago,opengrid.io [#228](https://github.com/Chicago/opengrid/issues/228)
* Mobile>Advanced Search does not open on First try [#184](https://github.com/Chicago/opengrid/issues/184)

#### ii.  Review 'Ready' and 'In Progress' OpenGrid issues
* Typo - Commonly User Query [#230](https://github.com/Chicago/opengrid/issues/230)
  * @nfspeedypur 
* Plenar.io to support OR filters [#197](https://github.com/Chicago/opengrid/issues/197)
  * @nfspeedypur 

#### iii. Effort to move to a single codebase
To be worked on over time as a part of a milestone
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

#### iv. OpenGrid for Smart Cities V.2 is now available in the AWS Marketplace


### 3. Backlog Items

#### i. New
None

#### ii. [Existing] (https://waffle.io/Chicago/opengrid)

* Make Relative Time Inclusive [#243](https://github.com/Chicago/opengrid/issues/243)
* Support Bubbles on Map [#239](https://github.com/Chicago/opengrid/issues/239)
* Printable Maps [#240](https://github.com/Chicago/opengrid/issues/240)
* Some of the API documentation is difficult to read [#241](https://github.com/Chicago/opengrid/issues/241)
* Query -- "Street Cleaning This/Next Week" [#231](https://github.com/Chicago/opengrid/issues/231)
* Query -- "Nearby Goods and Services [#229](https://github.com/Chicago/opengrid/issues/229)
* Natural Language Processing Suggestions [#227](https://github.com/Chicago/opengrid/issues/227)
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

* Feature freeze on Plenar.io; focusing more on Array of Things
* metadata on Plenar.io API

### 5. Other items
* Public Engagement
  * OpenGrid working group at www.chihacknight.org
