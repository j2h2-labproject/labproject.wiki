# Project Design 
LabProject consists of two types of servers: VM servers and front-end servers.

## VM Servers

These servers contain the virtual machines, virtual switches and manages things such connections, disk images and ISO files. They serve as the hypervisor host and provide an API for front-end servers to create and connect virtual networks. A front-end server can have many VM servers, but a VM server cannot be used by more than one front-end server at a time.

VM Servers provide a remote procedure call interface to carry out actions such as starting a VM, and creating and configuring a virtual switch, and managing disk images. The VM server does not connect to the database, and relies on data provided by hypervisors and the filesystem.

* [VM server wiki](https://github.com/j2h2-labproject/labproject-vm-server/wiki)

## Front-end Servers

Front-end servers are how users interact with VM servers. This server not only provides the interface, but also user and group management, permissions, sessions and similar functionality. Most of the logic will be done on this server, as well as connections to the database. 

The frond-end server connects to one or more VM servers to carry out actions such as VM management and disk management.

* [Front-end server wiki](https://github.com/j2h2-labproject/labproject-frontend-servers/wiki)