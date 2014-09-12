### Overview

The **List** method supports the retrieval of the set of metric group names stored in the backend database.  This supports the use case whereby a user wishes to discover metrics.  

### Command Line Interface
The List method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-list
```

### HTTP Interface
**Endpoint**  
GET  /api/1/metric/list  

**Response**  
The endpoint will return a json encoded response.  

Successful response body will be:  
* {status: 0, groups: ["group-1", "group-2", "group-3" ...etc]}.  

Unsuccessful response body will be:  
* {status: 1, error: "An error message"}




