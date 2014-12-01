### Overview  
The Simulation Monitoring application is built ontop of the Prodiguer messaging platform.  The [libIGCM](http://forge.ipsl.jussieu.fr/libigcm) simulation runtime environment controls the workflow of a simulation.  At various points in the workflow, messages are generated and dispatched (in batches) to the central Prodiguer MQ server.  The messages encapsulate significant events in the lifetime of a simulation.  

Received messages are persisted and drive downstream applications such as the Simulation Monitoring web application and the Supervisor machine intelligence daemon.  The former supports real-time simulation monitoring whilst the latter support real-time simulation control.

### Application Code
The formal application code is **monitoring**.

### Message Dictionary
The dictionary of supported message types is defined [here](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Dictionary). 

### Web Application
The web application can be accessed from [here](https://prodiguer-test-web.ipsl.fr/static/app.html).  Design details of the monitoring web application can be found [here](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Web-Application). 
