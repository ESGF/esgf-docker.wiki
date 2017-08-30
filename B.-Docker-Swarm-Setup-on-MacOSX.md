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
   * docker-machine ls (will list all VMs)
