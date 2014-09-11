### Description
PopStack Failure - an error occurred whilst executing a command.

### Standard Fields
[Defined here](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

### Custom Fields
* **command** - the command (plus parameters) that failed

* **jobid** - the operator assigned job id

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **nesting** - the execution depth of the current call tree

* **simid** - the operator assigned simulation id

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)