# Weekly meeting 
##  Materials
*	OpenGrid Kanban Board: https://waffle.io/Chicago/opengrid 
*	OpenGrid repo: www.github.com/Chicago/opengrid 
*	OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template 
*	Plenar.io Q1 Roadmap: https://github.com/UrbanCCD-UChicago/plenario/wiki/Roadmap-February-through-April-2016 

##  Agenda

### 1. Production OpenGrid.io issues 

* Follow-up on fix to refreshing data sets
  * Fix has not yet been deployed, still working on testing. Hard to reproduce so trying to derive a strategy to do so.
  * Working on the stability around caching, but not sure that it will fix the issue.

### 2. Review of existing work

#### Review existing OpenGrid pull requests 

*	None. 

#### Review 'Ready' and 'In Progress' OpenGrid issues
See the Kanban board at https://waffle.io/Chicago/opengrid

*	[Service layer API] Geo-location Filtering is still in progress - opengrid-svc-layer [#3](https://github.com/Chicago/opengrid/issues/3) 
  * Rod: all of the geo-filtering is happening on the front end.  There is already a plan to handle this, just need to implement the high level design.
* Mobile: Add hyperlinks to show links to additional pages [#178](https://github.com/Chicago/opengrid/issues/178)  
  * @tomschenkjr to fix
* JSON service layer] Querying arrays [#7](https://github.com/Chicago/opengrid-svc-template/issues/7)
  * @himaniravella to fix; sample request provided by Rod is throwing DB errors.  Rod is looking into why it is failing and will provide Himani with another sample so that she can start making change to test the arrays.
* Mobile>Advanced Search does not open on First try [#184](https://github.com/Chicago/opengrid-svc-template/issues/184)
  * @nfspeedypur to fix
* Geolocation error on Chrome: "Only secure origins are allowed" [#183](https://github.com/Chicago/opengrid-svc-template/issues/183)
  * @nfspeedypur to fix
* Build procedures link in Wiki is broken [#175](https://github.com/Chicago/opengrid-svc-template/issues/175)
  * @rladines to fix
* Describe how to configure new data sets for the application [#166](https://github.com/Chicago/opengrid-svc-template/issues/166)
  * @rladines to complete by 4/26
* Images in /docs/media slow down clone [#145](https://github.com/Chicago/opengrid-svc-template/issues/145)
  * @reve0716

#### Update on AWS AMI Deployment
* UTURN to discuss.
- [ ] Confirm press release submitted on 4/25

#### Review of recent and upcoming  Plenario work

* @willengler to discuss 
- [ ] API work from Roadmap
- [ ] Front-end work(better response time for polygon queries)
- [ ] API stabilization for geo-location filtering 

* ETL work has been de-prioritized, but most work has been completed.


### 2. CUTGroup Planning

* @smarziano and @reve0716 will review CUTGroup test results on 5/19.

  
### 3. New Work

#### New OpenGrid pull requests

*	None 

#### New OpenGrid issues
* Mobile>Android>Advanced Search Appears and then disappears [#188](https://github.com/Chicago/opengrid-svc-template/issues/188)
  * @nfspeedypur

### 4. Other items:
