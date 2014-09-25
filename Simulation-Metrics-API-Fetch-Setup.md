### Overview

The **Fetch Setup** method supports the retrieval of metrics related setup data used to drive downstream metrics processing applications such as visualtion web user interfaces.  It returns the set of unique values for each of the columns within a group of metrics.  The fetch result set can be filtered by specifying an optional query filter [(see example)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/TEST_METRIC_GROUP_FILTER_02.json) in [the mongodb format](http://docs.mongodb.org/manual/tutorial/query-documents/).

### Command Line Interface
The Fetch Setup method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch-setup GROUP-ID [FILTER-FILEPATH]
```
**GROUP-ID**: group identifier  
**FILTER-FILEPATH**: path to a metrics query filter file  

### HTTP Interface
GET  /api/1/metric/fetch_setup?group=GROUP-ID  

[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-fetch-setup.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-fetch-setup.json) 




