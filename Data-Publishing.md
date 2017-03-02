# Description
This page instructs on how to use the esgf-publisher Python client to publish a sample dataset and file to the ESGF data node running as a Docker container. These instructions are meant to be executed inside the data node container:
* docker exec -it -u 0 data-node /bin/bash

# One-Time Setup

When it is first initialized, the TDS main catalog contains reference to its internal test datasets. This catalog must be replaced with the standard ESGF main catalog (which is mounted onto the container as part of the Docker distribution):
* cd /esg/content/thredds
* mv catalog.xml-esgf catalog.xml

Also, the postgres database must be initialized with the list of models, experiments found in the file esgcet_models_table.xml:
* esginitialize -c

(this step must actually be repeated any time that file changes).



