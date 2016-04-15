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
  * The servers were rebooted to avoid the issue

### 2. Review of existing work

#### Review existing OpenGrid pull requests 

*	None. 

#### Review progress on existing OpenGrid issues
See the Kanban board at https://waffle.io/Chicago/opengrid

*	[Service layer API] Geo-location Filtering is still in progress - opengrid-svc-layer#3 

#### Update on AWS AMI Deployment

* Provisional approval of AWS AMI on marketplace - *UTurn to provide overview*
  * Won't be able to release the AMI on the marketplace by next week. Shouldn't been a major issue.
* High-availability added to Plenario (new issue [#181](https://github.com/Chicago/opengrid/issues/181)) has been completed - *brief update by @willengler*
  * This was completed by @willengler and confirmation was sent to Amazon for confirmation.
  * Amazon asked if the database is being backed-up---it is.
  * UTurn asked Amazon if there were any other architectural issues.
* Moving Plenario API/web tier to auto-scaling zone [#182](https://github.com/Chicago/opengrid/issues/182) - *work estimate by @willengler*
  * The administrative panel in Plenario would need to be moved to a caching layer
  * Would need to rework the Plenario deployment process.
  * It would be about 3 working days (100%)
        * This has been on Plenario team's radar, but has been a "nice to have".
* Determining any remaining steps **required** for AWS launch - *group discussion*
* Update on press release - *UTurn to provide update*
    * A version of the press release has been submitted to Amazon. Expected to have an update by Tuesday.
    * It will be a UTurn press release
 
#### Review of recent and upcoming  Plenario work

* @willengler to discuss 
* API work from Roadmap is on schedule to be completed by end of April
* Frontend work is also on track for completion (better response time for polygon queries)
* ETL work has been de-prioritized, but most work has been completed.
* Next items:
    * UChicago is attempting to hiring a full-time systems integrator to combine Array of Things data and its integration into Plenario. @willengler will be focusing more on this job until the full-time person is hired.

### 2. CUTGroup Planning

* @smarziano and @reve0716 will review CUTGroup test
  * Testing will commence on April 20th
  
### 3. New Work

#### New OpenGrid pull requests

*	None 

#### New OpenGrid issues

* Auto-scaling Plenario API tier [#182](https://github.com/Chicago/opengrid/issues/182) - *already discussed*

Group discussion on following issues:

* Data points remain on map after clicking "Reset Search" [#180](https://github.com/Chicago/opengrid/issues/180)
* Unable to scroll to view entire map info box popup [#179](https://github.com/Chicago/opengrid/issues/179)
* Mobile: Add hyperlinks to show links to additional pages [#178](https://github.com/Chicago/opengrid/issues/178)
* Map icons are inaccessible on desktop version [#177](https://github.com/Chicago/opengrid/issues/177)
* [JSON service layer] Querying arrays [#7](https://github.com/Chicago/opengrid-svc-template/issues/7)

### 4. Other items:

### 5. Review final Kanban for the week

See https://waffle.io/Chicago/opengrid