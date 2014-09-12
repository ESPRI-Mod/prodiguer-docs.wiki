### Overview

The **Fetch Headers** method supports the retrieval of headers, i.e. column names, associated with a group of metrics.  

### Command Line Interface
The Fetch Headers method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch-headers GROUP-ID
```

### HTTP Interface
GET  /api/1/metric/fetch_headers?group=GROUP-ID  

[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-fetch-headers.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-fetch-headers.json)  




