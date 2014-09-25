### Overview

The **Fetch** method supports the retrieval of sets of metrics associated with a group.  This supports metric processing use cases such as building metric visualisation user interfaces.  The fetch result set can be filtered by specifying an optional query filter [(see example)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/TEST_METRIC_GROUP_FILTER_02.json) in [the mongodb format](http://docs.mongodb.org/manual/tutorial/query-documents/).

### Command Line Interface
The Fetch method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch GROUP-ID INCLUDE-DB-FIELDS [FILTER-FILEPATH]
```
**GROUP-ID**: group identifier  
**INCLUDE-DB-FIELDS**: flag indicating whether db injected fields are to be returned  
**FILTER-FILEPATH**: path to a metrics query filter file

### HTTP Interface
GET  /api/1/metric/fetch?group=GROUP-ID  

[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-fetch.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-fetch.json)  
