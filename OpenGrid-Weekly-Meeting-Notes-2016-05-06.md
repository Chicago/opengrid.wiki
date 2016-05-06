# Weekly meeting 
##  Materials
*	OpenGrid Kanban Board: https://waffle.io/Chicago/opengrid 
*	OpenGrid repo: www.github.com/Chicago/opengrid 
*	OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template 
*	Plenar.io Q1 Roadmap: https://github.com/UrbanCCD-UChicago/plenario/wiki/Roadmap-February-through-April-2016 

##  Agenda

### 1. Production OpenGrid.io issues 
*	None. 

### 2. Review of existing work

#### Review existing OpenGrid pull requests 

*	None. 

#### Review 'Ready' and 'In Progress' OpenGrid issues
See the Kanban board at https://waffle.io/Chicago/opengrid

*	[Service layer API] Geo-location Filtering is still in progress - opengrid-svc-layer [#3](https://github.com/Chicago/opengrid/issues/3) 
  * Rod: all of the geo-filtering is happening on the front end.  There is already a plan to handle this, just need to implement the high level design.
* Mobile: Add hyperlinks to show links to additional pages [#178](https://github.com/Chicago/opengrid/issues/178)  
  * @tomschenkjr fixed the issue, @nfspeedypur to deploy on opengrid.io
* [JSON service layer] Querying arrays [#7](https://github.com/Chicago/opengrid-svc-template/issues/7)
  * @himaniravella to fix; sample request provided by Rod is throwing DB errors.  Rod is looking into why it is failing and will provide Himani with another sample so that she can start making change to test the arrays.
* Mobile>Advanced Search does not open on First try [#184](https://github.com/Chicago/opengrid/issues/184)
  * @nfspeedypur to fix
* Mobile>Android>Advanced Search Appears and then disappears [#188](https://github.com/Chicago/opengrid/issues/188)
  * @nfspeedypur
* Geolocation error on Chrome: "Only secure origins are allowed" [#183](https://github.com/Chicago/opengrid/issues/183)
  * @nfspeedypur to fix
* Create documentation for adding datasets to Plenar.io [#174](https://github.com/Chicago/opengrid/issues/174)
  * @nfspeedypur 
* chicago.opengrid.io/opengrid help link formatting is off [#152](https://github.com/Chicago/opengrid/issues/152)
  * @nfspeedypur 
* Describe how to configure new data sets for the application [#166](https://github.com/Chicago/opengrid/issues/166)
  * @rladines 
* Images in /docs/media slow down clone [#145](https://github.com/Chicago/opengrid/issues/145)
  * @reve0716


#### Update on AWS AMI Deployment
* UTURN to discuss.
- [ ] Confirm 5/6 launch
- [ ] Confirm teaser article released on 5/6
- [ ] Sean to release article after his time off. 


#### Review of recent and upcoming  Plenario work

@willengler to discuss 

* Now will work on quick fixes instead of big ticket items.  For example, "or" vs "and" column filters; most common values in table for Filtered searches.  Timeline: Throughout the summer.  After the cut group testing results we can follow up with Will on items. 

* ETL work has been de-prioritized, but most work has been completed.

### 2. CUTGroup Planning

* @smarziano and @reve0716 will review CUTGroup test results on 5/19.

  
### 3. New Work

* Update Advanced Search to support service-side geoSpatial filtering [#190](https://github.com/Chicago/opengrid/issues/190)
  * @rladines 
* Update OpenGrid Service API documentation with new geo-spatial filtering feature  [#191](https://github.com/Chicago/opengrid/issues/191)
  * @rladines 

#### New OpenGrid pull requests

None.

#### New OpenGrid issues
None.

### 4. Other items


