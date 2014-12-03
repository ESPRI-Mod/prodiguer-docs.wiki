### Description
Simulation initialisation (FirstInitialize).

### Standard Fields
[Defined here](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

### Custom Fields

* **activity** - simulation activity (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/shared_activity.json))

* **centre** - the computing centre where simulation is being run (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/cnode_compute_node.json))

* **cumulPeriod** - the number of integration that has been done

* **startDate** - date upon which the simulation starts

* **endDate** - date upon which the simulation ends

* **experiment** - experiment being run (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/cnode_experiment.json))

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **login** - computing centre operator login under which the simulation was run (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/cnode_compute_node_login.json))

* **machine** - computing centre machine upon which simulation was run (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/cnode_compute_node_machine.json))

* **model** - the climate model being executed (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/cnode_model.json))

* **name** - the operator assigned simulation name

* **nesting** - the execution depth of the current call tree

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **space** - the simulation output space (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/cnode_simulation_space.json))

### Attachments
* **config card** - the simulation [.ini](http://en.wikipedia.org/wiki/INI_file) configuration file