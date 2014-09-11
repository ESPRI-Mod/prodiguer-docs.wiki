The following fields are considered standard and MUST be included with each message sent to the Prodiguer MQ platform:  

* **msgApplication** - the messaging application (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/mq_message_application.json))

* **msgCode** - the message type.  This is validated against the following controlled vocabularies:  
&nbsp;&nbsp;&nbsp;1. [internal message types](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/mq_message_type_internal.json)  
&nbsp;&nbsp;&nbsp;2. [monitoring application message types](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/mq_message_type_monitoring.json)

* **msgProducer** - the message producer (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/mq_message_producer.json))

* **msgTimestamp** - a timestamp of nanosecond precision, e.g. 2014-08-29-12:15:29-014008175

* **msgUID** - a [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

