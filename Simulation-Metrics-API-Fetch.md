### Overview

The **Fetch** method supports the retrieval of the full set of metrics associated with a group.  This supports metric processing use cases such as building metric visualation user interfaces.

### Command Line Interface
The Fetch method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch GROUP-ID
```

### HTTP Interface
GET  /api/1/metric/fetch?group=GROUP-ID  

[Example Request Payload](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/request-payload-fetch.json)  
[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-fetch.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-fetch.json)  




