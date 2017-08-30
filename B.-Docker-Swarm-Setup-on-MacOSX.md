# Abstract
This page instructs on how to setup a Docker Swarm on a single MacOSX system. This Swarm can be effectively used as a test environment for deploying ESGF software stack on a multiple-host cluster.

# Execution

* Use Docker to create a cluster of N Virtual Machines, for example N=6:
   * docker-machine create --driver virtualbox node1
   * docker-machine create --driver virtualbox node2
   * docker-machine create --driver virtualbox node3
   * docker-machine create --driver virtualbox node4
   * docker-machine create --driver virtualbox node5
   * docker-machine create --driver virtualbox node6

* List the VMs to identify their IP addresses:
  * docker-machine ls

* Select one of the nodes to be the Swarm leader, "connect" to it, and initialize the Swarm, using its IP address (in what follows, we use IP_MANAGER_ADDRESS=192.168.99.100):
  * eval $(docker-machine env node1)
  * docker swarm init --advertise-addr 192.168.99.100
