# Description
This repository contains Docker images for running ESGF services in various node configurations.

# Pre-Requisites
A host system with the latest version of Docker Engine installed (at this time, Docker 1.12+). Tested on MacOSX and Linux CentOS.

# Quick Start
The following instructions explain how to run an ESGF node as a set of interacting Docker containers on your host system. Docker Engine must be up and running before proceeding.

* Clone the current repository, cd to the top-level directory:
  * git clone https://github.com/ESGF/esgf-docker.git
  * cd esgf-docker

* Define your environment:
  * on linux: 
    * export ESGF_HOSTNAME=\`hostname\`
  * on mac: 
    * export ESGF_HOSTNAME=my-node.esgf.org
    * edit /private/etc/hosts and map my-node.esgf.org to the IP of the Docker machine you are using, for example:
      192.168.99.100 my-node.esgf.org