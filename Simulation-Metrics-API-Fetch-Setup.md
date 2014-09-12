### Overview

The **Fetch Setup** method supports the retrieval of the metrics related setup data used to drive downstream metrics processing applications such as visualtion web user interfaces.  It returns the set of unique values for each of the columns within a group of metrics.

### Command Line Interface
The Fetch Setup method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch-setup GROUP-ID
```

### HTTP Interface
**Endpoint**  
GET  /api/1/metric/fetch_setup?group=GROUP-ID  

**Response**  
The endpoint will return a json encoded response.  

Successful response body can be found [here](https://raw.githubusercontent.com/Prodiguer/prodiguer-shell/master/ops/resources/test_files/metric/api-fetch-response.json).
  

Unsuccessful response body will be:  
* {status: 1, error: "An error message"}




