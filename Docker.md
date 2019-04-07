# Introduction
Docker在技术上并没有新的亮点，用的都是现成的技术：
隔离和资源限定都是LXC做的，安全是用GRSec（那时候还没有SELinux的支持），镜像文件依赖于AUFS。
但是，就是因为Docker什么有技术含量的活儿都没做，才显得它非常干净，非常优雅。Docker提供了一种优雅的方式去使用上述技术，而不是自顾自地去实现这些已有的很好的技术，这样会使构建环境的成本极大降低，从而非常有效地减少运维的复杂性，这正是PaaS的本质。

Docker的部署往往都是跟micro service结合起来的。Docker鼓励一个container里只运行一个process (one process per container)，所以这种Docker/uS的架构比较倡导程序的decouple，即程序设计时就尽量小，能拆分就拆分。一个程序里尽量不起多进程。


# Docker Engine Releases
There are three kinds of Docker Engine releases:

1. Docker Engine Community Edition (CE) (What EMC is using)  
	https://docs.docker.com/engine/release-notes/

2. Docker Engine Enterprise Edition (Docker EE): Docker EE is a superset of all the features in Docker CE. It incorporates defect fixes that you can use in environments where new features cannot be adopted as quickly for consistency and compatibility reasons;  
	https://docs.docker.com/engine/release-notes/

3. Old original Docker Engine (version 1.13.1 and lower)  
        https://docs.docker.com/release-notes/docker-engine/


# Docker Engine
https://docs.docker.com/engine/docker-overview/  
Docker Engine is a client-server application with these major components:
	• A server which is a type of long-running program called a daemon process (the dockerd command).
	• A command line interface (CLI) client (the docker command).
	• A REST API which specifies interfaces that programs can use to talk to the daemon and instruct it what to do. (Used for communication between client and server)

The CLI uses the Docker REST API to control or interact with the Docker daemon through scripting or direct CLI commands. Many other Docker applications use the underlying API and CLI.

The daemon creates and manages Docker objects, such as images, containers, networks, and volumes.

![Docker Architecture](https://docs.docker.com/engine/images/engine-components-flow.png)


#  Docker Architecture
Docker uses a client-server architecture. The Docker client talks to the Docker daemon, which does the heavy lifting of building, running, and distributing your Docker containers. The Docker client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. The Docker client and daemon communicate using a REST API, over UNIX sockets or a network interface.

![Docker Architecture](https://docs.docker.com/engine/images/architecture.svg)
