There are three kinds of Docker Engine releases:
	1. Docker Engine Community Edition (CE) (What EMC is using)
	https://docs.docker.com/engine/release-notes/
	2. Docker Engine Enterprise Edition (Docker EE): Docker EE is a superset of all the features in Docker CE. It incorporates defect fixes that you can use in environments where new features cannot be adopted as quickly for consistency and compatibility reasons;
	https://docs.docker.com/engine/release-notes/
	3. Old original Docker Engine (version 1.13.1 and lower)
	https://docs.docker.com/release-notes/docker-engine/

Docker Engine is a client-server application with these major components:
	• A server which is a type of long-running program called a daemon process (the dockerd command).
	• A command line interface (CLI) client (the docker command).
	• A REST API which specifies interfaces that programs can use to talk to the daemon and instruct it what to do. (Used for communication between client and server)
The CLI uses the Docker REST API to control or interact with the Docker daemon through scripting or direct CLI commands. Many other Docker applications use the underlying API and CLI.
The daemon creates and manages Docker objects, such as images, containers, networks, and volumes.

![](https://docs.docker.com/engine/images/engine-components-flow.png)
