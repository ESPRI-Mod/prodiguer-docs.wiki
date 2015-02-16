### Command Line Interface

The [API](https://github.com/Prodiguer/prodiguer-docs/wiki/Simulation-Metrics-API) functions can be invoked from the command line by [installing the Prodiguer shell](https://github.com/Prodiguer/prodiguer-shell/wiki/How-to-administer-shell) and then running the appropriate command.

**metric-add FILEPATH**  
&nbsp;&nbsp;&nbsp;&nbsp;adds a group of metrics from a json file, if the group does not exist then it is created prior to adding the metrics    
&nbsp;&nbsp;&nbsp;&nbsp;FILEPATH: path to a metrics file  

**metric-add-batch DIRPATH**  
&nbsp;&nbsp;&nbsp;&nbsp;adds a group of metrics from json files within a directory  
&nbsp;&nbsp;&nbsp;&nbsp;FILEPATH: path to a directory containing metrics file  

**metric-delete GROUP-ID [FILTER-FILEPATH]**  
&nbsp;&nbsp;&nbsp;&nbsp;deletes a group of metrics  
&nbsp;&nbsp;&nbsp;&nbsp;GROUP-ID: group identifier  
&nbsp;&nbsp;&nbsp;&nbsp;FILTER-FILEPATH: path to a metrics query filter file  

**metric-fetch GROUP-ID INCLUDE-DB-FIELDS [FILTER-FILEPATH]**  
&nbsp;&nbsp;&nbsp;&nbsp;fetches a group of metrics  
&nbsp;&nbsp;&nbsp;&nbsp;GROUP-ID: group identifier  
&nbsp;&nbsp;&nbsp;&nbsp;INCLUDE-DB-FIELDS: flag indicating whether db injected fields are to be returned  
&nbsp;&nbsp;&nbsp;&nbsp;FILTER-FILEPATH: path to a metrics query filter file  

**metric-fetch-columns GROUP-ID**  
&nbsp;&nbsp;&nbsp;&nbsp;fetches list of metric group columns  
&nbsp;&nbsp;&nbsp;&nbsp;GROUP-ID: group identifier  

**metric-fetch-count GROUP-ID [FILTER-FILEPATH]**  
&nbsp;&nbsp;&nbsp;&nbsp;fetches number of lines within a metric group  
&nbsp;&nbsp;&nbsp;&nbsp;GROUP-ID: group identifier  
&nbsp;&nbsp;&nbsp;&nbsp;FILTER-FILEPATH: path to a metrics query filter file  

**metric-fetch-list**  
&nbsp;&nbsp;&nbsp;&nbsp;lists all metric group names  

**metric-fetch-setup GROUP-ID [FILTER-FILEPATH]**  
&nbsp;&nbsp;&nbsp;&nbsp;fetches a metric group's distinct column values  
&nbsp;&nbsp;&nbsp;&nbsp;GROUP-ID: group identifier  
&nbsp;&nbsp;&nbsp;&nbsp;FILTER-FILEPATH: path to a metrics query filter file

**metric-format GROUP-ID FORMAT INPUT-DIR OUTPUT-DIR**  
&nbsp;&nbsp;&nbsp;&nbsp;formats metric files in readiness for upload  
&nbsp;&nbsp;&nbsp;&nbsp;GROUP-ID: group identifier  
&nbsp;&nbsp;&nbsp;&nbsp;FORMAT: format of input files (pcmdi | ipsl-extended)  
&nbsp;&nbsp;&nbsp;&nbsp;INPUT-DIR: path to a directory containing unformatted metrics files   
&nbsp;&nbsp;&nbsp;&nbsp;OUTPUT-DIR: path to a directory to which formatted files will be written  