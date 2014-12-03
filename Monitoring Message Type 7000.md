### Description
Message code dedicated to test messages.

Currently containing informations related to instrumentation content (eg. environment metrics). Will be move elsewhere when ready.

### Standard Fields
[Defined here](https://github.com/Prodiguer/prodiguer-docs/wiki/MQ-Standard-Message-Fields)

### Custom Fields
* **jobuid** - the job [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

* **simuid** - the simulation [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)



"\"actionName\":\"${actionType}\",\"size_Mo\":\"${entitySizeMo}\",\"duration_ms\":\"${diff_ms}\",\"throughput_Mo_s\":\"${flux_Mo_s}\",\"dirFrom\":\"${dirFrom}\",\"dirTo\":\"${dirTo}\""