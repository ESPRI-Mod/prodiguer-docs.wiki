### Overview

The **Fetch Count** method supports the retrieval of the number of individual metrics within a metric group.  This supports the use case of either verifying that an [Add](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Add) invocation was successful or considering whether filtering will be required before processing a group of metrics.  

### Command Line Interface
The Fetch Count method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch-count GROUP-ID
```

### HTTP Interface
**Endpoint**  
GET  /api/1/metric/fetch_count?group=GROUP-ID  

**Response**  
The endpoint will return a json encoded response.  

Successful response body will be:  
* {status: 0, count: NUMBER-OF-LINES}.  

Unsuccessful response body will be:  
* {status: 1, error: "An error message"}




