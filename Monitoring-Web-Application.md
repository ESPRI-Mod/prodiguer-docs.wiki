### Overview
The web application is built as a [rich internet application](http://en.wikipedia.org/wiki/Rich_Internet_application) (RIA) that interacts with a [RESTful web service ](http://en.wikipedia.org/wiki/Web_service) (API).  The RIA pulls information from the API whenever needed, e.g. at startup or in response to user interaction.  The RIA recieves notifications from the API whenever appropriate, e.g. whenever a simulation starts or ends.  

Thus it will be observed that the communication channel between the RIA and API is 2-way, i..e push and pull.  As a result the RIA can be considered to be a real time application exhibiting very low latency between a simulation event being fired from a computing centre and the RIA receiving the event notification. 

### Technology Stack
The RIA is constructed as a single HTML page which is rendered by an embedded javascript application and is styled via CSS stylesheets.  The RIA leverages the following 3rd party plugins: 
* [lodash](http://lodash.com/) - a functional programming utility library
* [jquery](http://jquery.com/) - a cross browser general purpose utility library
* [backbone](http://backbonejs.org/) - a [Model View Controller](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) (MVC) framework
* [bootstrap](http://getbootstrap.com/) - a front-end development framework for building responsive modern websites

The API is constructed as a python based web server application.  As well as the standard HTTP communication protocol it also supports the Web Sockets (WS) communication protocol thereby supporting the construction of real-time web applications that push notifications to connected clients over web socket channels.  The API leverages the following:
* [python](http://python.org) - a general purpose programming language
* [tornado](http://www.tornadoweb.org/en/stable/) - a Python web framework and asynchronous networking library
* [MongoDB](http://www.mongodb.org) - a NOSQL open source database  
* [PostgreSQL](http://www.postgresql.org/) - a relational open source database  
* [RabbitMQ](http://www.rabbitmq.com/) - an open source messaging server supporting [AMPQ](http://en.wikipedia.org/wiki/Advanced_Message_Queuing_Protocol)  