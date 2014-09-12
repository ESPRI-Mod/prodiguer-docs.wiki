### Overview

The **Delete Lines** method supports the deletion of individual lines within a group of metrics from the back-end database.  This supports the use case whereby a user may wish to "correct" the metrics.  A line is associated with an identifier that maps to the backend database ID column.  The user will need to perform a [Fetch](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Fetch) in order to determine the ID's of the lines to be deleted.  

### Command Line Interface
The Delete-Lines method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-delete-lines LINE-ID
```
**Note** that the LINE-ID parameter can be used to delete either an individual line or a batch of lines.  To delete a batch of lines simply pass in the set of line ID's seperated by a hyphen, e.g. 123-5460-967.

### HTTP Interface
**Endpoint**  
POST  /api/1/metric/delete?group=GROUP-ID  

**Response**  
The endpoint will return a json encoded response.  

Successful response body will be:  
* {status: 0}.  

Unsuccessful response body will be:  
* {status: 1, error: "An error message"}




