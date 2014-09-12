### Overview

The **Fetch** method supports the retrieval of the full set of metrics associated with a group.  This supports metric processing use cases such as building metric visualation user interfaces.

### Command Line Interface
The Fetch method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch GROUP-ID
```

### HTTP Interface
**Endpoint**  
GET  /api/1/metric/fetch?group=GROUP-ID  

**Response**  
The endpoint will return a json encoded response.  

Successful response body can be found [here](https://raw.githubusercontent.com/Prodiguer/prodiguer-shell/master/ops/resources/test_files/metric/api-fetch-response.json).
  

Unsuccessful response body will be:  
* {status: 1, error: "An error message"}




