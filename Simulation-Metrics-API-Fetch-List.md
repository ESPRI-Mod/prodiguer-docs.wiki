### Overview

The **Fetch List** method supports the retrieval of the set of metric group names stored in the backend database.  This supports metrics discovery use cases.  

### Command Line Interface
The Fetch List method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch-list
```

### HTTP Interface
GET  /api/1/metric/fetch_list  

[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-fetch-list.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-fetch-list.json) 



