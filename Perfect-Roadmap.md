# Perfect Roadmap
The roadmap outlines the areas where we intend to invest our development efforts. This is a malleable list and we will be adding, removing or altering these items as priorities change.

Items here are not currently listed in any particular order.

## URL Routing
* Purpose:
	* Provide loose coupling of URL paths to handlers
* Features:
	* Hierarchical URL routing to specific Swift classes
	* Support for virtual files
	* Template specifiers
	* Optional; server can operate without using this system
	* Supports binding variables in paths
	* Supports URL validation during routing process
	* Output caching; time based

## ORM
* Purpose:
	* Provide database independent abstraction for persistent models
* Features:
	* Class generator generates swift (and possibly javascript) classes/files based on database tables
	* Model classes are generic with server and client extensions
	* Database drivers provide CRUD for specific databases based on generated classes
	* Client-side drivers use JSON based object serialization based on generated classes
	* JSON endpoints receive client-side CRUD requests, validate, provide authentication & security

## WebSockets
* Purpose:
	* Provide support for the WebSockets protocol in Perfect Server
* Features:
	* Can co-exist within Perfect Server FCGI or HTTP

## Log Manager
* Purpose:
	* Provide robust logging framework for auditing or troubleshooting purposes
* Features:
	* Producer, consumer abstracted model lets output be redirected (for example, could direct to syslog)

## Documentation
* Purpose:
	* Documentation
* Features:
	* Documentation
