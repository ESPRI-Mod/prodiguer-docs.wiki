### Overview

The **Fetch Columns** method supports the retrieval of headers, i.e. column names, associated with a group of metrics.  

### Command Line Interface
The Fetch Columns method can be invoked from the command line.  [Install the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then run the following command:  
```
prodiguer metric-fetch-columns GROUP-ID
```
**GROUP-ID**: group identifier  

### HTTP Interface
GET  /api/1/metric/fetch_columns?group=GROUP-ID  

[Example Response (Success)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-success-fetch-columns.json)  
[Example Response (Error)](https://github.com/Prodiguer/prodiguer-docs/blob/master/api/metric/response-error-fetch-columns.json)  



