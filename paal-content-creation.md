# Getting data exposed from Sesam
We can expose the entities of a dataset in Sesam through a HTTP-endpoint and fetch them with a get-request.

## Exposing datasets in Sesam
To expose a dataset from Sesam we create an HTTP-endpoint pipe in our Sesam node. Below is the configuration for a pipe called "person-crm-endpoint", which exposes the dataset 'person-crm'. Replace the dataset in the source with the dataset you want data from. We recommend setting the ```_id``` of the pipe as "**name-of-dataset-endpoint**".
```
{
  "_id": "person-crm-endpoint",
  "type": "pipe",
  "source": {
    "type": "dataset",
    "dataset": "person-crm"
  },
  "sink": {
    "type": "http_endpoint"
  }
}
```


Requests for the entities exposed through the HTTP-endpoint can be done with Python's HTTP library Requests. We create a Python script that looks like this:

```
import requests
r = requests.get('https://your-sesam-datahub-url/api/publishers/person-crm-endpoint/entities', headers={'Authorization': 'bearer your-JWT-token'})
print(r.text)
```
In this code we have to replace "your-sesam-datahub-url" with the URL of our Sesam datahub. This URL is found just below the sesam logo at the top-left corner of your browser when logged into your node in the Sesam portal. Then we replace the "person-crm-endpoint" part of the URL with the _id of the endpoint pipe we want data from. 

We also need to provide authorization to access the data in the HTTP-endpoint. Replace "your-JWT-token" with your JWT-token from your Sesam subscription. This token is not retrievable through Sesam, but you might have already stored it somewhere for later use. We can find our JWT-token inside our .syncconfig-files if we have previously created these to support storing Sesam-configs locally. If we don't have access to our existing JWTs, we can create a new one in the Sesam portal under "Subscription" -> "JWT".

Optionally we can add "?limit=x" or "?since=x" to the end of the URL in our get-call (e.g. https://your-sesam-datahub-url/api/publishers/person-crm-endpoint/entities?since=255). Limit specifies the maximum nuber of entities to get. Adding "since" will give you only the entities that have a higher value of "_updated" than the value you give "since".

Running this Python-script will store the entities from the endpoint in our request-object's text attribute as a json-formatted string. Replace "print(r.text)" with your own implementation to make use of the data.