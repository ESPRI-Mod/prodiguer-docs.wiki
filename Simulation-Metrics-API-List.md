### Overview

The **List** method supports the retrieval of the set of metric group names stored in the backend database.  This supports metrics discovery use cases.  

### Command Line Interface
The List method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-list
```

### HTTP Interface
GET  /api/1/metric/list  

[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-list.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-list.json) 




