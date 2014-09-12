### Overview

The **Fetch Setup** method supports the retrieval of the metrics related setup data used to drive downstream metrics processing applications such as visualtion web user interfaces.  It returns the set of unique values for each of the columns within a group of metrics.

### Command Line Interface
The Fetch Setup method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch-setup GROUP-ID
```

### HTTP Interface
GET  /api/1/metric/fetch_setup?group=GROUP-ID  

[Example Request Payload](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/request-payload-fetch-setup.json)  
[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-fetch-setup.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-fetch-setup.json) 





