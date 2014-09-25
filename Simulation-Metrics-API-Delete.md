### Overview

The **Delete** method supports the deletion of a group of metrics from the back-end database.  If no query filter is supplied then all metrics associated with the group are deleted as well as the group itself, however if a query filter is supplied then only those metrics within the group satisfying the query constraints will be deleted.  An error is reported if the group does not exist.

### Command Line Interface
The Delete method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-delete GROUP-ID [FILTER-FILEPATH]
```
**GROUP-ID**: group identifier
**FILTER-FILEPATH**: path to a metrics query filter file

### HTTP Interface
POST  /api/1/metric/delete?group=GROUP-ID  

[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-delete.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-delete.json)  



