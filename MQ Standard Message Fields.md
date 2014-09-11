The following fields are considered standard and MUST be included with each message sent to the Prodiguer MQ platform:  

* **msgApplication** - a code indicating the host messaging application that must conform to [this controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/mq_message_application.json)
* **msgCode** - a code unique to the messaging application that must confirm to [this controlled vocabulary](https://github.com/Prodiguer/prodiguer-server/blob/master/src/prodiguer/cv/json/mq_message_type.json)
* **msgTimestamp** - a timestamp of nanosecond precision, e.g. 2014-08-29-12:15:29-014008175
* **msgUID** - a [universally unique identifier](http://en.wikipedia.org/wiki/Universally_unique_identifier)

