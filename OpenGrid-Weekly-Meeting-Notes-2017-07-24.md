# Weekly meeting 
##  Materials
*	OpenGrid Kanban Board: https://waffle.io/Chicago/opengrid 
*	OpenGrid repo: www.github.com/Chicago/opengrid 
*	OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template 

##  Agenda

### Review of existing work
#### v1.4.0 Release
 * Residual issue with sharing queries via Outlook [#115](https://github.com/Chicago/opengrid/issues/115)

#### Review existing OpenGrid pull requests 
 * ~~[#311 - Dev](https://github.com/Chicago/opengrid/pulls/311)~~ - closed, not accepted
 * [#302 - Fixes for #250 & #293](https://github.com/Chicago/opengrid/pull/302) - what is this?
 * [#314 - Fixes "issues" link in README.md](https://github.com/Chicago/opengrid/pull/314) - will accept this
 * [#315 - Added API key to OpenWeather calls](https://github.com/Chicago/opengrid/pull/315) 
  * Failing `gulp release` command on [Travis CI build](https://travis-ci.org/Chicago/opengrid/builds/256847619?utm_source=github_status&utm_medium=notification)

#### v1.4.1 Release/Deployment
 * Fixes should include:
   * Residual issue with sharing queries via Outlook [#115](https://github.com/Chicago/opengrid/issues/115)
   * Fixes "issues" link in README.md [#314](https://github.com/Chicago/opengrid/pull/314
   * Added API key to OpenWeather calls [#315](https://github.com/Chicago/opengrid/pull/315) 

#### Data issues

  * Beach Lab data not available since 2016 [#309](https://github.com/Chicago/opengrid/issues/309) (Plenario team)
  * OpenGrid not displaying recent Transportation Permits [#308](https://github.com/Chicago/opengrid/issues/308) (Plenario team)

### New policies for OpenGrid GitHub workflow:
  * Implementing ["protected branch"](https://github.com/blog/2137-protected-branches-improvements) for `master` branch.
    * Also added for "opengrid-svc-template"

### Review of recent and upcoming Plenario work
 * "Internal" deployments of Plenario (e.g., deploy on private networks)
 * OpenGov.com follow-up discussion: Syncing internal-Plenario with Plenar.io

### Roadmap Planning
 * Tuesday, 2017-07-25 at 2pm