### Overview

The **Add** method supports uploading a metric batch to the back-end database.  The batch is appended to the set of metrics already persisted in the database.  Note that there are no checks for duplicate entries on the server side.  Each metric within the batch must have the same number of keys and the keys must be in the same order, if this is not the case then the API will return an error.

### Command Line Interface
The Add method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-add PATH-TO-METRIC-FILE
```
**FILEPATH**: path to a metrics file  

### HTTP Interface  
POST  /api/1/metric/add  
Content-Encoding = UTF-8  
Content-Type = application/json  

[Example Request Payload](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/request-payload-add.json)  
[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-add.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-add.json)    