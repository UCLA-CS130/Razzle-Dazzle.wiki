## This page gives a brief overview of the design of our web server.
Following are the the major components of the web server  
* server - partially parses config and starts the web server on the desired port. Handles multithreading and initializes handlers.
* connection - handles request be parsing them and directing them to the correct handlers.
* config parser - quite literally parses config file (partially).
* request handler and all its sub-handlers - conform to a standard API to handle different kinds of requests depending on type.
* request - provides functionality to parse request and store desired components.
* response - provides functionality to store responses 