### Overview

The **Fetch Count** method supports the retrieval of the number of individual metrics within a metric group.  This supports the use case of either verifying that an [Add](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Add) invocation was successful or considering whether filtering will be required before processing a group of metrics.  The fetch result set can be filtered by specifying an optional query filter [(see example)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/TEST_METRIC_GROUP_FILTER_02.json) in [the mongodb format](http://docs.mongodb.org/manual/tutorial/query-documents/).

### Command Line Interface
The Fetch Count method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch-count GROUP-ID [FILTER-FILEPATH]
```
**GROUP-ID**: group identifier  
**FILTER-FILEPATH**: path to a metrics query filter file  

### HTTP Interface
GET  /api/1/metric/fetch_count?group=GROUP-ID  

[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-fetch-count.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-fetch-count.json) 



