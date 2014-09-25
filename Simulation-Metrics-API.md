### Supported Functions  

[Add](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Add)

[Delete](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Delete)

[Fetch](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Fetch)

[Fetch-Columns](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Fetch-Columns) 

[Fetch-Count](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Fetch-Count) 

[Fetch-Setup](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Fetch-Setup)

[Fetch-List](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API-Fetch-List)
 
### Command Line Interface

The API functions can be invoked from the command line by [installing the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then running the appropriate command.

**metric-add FILEPATH**  
&#9;adds a group of metrics from a json file  
&#9;FILEPATH: path to a metrics file  

**metric-delete GROUP-ID [FILTER-FILEPATH]**  
&#9;deletes a group of metrics  
&#9;GROUP-ID: group identifier  
&#9;FILTER-FILEPATH: path to a metrics query filter file  

**metric-fetch GROUP-ID INCLUDE-DB-FIELDS [FILTER-FILEPATH]**  
&#9;fetches a group of metrics  
&#9;GROUP-ID: group identifier  
&#9;INCLUDE-DB-FIELDS: flag indicating whether db injected fields are to be returned  
&#9;FILTER-FILEPATH: path to a metrics query filter file  

**metric-fetch-columns GROUP-ID**  
&#9;fetches list of metric group columns  
&#9;GROUP-ID: group identifier  

**metric-fetch-count GROUP-ID [FILTER-FILEPATH]**  
&nbsp;&nbsp;fetches number of lines within a metric group  
&nbsp;&nbsp;GROUP-ID: group identifier  
&nbsp;&nbsp;FILTER-FILEPATH: path to a metrics query filter file  

**metric-fetch-list**  
&#9;lists all metric group names  

**metric-fetch-setup GROUP-ID [FILTER-FILEPATH]**  
&#9;fetches a metric group's distinct column values  
&#9;GROUP-ID: group identifier  
&#9;FILTER-FILEPATH: path to a metrics query filter file  