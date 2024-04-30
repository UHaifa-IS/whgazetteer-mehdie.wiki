## Intro

This project a clone of the [World Historical Gazetteer](https://github.com/WorldHistoricalGazetteer/whgazetteer) created by the [MEHDIE](http://mehdie.org) project. 

We intend to add data-driven query interfaces and advanced entity resolution tools and populate this clone with Middle East datasets. 

## Installation on a VM
- Run the commands in install.sh as sudo.
- run pip install from the *requirements.txt* file. Not the requirements 397.txt file. Installed required packages on debian system
- Create a local_settings.py file in the whg directory. You will need a sample of this file from us or from Karl Grossner at WHG. 

## Generating the wikidata index

See [here](generating_wikidata_index)

## Deploying a new version

The system is installed on a google cloud VM. Deployment instructions are [here](https://github.com/UHaifa-IS/whgazetteer-mehdie/blob/main/Deployment_Info.md)

## Making a dataset public

* The system is backed by a POSTGRESQL database hosted on Google Cloud SQL at `islam-db:europe-west4:mehdiepostgis10-main`

* To connect, install google cloud SQL proxy and run cloud-sql-proxy --port 5432 islam-db:europe-west4:mehdiepostgis10-main 

* Then you can connect to the database with a local GUI like DBeaver and update the **public** boolean field in the **datasets** table. 

## Models

For places we are using the LP-TSV model from WHG: https://github.com/LinkedPasts/linked-places-format
For people we are developing our own model [here](people-tsv-model)

Our Knowledge Graph representation is being constructed. Details will follow [here](Knowledge-Graph-Representation).