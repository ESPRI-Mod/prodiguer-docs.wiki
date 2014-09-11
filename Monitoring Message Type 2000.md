### Description
PushStack - a command has been placed upon the active job's stack.

### Standard Fields
[Defined here](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

### Custom Fields
* **command** - the command (plus parameters) to be executed

* **nesting** - the execution depth of the current call tree

* **jobid** - the operator assigned job id

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simid** - the operator assigned simulation id

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)