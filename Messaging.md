# Introduction

The Prodiguer messaging platform is a distributed computing environment based upon the Advanced Message Queue Protocol (AMPQ).  A network of AMPQ servers support the dispatch and processing of messages

# Applications

### [Simulation Monitoring](https://github.com/Prodiguer/prodiguer-docs/wiki/messaging-monitoring)

During simulation execution the libligcm runtime environment dispatches simulation mointoring messages to the central Prodiguer MQ server.  Recieved messages drive downstream applications such as the Simulation Monitoring web application or the Supervisor machine intelligence application.

### [Simulation Environment Metrics](https://github.com/Prodiguer/prodiguer-docs/wiki/messaging-monitoring)

Environment related metrics are gathered at each computing centre and dispatched to the central Prodiguer MQ server.  The metrics are persisted and visualizations are rendered by the Environment Metrics web application.