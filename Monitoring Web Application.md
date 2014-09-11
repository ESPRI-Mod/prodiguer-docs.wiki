### Overview
TODO describe web application

### Technology Stack
The web application is built as a [rich internet application](http://en.wikipedia.org/wiki/Rich_Internet_application) (RIA) that interacts with a [RESTful web service ](http://en.wikipedia.org/wiki/Web_service) (API).

The RIA is constructed as a single HTML page which is rendered by an embedded javascript application and is styled via CSS stylesheets.  The RIA leverages the following 3rd party plugins: 
* [lodash](http://lodash.com/) - a functional programming utility library
* [jquery](http://jquery.com/) - a cross browser general purpose utility library
* [backbone](http://backbonejs.org/) - a [Model View Controller](http://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) (MVC) framework
* [bootstrap](http://getbootstrap.com/) - a front-end development framework for building responsive modern websites

The API is constructed as a python based web server application.  As well as the standard HTTP communication protocol it also supports the Web Sockets (WS) communication protocol thereby supporting the construction of real-time web applications that push notifications to connected clients over web socket channels.  The API leverages the following:
* [python](http://python.org) - the general purpose programming language
* [tornado](http://www.tornadoweb.org/en/stable/) - a Python web framework and asynchronous networking library
* [PostgreSQL](http://www.postgresql.org/) - the world's most advanced open source database
* [RabbitMQ](http://www.rabbitmq.com/) - messaging that just works

