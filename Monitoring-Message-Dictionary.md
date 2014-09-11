The set of supported Simulation Monitoring message types are defined below.  The message codes are defined within a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/mq_message_type_monitoring.json).

[0000 - Simulation initialisation (FirstInitialize)](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-0000)

[0100 - Simulation end](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-0100)

[1000 - Job starts](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-1000)

[1100 - Job ends](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-1100)

[2000 - PushStack - a command has been placed upon the active job's stack](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-2000)

[3000 - PopStack - a command has been successfully executed](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-3000)

[7000 - Test](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-7000)

[8888 - CleanUp](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-8888)

[9000 - PopStack Failure - an error occurred whilst executing a command](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-9000)

[9999 - FATAL - simulation has stopped due to an error](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-9999)
