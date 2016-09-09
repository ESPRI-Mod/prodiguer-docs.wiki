The set of supported Simulation Monitoring message types are defined below. The message codes are defined within a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/message_type).

#### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields) are included in every message below.

[0000 - Simulation initialisation](#0000)

[0100 - Simulation ends](#0100)

[1000 - Computing job starts](#1000)

[1001 - Computing job updates](#1001)

[1100 - Computing job ends](#1100)

[1900 - Computing jobs command failure](#1900)

[1999 - Computing job fails - FATAL simulation has been stopped due to an error](#1999)

[2000 - Post-processing job starts](#2000)

[2100 - Post-processing job ends](#2100)

[2900 - Post-processing jobs command failure](#2900)

[2999 - Post-processing job fails - FATAL post-processing has been stopped due to an error](#2999)

[3000 - Post-processing from checker job starts](#3000)

[3100 - Post-processing from checker job ends](#3100)

[3900 - Post-processing from checker jobs command failure](#3900)

[3999 - Post-processing from checker job fails - FATAL post-processing from checker has been stopped due to an error](#3999)

[7000 - Environment Metrics](#7000)

[7010 - Project Metrics](#7010)

[7011 - Jobs status](#7011)

[7100 - Simulation Metrics](#7100)

[8000 - Supervision : late job detection](#8000)

[8001 - Supervision : late job but ok](#8001)

[8100 - Supervision formatter](#8100)

[8200 - Supervision dispatcher](#8200)

[8300 - Supervision verification](#8300)

[8400 - Supervision mail](#8400)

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

* **space** - the simulation output space (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/simulation_space))

* **nesting** - the execution depth of the current call tree

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **accountingProject** - project providing computing hours

* **jobWarningDelay** - requested job duration in seconds

* **jobSchedulerID** - ID attributed by the scheduler to this job

* **jobSubmissionPath** -  Submit directory and job localisation

* **archivePath** - is R_SAVE variable in libIGCM. Output tree located on ARCHIVE.

* **storagePath** - is R_BUFR variable in libIGCM.Output tree located on STORAGE (files waiting treatment, or file location when SpaceName=TEST).

* **storageSmallPath** - is R_FIGR variable in libIGCM  : Output tree located on STORAGE hosting figures (monitoring and atlas, and/or small files)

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

* **jobSchedulerID** - ID attributed by the scheduler to this job

* **jobSubmissionPath** -  Submit directory and job localisation

<a name="1001"/>
#### 1001 - Computing job updates

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **PeriodDateBegin** - Simulated period's first day

* **PeriodDateEnd** - Simulated period's last day

* **CumulPeriod** - Number of simulated period (current one included)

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

* **jobSchedulerID** - ID attributed by the scheduler to this job

* **jobSubmissionPath** -  Submit directory and job localisation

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

<a name="7010"/>
#### 7010 - Project metrics

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **accountingProject** - name of the project we describe

* **centre** - centre on which the project is active

##### Attachments
* **consumption file** - from the IDRIS cpt command or the TGCC ccc_myproject command

<a name="7011"/>
#### 7011 - Jobs status

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **projectName** - name of the project we describe

* **projectCentre** - centre on which the project is active

* **projectMachine** - machine we are descriibing

* **projectNodeType** - machine node type when applicable

* **totalRunning** - running jobs for this project

* **totalPending** - pending jobs for this project

<a name="7100"/>
#### 7100 - Simulation metrics

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

##### Custom Fields
* **metricsGroupName** : group name metrics should be pushed in

##### Attachments
* **json files** - 

<a name="8000"/>
#### 8000 - Supervision : late job detection (internal message)

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

<a name="8001"/>
#### 8001 - Supervision : the job is late but still running at HPC

##### Custom Fields
* **supervision_uid** - the supervision [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

<a name="8100"/>
#### 8100 - Supervision formatter (internal message)

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

<a name="8200"/>
#### 8200 - Supervision dispatcher (internal message)

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

<a name="8300"/>
#### 8300 - Supervision verification ok.

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

<a name="8400"/>
#### 8400 - Supervision : mail to the user if the supervision fails (internal message) ?

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

<a name="8888"/>
#### 8888 - CleanUp

##### [Standard Fields](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)