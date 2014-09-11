### Overview  
The Simulation Monitoring application is built ontop of the Prodiguer messaging platform.  The liblIGCM runtime enviroment dispatches batches of messages to the central Prodiguer MQ server.  These messages are persisted and drive downstream applications such as the Simulation Monitoring web application and the Supervisor machine intelligence daemon.

### Message Dictionary

The dictionary of supported monitoring message types is defined [here](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Dictionary). 