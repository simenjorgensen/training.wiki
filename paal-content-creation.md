# Setting up automated data request handling

If we have an automatic version of the GDPR platform we can set it up so that it handles data access requests automatically. The data will be delivered to the data subject without human intervention.

To set up this automation we need to take care of a few things:
- Create input pipes from our data systems to the datahub of the GDPR platform
- Refer to the input pipes in our "GDPR setup data automated"
- 
- 

## Create input pipes
We have to copy all the data from our source systems that contain data that could be served to our data subjects. If you are unsure of how to configure pipes in Sesam, take a look at our [Getting started with Sesam](https://github.com/sesam-community/wiki/wiki/Getting-started) guide. We have pre-made a few pipe configurations with embedded test data. We can use these pipes to setup and test the automation.

Create a new pipe and paste the configuration provided in the following links for each of these four pipes: 