# Home #

## Overview ##
The rsimulator simulates services and interface/class implementations.
Its primary purpose is to be an easy to use lightweight development tool promoting productivity.
Additionally, it can be used to performance tests and as a simulator of backend systems for a demo application.

### The rsimulator simulates APIs ###

* Message protocols
* Transport protocols
* Single services to multiple systems

### Key features ###

* Simulation
* Recording
* Extensible

### Key characteristics ###

* Lightweight
* Agile
* Stable

### Primary usages ###

* Tests, e.g. unit, system, performance
* API Sandbox 
* CI/CD pipeline

### Distribution ###

* [GitHub](https://github.com/bjuvensjo/rsimulator)
* [Maven Central](https://search.maven.org/search?q=g:com.github.bjuvensjo)
* [DockerHub](https://cloud.docker.com/repository/list)

### License ###

* Free and Open Source
* MIT (permissive)

It can be used as a library by any JVM application, or run as a standalone process either on the same host as the system under test or a remote server.

The central module is the

* [[rsimulator-core]]

This is typically not used directly, but indirectly through the direct use of 

* [[rsimulator-aop]]
* [[rsimulator-camel-direct]]
* [[rsimulator-cxf-rt-transport]]
* [[rsimulator-http]]
* [[rsimulator-jms]]
* [[rsimulator-socket]]

that makes the rsimulator-core features available through different protocols and mechanisms.

The modules

* [[rsimulator-proxy]]
* [[rsimulator-recorder]]

are utilies that can be used to achieve partial mocking and/or record a communication with real services that after recording can be mocked with the rsimulator.

There following modules are intended to exemplify the use of the [[rsimulator-aop]] and [[rsimulator-http]]

* [[rsimulator-example-unittest]]
* [[rsimulator-example-webapp]]

##  Resources ##
* [[Getting started]]
* [[Why rsimulator]]
* [[Documentation]]
* [[License]]
