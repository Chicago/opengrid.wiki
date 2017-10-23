# Weekly meeting 
##  Materials
  * OpenGrid repo: www.github.com/Chicago/opengrid 
  * OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template 

##  Agenda

### Development

  * Released (internally) WindyGrid 2.4.3, which will become OpenGrid v1.4.3:
    * Fixes [#321](https://github.com/Chicago/opengrid/issues/321)
    * When can this be ported to OpenGrid?

#### Bugs
  * Check whether [#301](https://github.com/Chicago/opengrid/issues/301) is still outstanding
  * Repeated alerts on usage of OpenWeatherMap API usage:
    * Alerts received on 2017-10-05, 2017-10-09, and 2017-10-18.

#### Data issues
  * Beach Lab data not available since 2016 ([#309](https://github.com/Chicago/opengrid/issues/309) and [Plenario#332](https://github.com/UrbanCCD-UChicago/plenario/issues/332))
  * ~~Potential issue with [querying crime data](https://chicago.opengrid.io/opengrid/#/query?q=%7B%22name%22:%22%22,%22owner%22:%22NoAuth%22,%22spec%22:%5B%7B%22dataSetId%22:%22crimes_2001_to_present%22,%22filters%22:%7B%7D,%22rendition%22:%7B%22color%22:%22%2523FFD700%22,%22opacity%22:%2280%22,%22size%22:%226%22%7D%7D%5D,%22sharedWith%22:%7B%22users%22:%5B%5D,%22groups%22:%5B%5D%7D,%22isCommon%22:false,%22autoRefresh%22:false,%22refreshInterval%22:%2230%22,%22geoFilter%22:%7B%22boundaryType%22:%22within%22,%22boundary%22:%22_map-extent%22%7D%7D&loc=41.88069708315158,-87.62573003768922,16&run=true&_=1097414927221) on OpenGrid:~~
    * ~~Issue with Crime data on Plenario? ([Plenario#334](https://github.com/UrbanCCD-UChicago/plenario/issues/334))~~

### Plenario Updates
 * _Reminder: [Plenario 2.0 roadmap](https://github.com/UrbanCCD-UChicago/plenario-platform/wiki)_