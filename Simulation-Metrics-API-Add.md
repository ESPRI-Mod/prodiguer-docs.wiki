### Overview

The **Add** method supports uploading a metric batch to the back-end database.  The batch is appended to the set of metrics already persisted in the database.  Note that there are no checks for duplicate entries on the server side.  Each metric within the batch must have the same number of keys and the keys must be in the same order, if this is not the case then the API will return an error.

### HTTP Endpoint
POST  /api/1/metric/add
Content-Encoding = UTF-8
Content-Type = application/json

### Example HTTP Request payload
See [here](https://github.com/Prodiguer/prodiguer-shell/blob/master/ops/resources/test_files/metric/HISTA2_K1.json).

### HTTP Response
The endpoint will return a json encoded response.  If the operation was **successful** then the response body will be:  
* {status: 0}.  
If the operation was **unsuccessful** then the response will be:  
* {status: -1, error: "An error message"}




