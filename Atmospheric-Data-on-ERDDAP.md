Kevin Tyle at Albany put up some data for me on RAMADDA at 
http://ramadda.atmos.albany.edu:8080/repository/entry/show?entryid=3ec618d6-d941-49f7-9e8a-d7a2bb43c748

He got this data via the LDM

I selected `Point`, and then checked `metar`, `radiometer` and `profiler` and then clicked the little icon in top left corner to "zip and download tree".  

I unzipped the resulting file on sand:/usgs/users/rsignell/data/atmos
and changed the file names from no extension to having `.nc` extension so they would show up in my TDS datasetScan (yes, I could have made a regexp to match names like `20170320_1800`  `{0-9}[8]_{0-9}[4]`
`