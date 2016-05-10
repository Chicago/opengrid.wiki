Weekly meeting
Materials
•	OpenGrid Kanban Board: https://waffle.io/Chicago/opengrid
•	OpenGrid repo: www.github.com/Chicago/opengrid
•	OpenGrid Service Layer repo: www.github.com/Chicago/opengrid-svc-template
•	Plenar.io Q1 Roadmap: https://github.com/UrbanCCD-UChicago/plenario/wiki/Roadmap-February-through-April-2016
Agenda
•	UTURN was not able to join this meeting.
1. Review of existing work
i. Review existing OpenGrid pull requests
•	None.
ii. Review 'Ready' and 'In Progress' OpenGrid issues
See the Kanban board at https://waffle.io/Chicago/opengrid
•	[Service layer API] Geo-location Filtering is still in progress - opengrid-svc-layer #3
o	Rod: the layer is complete; wrapping up unit testing; testing of mock lat and long data has shown that everything is fine, but need to update the test data to include location (mongodb)
•	Mobile: Add hyperlinks to show links to additional pages #178

o	@tomschenkjr fixed the issue, @nfspeedypur to deploy on opengrid.io
•	[JSON service layer] Querying arrays #7
o	@himaniravella is awaiting the return of the dev eniornment by 5/11
•	Mobile>Advanced Search does not open on First try #184
o	@nfspeedypur to fix
•	Mobile>Android>Advanced Search Appears and then disappears #188
o	@nfspeedypur
•	Geolocation error on Chrome: "Only secure origins are allowed" #183
o	@nfspeedypur to fix
•	Create documentation for adding datasets to Plenar.io #174
o	@nfspeedypur
•	chicago.opengrid.io/opengrid help link formatting is off #152
o	@nfspeedypur
•	Describe how to configure new data sets for the application #166
o	@rladines will work on this after the completion of #190
•	Images in /docs/media slow down clone #145
o	@rladines to push to prod

2. New Issues
•	Update Advanced Search to support service-side geoSpatial filtering #190
o	@rladines
•	Update OpenGrid Service API documentation with new geo-spatial filtering feature #191
o	@rladines

3. Update on AWS AMI Deployment
•	UTURN to discuss.
•	  Confirm 5/6 launch
•	  Confirm teaser article released on 5/6
•	  Sean to release article after his time off.
4. Review of recent and upcoming Plenario work
@willengler to discuss
•	Now will work on quick fixes instead of big ticket items. For example, "or" vs "and" column filters; most common values in table for Filtered searches. Timeline: Throughout the summer. After the cut group testing results we can follow up with Will on items.
•	ETL work has been de-prioritized, but most work has been completed.
5 . CUTGroup Planning
•	@smarziano and @reve0716 will review CUTGroup test results on 5/19.
6. Other items
