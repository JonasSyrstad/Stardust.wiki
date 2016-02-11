A framework for building large scalable distributed applications with ease.
Main components:
Stardust.Nucleus: 
the stardust IOC container. 
This is a lightweight IOC containter that supports dependency injection and Object Lifecycle Management with an emphasis on performance.

Stardust.Interstellar: 
the stardust service and configuration framework. 
Provides support for centralized configuration and a unified programming model for integration technologies. Any service/integration technology has the same activation/usage providing an implementation agnostic abstraction. This also eases unit testing by allowing easy mocking of the service clients.

Stardust.Wormhole: 
The stardust type mapping framework. 
Stardust ships with a light weight type mapping and data merge tool.

Stardust.Clusters: 
A collection of helpers for common programming task like file parsing (supports separated files, old and new excel and simple xml, and allows registration of custom parsers). A generic file transfer tool that supports local disk, FTP and http in addition to custom implementations.
