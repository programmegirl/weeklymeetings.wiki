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