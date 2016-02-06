## Agenda
1. Weekly review of work
  * Review existing pull requests [OpenGrid]
  * Review progress on existing issues [OpenGrid]
  * Review of recent work [Plenar.io] 
2. New work
  * New pull requests [OpenGrid]
  * New issues [OpenGrid]
  * Review upcoming work [Plenar.io]
3. Discussion on next OpenGrid stable release (v1.0.1)
  * Review notes for upcoming release
  * Discuss subsequent deployment schedules
4. Identify upcoming work

## Materials
  * OpenGrid Kanban Board: https://waffle.io/Chicago/opengrid
  * OpenGrid repo: www.github.com/Chicago/opengrid
  * OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template
  * Previous meeting notes: https://github.com/Chicago/opengrid/wiki/OpenGrid-Weekly-Meeting-Notes---2016-01-28
  * Plenar.io Q1 Roadmap: https://github.com/UrbanCCD-UChicago/plenario/wiki/Roadmap-February-through-April-2016

## Discussion items

### Weekly review of work

#### Existing pull requests

  * None.

#### Progress on existing issues

  * See [issues](../issues)
  * Issues closed:
    * #133 - incorrect restaurant query on chicago.opengrid.io
    * #129 - Filters with a space in the filter value produce an error
    * Issues mentioned in v1.0.1 draft release notes (below)    

### Next stable release: v1.0.1
#### Draft release notes
:calendar: Expected :shipit: date: 2016-02-05 (today)

Bug fixes:

  * Fixed issue when using Quick Search [#135](https://github.com/Chicago/opengrid/issues/135)​
    * Determines if the query is a Point-of-Interest (POI) or Address
      * POI will return 20 results while a query detected as an address will return the best match
  * Adding help link location [#60](https://github.com/Chicago/opengrid/issues/60)
  * Fixed issue where OpenGrid only exported the first tab from the Grid, regardless of user choice
  * Added additional documentation to describe how to configure OpenGrid for another installation, such as `bbox` parameters for other locations
  * Rearrangement of `.gitignore` files for easier housekeeping and file tracking in git [#132](https://github.com/Chicago/opengrid/pull/132)
  * Clarification of CONTRIBUTING instructions [#130](https://github.com/Chicago/opengrid/issues/130)
  * Corrections and formatting changes to the user documentation
  * Fixed issue where "busy" message is not being displayed when performing address/POI quick search
  * Corrected quick search help html from "Tweet Ballet" to "tweet Ballet", and from "Weather 60602" to "weather 60602" (i.e. lowercase trigger words)

#### Plenar.io existing issues/work

  * Plenar.io team is working on introducing Shapefile support in the platform, permitting references to polygons

### New Work

  * Determined that v1.0.1 is ready and a pull request would be prepared to put it into master. Once accepted (assuming all tests pass), that will become v1.0.1.
  * Work will continue on [opengrid-svc-template#3](https://github.com/Chicago/opengrid-svc-template/issues/3). Expected delivery time in the next couple of weeks. This will be a backward compatible change, so the application *may* be able to use the new functionality, but is not required.

#### New Plenar.io work

  * Plenar.io team has provided a rough roadmap of upcoming work in Q1 2016 at: https://github.com/UrbanCCD-UChicago/plenario/wiki/Roadmap-February-through-April-2016
  * Continuing to work on adding Shapefile support. Plenar.io team will visit City of Chicago to look at how WindyGrid interacts with ArcGIS server so similar functionality can be provided.