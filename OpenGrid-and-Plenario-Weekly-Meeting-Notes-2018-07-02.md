## Plenario

- [Issue #264](https://github.com/UrbanCCD-UChicago/plenario2/issues/264) is still in a holding pattern
- [Issue #340](https://github.com/UrbanCCD-UChicago/plenario2/issues/340) and [Issue #235](https://github.com/UrbanCCD-UChicago/plenario2/issues/235) are blocked

We are unable to download large data sets -- they appear to be rendering their entirety on the server before being sent. In particular, this is effecting Divvy and Crimes. In addition to this, we have been getting odd errors in other data sets -- empty delimited rows: `""`. We're testing more locally to see what the problematic lines are.

```
                                       name                                        | state |                                   source_url                                    
-----------------------------------------------------------------------------------+-------+---------------------------------------------------------------------------------
Chicago 311 Service Requests - Vacant and Abandoned Buildings Reported             | erred | https://data.cityofchicago.org/api/views/7nii-7srd/rows.csv?accessType=DOWNLOAD
Chicago Business Licenses - Current Liquor and Public Places of Amusement Licenses | erred | https://data.cityofchicago.org/api/views/nrmj-3kcf/rows.csv?accessType=DOWNLOAD
Chicago 311 Service Requests - Tree Trims                                          | erred | https://data.cityofchicago.org/api/views/uxic-zsuj/rows.csv?accessType=DOWNLOAD
Chicago 311 Service Requests - Pot Holes Reported                                  | erred | https://data.cityofchicago.org/api/views/7as2-ds3y/rows.csv?accessType=DOWNLOAD
Chicago Crimes - 2001 to Present                                                   | new   | https://data.cityofchicago.org/api/views/ijzp-q8t2/rows.csv?accessType=DOWNLOAD
Chicago Divvy Trips                                                                | new   | https://data.cityofchicago.org/api/views/fg6s-gzvg/rows.csv?accessType=DOWNLOAD
Chicago Ordinance Violations                                                       | new   | https://data.cityofchicago.org/api/views/6br9-quuz/rows.csv?accessType=DOWNLOAD
Chicago Taxi Trips                                                                 | new   | https://data.cityofchicago.org/api/views/wrvz-psew/rows.csv?accessType=DOWNLOAD
```