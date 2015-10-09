The set of supported Simulation Monitoring message types are defined below. The message codes are defined within a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/message_type).

#### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields) are included in every message below.

[0000 - Simulation initialisation](#0000)

[0100 - Simulation ends](#0100)

[1000 - Computing job starts](#1000)

[1100 - Computing job ends](#1100)

[1900 - Computing jobs command failure](#1900)

[1999 - Computing job fails - FATAL simulation has been stopped due to an error](#1999)

[2000 - Post-processing job starts](#2000)

[2100 - Post-processing job ends](#2100)

[2900 - Post-processing jobs command failure](#2900)

[2999 - Post-processing job fails - FATAL](#2999)

[3000 - Post-processing from checker job starts](#3000)

[3100 - Post-processing from checker job ends](#3100)

[3900 - Post-processing from checker jobs command failure](#3900)

[3999 - Post-processing from checker job fails - FATAL](#3999)

[7000 - Environment Metrics](#7000)

[7100 - Simulation Metrics](#7100)

[8888 - Cleanup](#8888)

#### Custom fields associated with specific message:

<a name="0000"/>
#### 0000 - Simulation initialisation (FirstInitialize)

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **activity** - simulation activity (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/activity))

* **centre** - the computing centre where simulation is being run (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/compute_node))

* **startDate** - date upon which the simulation starts

* **endDate** - date upon which the simulation ends

* **experiment** - experiment being run (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/experiment))

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **login** - computing centre operator login under which the simulation was run (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/compute_node_login))

* **machine** - computing centre machine upon which simulation was run (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/compute_node_machine))

* **model** - the climate model being executed (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/model))

* **name** - the operator assigned simulation name

* **nesting** - the execution depth of the current call tree

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **accountingProject** - project providing computing hours

* **jobWarningDelay** - requested job duration in seconds

* **space** - the simulation output space (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/simulation_space))

##### Attachments
* **config card** - the simulation [.ini](http://en.wikipedia.org/wiki/INI_file) configuration file

<a name="0100"/>
#### 0100 - Simulation end

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

<a name="1000"/>
#### 1000 - Computing job starts

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **accountingProject** - project providing computing hours

* **jobWarningDelay** - requested job duration in seconds

<a name="1100"/>
#### 1100 - Computing job ends

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

<a name="1900"/>
#### 1900 - PopStack Failure - an error occurred whilst executing a command

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **command** - the command (plus parameters) that failed

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

<a name="1999"/>
#### 1999 - FATAL - simulation has been stopped due to an error

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

<a name="2000"/>
#### 2000 - Post-processing job starts

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

* **accountingProject** - project providing computing hours

* **jobWarningDelay** - requested job duration in seconds

* **postProcessingName** - (like : rebuild_fromWorkdir)

* **postProcessingDate** - (like : 19801231)

* **postProcessingDimn** - (like : Chunck3D)

* **postProcessingComp** - (like : ATM)

* **postProcessingFile** - (like : Post_1M_histmth)

<a name="2100"/>
#### 2100 - Post-processing job ends

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)  

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

<a name="2900"/>
#### 2900 - Post-processing job fails

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)  

##### Custom Fields
* **command** - the command (plus parameters) that failed

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

<a name="2999"/>
#### 2999 - FATAL - post-processing has been stopped due to an error

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

<a name="3000"/>
#### 3000 - Post-processing from checker job starts

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)  

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

<a name="3100"/>
#### 3100 - Post-processing from checker job ends

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)  

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

<a name="3900"/>
#### 3900 - Post-processing from checker job fails

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)  

##### Custom Fields
* **command** - the command (plus parameters) that failed

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)  

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier) 

<a name="3999"/>
#### 3999 - FATAL - post-processing from checker has been stopped due to an error

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

<a name="4000"/>
#### 4000 - PushStack - a command has been placed upon the active command's stack

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **command** - the command (plus parameters) to be executed

* **nesting** - the execution depth of the current call tree

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

<a name="4100"/>
#### 4100 - PopStack - a command has been executed and removed from the active command's stack

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **command** - the command (plus parameters) that has been executed

* **nesting** - the execution depth of the current call tree

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

<a name="7000"/>
#### 7000 - Environment metrics

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **actionName** -

* **size_Mo** -

* **duration_ms** -

* **throughput_Mo_s** -

* **dirFrom** -

* **dirTo** -

<a name="7100"/>
#### 7100 - Simulation metrics

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **metricsGroupName** : group name metrics should be pushed in

##### Attachments
* **json files** - 

<a name="8888"/>
#### 8888 - CleanUp

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)