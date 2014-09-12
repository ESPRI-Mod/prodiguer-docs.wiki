### Overview

The **Fetch Headers** method supports the retrieval of headers, i.e. column names, associated with a group of metrics.  

### Command Line Interface
The Fetch Headers method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch-headers GROUP-ID
```

### HTTP Interface
**Endpoint**  
GET  /api/1/metric/fetch_headers?group=GROUP-ID  

**Response**  
The endpoint will return a json encoded response.  

Successful response body will be:  
* {status: 0, headers: ["header-1", "header-2", "header-3" ...etc]}.  

Unsuccessful response body will be:  
* {status: 1, error: "An error message"}




