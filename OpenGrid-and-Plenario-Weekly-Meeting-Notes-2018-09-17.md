## Plenario

- [Plenario Rearch Kanban](https://github.com/orgs/UrbanCCD-UChicago/projects/2)
- [Plenario Dev Site](https://dev.plenar.io/)
- [Plenario Dev API](https://dev.plenar.io/api/v2)
  - [Docs](https://plenario.docs.apiary.io/#)
- [Plenario Dev Legacy API](https://dev.plenar.io/v1/api/datasets)
  - [Docs](http://docs.plenar.io/)
- Client Libraries
  - [Python Client](https://github.com/UrbanCCD-UChicago/plenario-client-py)
  - [Javascript Client](https://github.com/UrbanCCD-UChicago/plenario-client-js)

## Weekly meeting Materials

* Plenario 2.0 repo: https://github.com/UrbanCCD-UChicago/plenario2 
* OpenGrid repo: www.github.com/Chicago/opengrid 
* OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template 
* Kanban Board: https://github.com/UrbanCCD-UChicago/plenario2/projects/1 
* Docs for the API are at https://github.com/UrbanCCD-UChicago/plenario2/wiki/API-Documentation

## Plenario 2.0 Updates
  - Set up a permanent redirect to `legacy.plenar.io`
  - Rod says that UTurn will push a redirect patch later this week
  - Once patch is pushed then we are clear to do DNS migration (move dev to prod, prod to legacy)
- **Blocked** [Issue #340  Import Chicago Data Sets](https://github.com/UrbanCCD-UChicago/plenario2/issues/340)
  - We are unable to download large data sets -- the CSVs render entirely on the server before being sent. In particular, this is effecting Divvy and Crimes.
  - Currently working with Socrata support; exploring directly using their API to access data sets and metadata

## OpenGrid

### Administrative
* Moving host from Smart Chicago to City of Chicago need to solidify schedule, need availability to discuss in person.

### Documentation
* Aiming to improve documentation (based on internal improvements) [#326](https://github.com/Chicago/opengrid/issues/326) open port request to Master
* Improve consistency with WindyGrid docs (reducing re-writing)
* Include better instructions for developers/contributors [#271](https://github.com/Chicago/opengrid/issues/271)

### Development
* None scheduled


**Data issues**
* None

