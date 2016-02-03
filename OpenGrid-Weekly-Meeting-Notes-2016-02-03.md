## Agenda
1. Weekly review of work
  * Review existing pull requests
  * Review progress on existing issues
2. New work
  * New pull requests
  * New issues
3. Discussion on next stable release (v1.0.1)
  * Review notes for upcoming release
  * Discuss deployment schedule to opengrid.io
4. Identify upcoming work

## Materials
  * OpenGrid: www.github.com/Chicago/opengrid
  * OpenGrid Service Layer: www.github.com/Chicago/opengrid-svc-template
  * Previous meeting notes: https://github.com/Chicago/opengrid/wiki/OpenGrid-Weekly-Meeting-Notes---2016-01-28

## Discussion items

### Weekly review of work

#### Existing pull requests

  * None.

#### Progress on existing issues

  * See [issues](../issues)

### New Work

  * 
  * 

### Next stable release: v1.0.1


#### Draft release notes
:calendar: Expected :shipit: date: 2016-02-05 (today)

Bug fixes:

  * Fixed issue when using Quick Search [#135](https://github.com/Chicago/opengrid/issues/135)​
    * Determines if the query is a Point-of-Interest (POI) or Address
      * POI will return 20 results while a query detected as an address will return the best match
  * Adding help link location [#150](https://github.com/Chicago/opengrid/issues/150)
  * Fixed issue where OpenGrid only exported the first tab from the Grid, regardless of user choice
  * Added additional documentation to describe how to configure OpenGrid for another installation, such as `bbox` parameters for other locations
  * Rearrangement of `.gitignore` files for easier housekeeping and file tracking in git [#132](https://github.com/Chicago/opengrid/pull/132)
  * Clarification of CONTRIBUTING instructions [#130](https://github.com/Chicago/opengrid/issues/130)
  * Corrections and formatting changes to the user documentation
  * Fixed issue where "busy" message is not being displayed when performing address/POI quick search
  * Corrected quick search help html from "Tweet Ballet" to "tweet Ballet", and from "Weather 60602" to "weather 60602" (i.e. lowercase trigger words)

#### Deployment schedule to opengrid.io