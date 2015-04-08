### Description
PopStack - a command has been executed and removed from the active command's stack.

### Standard Fields
[Defined here](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

### Custom Fields
* **command** - the command (plus parameters) that has been executed

* **nesting** - the execution depth of the current call tree

* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)