The set of supported Simulation Monitoring message types are defined below.  The message codes are defined within a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/mq_message_type_monitoring.json).

[0000 - Simulation initialisation (FirstInitialize)](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-0000)

[0100 - Simulation end](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-0100)

[1000 - Computing job starts](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-1000)

[1100 - Computing job ends](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-1100)

[2000 - Post-processing job starts](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-2000)

[2100 - Post-processing job ends](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-2100)

[3000 - Post-processing from checker job starts](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-3000)

[3100 - Post-processing from checker job ends](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-3100)

[4000 - PushStack - a command has been placed upon the active command's stack](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-4000)

[5000 - PopStack - a command has been executed and removed from the active command's stack](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-5000)

[7000 - Test](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-7000)

[8888 - CleanUp](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-8888)

[9000 - PopStack Failure - an error occurred whilst executing a command](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-9000)

[9999 - FATAL - simulation has been stopped due to an error](https://github.com/Prodiguer/prodiguer-docs/wiki/Monitoring-Message-Type-9999)
