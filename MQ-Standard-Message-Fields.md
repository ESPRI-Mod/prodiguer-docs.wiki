The following fields are considered standard and MUST be included with each message sent to the Prodiguer MQ platform:  

* **msgApplication** - the messaging application (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/message_application))

* **msgApplicationVersion** - the messaging application version, e.g. 2.7

* **msgCode** - the message type.  (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/message_type)).  

* **msgProducer** - the message producer (validated against a [controlled vocabulary](https://github.com/Prodiguer/prodiguer-cv/tree/master/data/message_producer))

* **msgTimestamp** - a timestamp of nanosecond precision, e.g. 2014-08-29-12:15:29-014008175

* **msgUID** - a [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

