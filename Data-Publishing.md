# Description
This page instructs on how to use the esgf-publisher Python client to publish a sample dataset and file to the ESGF data node running as a Docker container. These instructions are meant to be executed inside the data node container:
* docker exec -it -u 0 data-node /bin/bash

# One-Time Setup

When it is first initialized, the TDS main catalog contains references to its internal test datasets. This catalog must be replaced with the standard ESGF main catalog (which is mounted onto the container as part of the Docker distribution):
* cd /esg/content/thredds
* mv catalog.xml-esgf catalog.xml

Also, the postgres database must be initialized with the list of models, experiments found in the file esgcet_models_table.xml:
* cd /esg/config/esgcet
* source ${CDAT_HOME}/bin/activate esgf-pub
* esginitialize -c

(this step must actually be repeated any time that file changes).

The test file to be published should already be present at the location: /esg/data/test/sftlf.nc. If not, it can be downloaded as:
* mkdir -p /esg/data/test
* cd /esg/data/test
* wget -O sftlf.nc http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/externals/sftlf.nc

# Step 1
Generate the mapfile listing the dataset and files to be published:
* cd /esg/config/esgcet
* source ${CDAT_HOME}/bin/activate esgf-pub
* esgprep mapfile --project test /esg/data/test
* ls -l test.test.map

# Step 2
Publish to the postgres database:
* esgpublish --project test --map test.test.map --service fileservice
* esglist_datasets test

# Step 3
Publish to the TDS:
* esgpublish --project test --map test.test.map --service fileservice --noscan --thredds

Note: this operation will use the credentials contained in the esg.ini file to invoke the TDS re-initialization URL:
* https://my-node.esgf.org:8443/thredds/admin/debug?Catalogs/reinit

After the operation completes, the file should be accessible starting from the TDS main catalog page:
* http://my-node.esgf.org/thredds/catalog/catalog.html

and downloadable using any openid, password combination that is trusted by the data-node. The authorization required for downloading the file is specified in the access policy file:

* /esg/config/esgf_policies_local.xml

as:

* policy resource=".*test.*" attribute_type="AUTH_ONLY" attribute_value="" action="Read"
