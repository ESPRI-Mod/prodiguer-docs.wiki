### Overview

The **Delete Lines** method supports the deletion of individual lines within a group of metrics from the back-end database.  This supports the use case whereby a user may wish to "correct" the metrics.  A line is associated with an identifier that maps to the backend database ID column.  The user will need to perform a [Fetch](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Fetch) in order to determine the ID's of the lines to be deleted.  

### Command Line Interface
The Delete-Lines method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-delete-lines GROUP-ID LINE-ID
```
**GROUP-ID**: group identifier  
**LINE-ID**: line identifier(s)  
**Note** the LINE-ID parameter can be either a single line identifier (e.g. 5460) or a batch of line identifiers separated by a hyphen (e.g. 123-5460-967).

### HTTP Interface
POST  /api/1/metric/delete_lines
Content-Encoding = UTF-8
Content-Type = application/json 

[Example Request Payload](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/request-payload-delete-lines.json)  
[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-delete-lines.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-delete-lines.json)  



