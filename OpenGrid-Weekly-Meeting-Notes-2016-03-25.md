# Weekly meeting

## Materials
  * OpenGrid Kanban Board: https://waffle.io/Chicago/opengrid
  * OpenGrid repo: www.github.com/Chicago/opengrid
  * OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template
  * Previous meeting notes: https://github.com/Chicago/opengrid/wiki/OpenGrid-Weekly-Meeting-Notes-2016-02-05
  * Plenar.io Q1 Roadmap: https://github.com/UrbanCCD-UChicago/plenario/wiki/Roadmap-February-through-April-2016

## Agenda

### 1. Production OpenGrid issues

 * Datasets cannot be added to application [#171](https://github.com/Chicago/opengrid/issues/171)

Right now it takes 30 seconds or more to pull the list of datasets from Plenario, it will occasionally time-out. Opengrid.io currently calls once every 12 hours. Each data set requires a unique call to find the metadata and columns for each dataset. 

UTurn is putting more logging into place to discover the source of the issues. Had not communicated with Will@Plenario, but just noticed the timing issue today. 

@rladines thinks there was a service where a single-call could be used to call to multiple services. 

Also, the cache is not centrally located (just a background caching service). 

:heavy_check_mark: Decision: set a longer cache so the issue does not surface until it can be resolved. Cache will set to reload in about a week. There are no new datasets being added to OpenGrid that are needed to be updated in the metadata.

### 2. Weekly review of work

#### Review existing OpenGrid pull requests

  * Pull request [#168](https://github.com/Chicago/opengrid/issues/168) fixed bug #163 (see below). Has been accepted into the `dev` branch.

#### Review progress on existing OpenGrid issues

  * Show default radius or where radius should be chosen [#161](https://github.com/Chicago/opengrid/issues/161), *being completed by UTurn*
  *  No return result for an Address in the Quick Search Bar  - [#163](https://github.com/Chicago/opengrid/issues/163), *fix was accepted through pull request #168*
  * [Service layer API] Geo-location Filtering - [opengrid-svc-layer#3](https://github.com/Chicago/opengrid-svc-template/issues/3)

#### Upcoming OpenGrid release: v1.0.2

Here are items that are staged in `dev` branch and ready for v1.0.2:

  * No return result for an Address in the Quick Search Bar  - [#163](https://github.com/Chicago/opengrid/issues/163)
  * Improve JSON Formatting in API Documentation - [#160](https://github.com/Chicago/opengrid/issues/160)

Any modifications to make or add before tagging the stable version of OpenGrid 1.0.2?

#### Review of recent Plenario work

  * @willengler to discuss
 
### 2. New Work

##### New OpenGrid pull requests

  * None

##### New OpenGrid issues
  
  * Integrate OpenGrid builds with Coverity Scan - [#165](https://github.com/Chicago/opengrid/issues/165)
  * Question on AWS AMI availability - [#167](https://github.com/Chicago/opengrid/issues/167)
  * Documenting how to add new datasets to OpenGrid - [#166](https://github.com/Chicago/opengrid/issues/166)

##### Review upcoming Plenario work

  * @willengler to discuss

### CUT Group

Next week will spend 10 minutes discussing updates on CUT Group. In a couple of weeks, a call with Regina, Smart Chicago Collaborative will go through the test questions. 

Communication will go out to CUT Group members on April 11th.
 