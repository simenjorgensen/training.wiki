# Getting started with
![<sesam logo](https://github.com/simenjorgensen/training/blob/master/sesamlogo.png)
***
## Table of contents 
[Introduction](https://github.com/simenjorgensen/training/wiki/Home#Introduction)\
[Glossary](https://github.com/simenjorgensen/training/wiki/Home#Glossary)\
[Prerequisite and Assumptions](https://github.com/simenjorgensen/training/wiki/Home#Prerequisite-and-Assumptions)\
[Setting up](https://github.com/simenjorgensen/training/wiki/Home#setting-up-your-sesam-node)\
[Creating our first pipe](https://github.com/simenjorgensen/training/wiki/Home#creating-our-first-pipe)\
[Building Blocks of Sesam](https://github.com/simenjorgensen/training/wiki/Home#Building-Blocks-of-Sesam)\
[Systems](https://github.com/simenjorgensen/training/wiki/Home#systems)\
[Pipes](https://github.com/simenjorgensen/training/wiki/Home#pipes)\
[Sources](https://github.com/simenjorgensen/training/wiki/Home#sources)\
[Namespaces](https://github.com/simenjorgensen/training/wiki/Home#namespaces)\
[Comparisons](https://github.com/simenjorgensen/training/wiki/Home#comparisons)\
[Transformation](https://github.com/simenjorgensen/training/wiki/Home#transformation)\
[Merge](https://github.com/simenjorgensen/training/wiki/Home#merge)\
[Hops](https://github.com/simenjorgensen/training/wiki/Home#hops)\
[Apply-hops](https://github.com/simenjorgensen/training/wiki/Home#apply-hops)\
[Sinks](https://github.com/simenjorgensen/training/wiki/Home#sinks)\
[Dependency Tracking](https://github.com/simenjorgensen/training/wiki/Home#dependency-tracking)\
[More Examples](https://github.com/simenjorgensen/training/wiki/Home#more-examples)\
[Notifications](https://github.com/simenjorgensen/training/wiki/Home#notifications)
***
## Introduction
Welcome to this introduction to Sesam! This is meant as a basic course and will guide you through what Sesam is, what it does and how it works.

Sesam is an Integration Platform that uses a unique Datahub approach for collection, connecting and sharing data. The platform is optimized for collecting or receiving data from source systems, transforming data and pushing or providing data to target systems.

If you want to jump straight into Sesam and get hands-on you can go right to the set of exercises on this page and try them out. If you feel like you need some information before getting started you're on the right page. We'll link you to the exercises as we go along learning Sesam.
## Glossary
**Datasets**   \: It consists of entities. Datasets also act as sources and are used as a source for to the transformation into new datasets.\
<b>Entity </b>     \: Sesam uses an entity data model as the core representation of data. Each entity is a dictionary of key-value pairs.Each key is a string and the value can be either a literal value, a list or another dictionary.\
**Pipe**         \: A pipe consists of a source, a list of transformations and a sink. In addition every pipe has a pump that is scheduled to run at selected intervals and pull data entities from the source, through the transformations and put the results into the sink.\
<b>Sources</b>       \:  Sources consist of data entities and they come in many different formats. A source can provide data as datasets, SQL databases, CSV-files, RDF files such as XML, JSON data, REST APIs and others.\
<b>Sink</b>          \:Sinks are at the receiving end of pipes and are responsible for writing entities into a internal dataset or a target system.\
<b>System</b>         \: A system component represents a computer system that can provide data entities. Its task is to provide common properties and services that can be used by several data sources, such as connection pooling, authentication settings, communication protocol settings and so on.\
<b>Transformation</b>\: These are described using the Data Transformation Language (DTL). It is here you transform your data from many datasets to construct new entities into new datasets.

## Prerequisite for Installation
  You must sign up using the Sesam Portal to install Sesam. The default installation type is a cloud based installation, but it's also possible to install Sesam on-premise or in a local cloud environment. This document assumes a cloud based installation.You can also access an existing Sesam installation by registering in the [Sesam Portal](https://portal.sesam.io/) and obtaining an invitation from someone with management permissions for the existing installation.

## Setting up your Sesam 

### Sign up

1. Go to https://portal.sesam.io/ and click on sign up.



2. Once you've signed up you'll see this page.
<img src="https://github.com/simenjorgensen/training/blob/master/dashboard%20view.PNG" height="200" width="650"> 

3. Click on Request private trail.

4. Once you get the access from the Sesam team you'll get your own Dev Node card in the Dashboard. 

### Import data

1. The first thing you need to do is to download the Training Node - config.json file from [here](https://github.com/simenjorgensen/training).

2. Go into you Dev Node. Click on Datahub in the left menu, and select the **Tools** tab.

<img src="https://github.com/simenjorgensen/training/blob/master/importdata.png" height="290" width="650"> 

3. Upload the file. Remember to check the box "Force upload (ignore validation errors)".
Because the data is password encrypted we need to work around that. Go to **Variables** tab and paste the code below inside the curly brackets.
```json
  "azure-person:original-or-hardcoded": "hardcoded",
  "crm-person:original-or-hardcoded": "hardcoded",
  "firebase-person:original-or-hardcoded": "hardcoded"
```

***

## Creating our first pipe

1. Go into your new Sesam node

2. Navigate to the "Pipes" view and click "New pipe"

![Pipe creation](https://github.com/simenjorgensen/training/blob/master/pipe%20config%20first%20pipe.PNG)

3. Select System "system:sesam-node" and Provider "crm-person", then click "Replace" to add a pipe configuration from template

4. Change the value of the ```"_id"``` property in the pipe config to "crm-person-myfirstpipe" in the pipe config

5. Click "Add DTL transform" to add a transform property to your config

6. Replace the ```"_id"``` value of the ```["copy"]``` property with ```"*"``` to copy all the input data into the output

7. Hit ctrl + enter to run the config and observe that the all the entities seen in the "Source data" are also in the "Result" 

8. Click "Save"

We have now made our first pipe! Feel free to browse the different tabs of this pipe and explore. We can always find the pipe in the pipi list in our "Pipes" view.


***


The system component has a couple of uses. Firstly it can be used to introspect the underlying system and provide back lists of possible ‘source’ or ‘sink’ targets.
***

## Sources

Small numbers of entities can also be embedded directly in the configuration of the source in Sesam. There is also the option to set a conditional source that will access specific sources for different environments (i.e. development, staging and production) through environment variables.

We will work with dataset sources in this guide, but there are many other types of sources that we can access from external systems. You can read more about these in the [source documentation](https://docs.sesam.io/configuration.html#sources).

### Configuration
Source definitions are made in the pipe config upon creating a new pipe. In the sample pipe configuration below we can see that the ```“sources”``` property defines the type of source. When working with dataset sources you also specify the name of the dataset. In the sample above we set the dataset reference to ```“crm-person”```.
```
{
  "_id": "test-pipe-person",
  "type": "pipe",
  "source": {
    "type": "dataset",
    "dataset": "crm-person"
  }
}
```
We can access multiple source datasets through the use of ```“union_datasets”``` as seen below.
```json
  "source": {
    "type": "union_datasets",
    "datasets": ["id-of-dataset1", "id-of-dataset2"],
}
```
We can create an aggregated dataset source that contains all the data from multiple dataset through using source type ```"merge"```. With this merge type we will join datasets through properties that have corresponding values across different datasets. The resulting aggregated dataset will contain entities with all the properties from the different datasets.

This way you can for example combine a customer dataset with an order dataset through the ```"customer_id"``` and work with entities that contain both the customer info and that customer’s orders as seen below.
```json
  "source": {
	"type": "merge",
	"datasets": ["store-customer c", "store-orders o"],
	"equality": [
  	["eq", "c.id", "o.customer_id"]
	],
	"identity": "first",
	"version": 2
  }
```
With the ```“equality”``` property of the source we set the joining condition for the merge. The join expression ```["eq", "c.id", "o.customer_id"]``` will combine entities where the id from ```”store-customer”``` matches the ```”customer_id”```from ```"store-orders”```. Our source dataset will after the merge contain entities with data for both the customer and the orders registered to that customer.

The ```“identity”``` property specifies the ID of the resulting entity. Set to ```“first”``` it will use a single ID value from one dataset. This ID will be copied from the first dataset that contains one, in the order that the datasets are listed in the ```“source”``` property. Set to ```“composite”``` it will instead make a custom id composed of all the different IDs in the datasets.

The ```”version”``` property refers to the version of the merge source. The default value is 1, but version 1 is deprecated. Set this to ```2```.

***

## Pipes

Pipes are the driving components of Sesam and their configuration defines sources, data transformation and sinks.
Below is a basic sample pipe configuration:
```json
{
  "_id": "test-pipe-person",
  "type": "pipe",
  "source": {
    "type": "dataset",
    "dataset": "crm-person"
  },
  "transform": {
    "type": "dtl",
    "rules": {
      "default": [
        ["copy", "*"]
      ]
    }
  }
}
```
The first bracket in this code defines the pipe and it’s source. The ```“_id”``` property sets the name of the pipe and must be unique within a Sesam service instance. The ```“type”``` property is always set to ```“pipe”```. Note that the DTL is case sensitive. We will get back to the ```"transform"``` function later.


This is what it looks like in the GUI:
![](https://github.com/simenjorgensen/training/blob/master/Screenshot%202019-02-06%20at%2015.56.09.png)
As you can see there are some predefined templates for you select from. This will set up the configuration as shown above. 
***

## Namespaces

In the configuration above we have given the datasets namespaces in the source config for easy referencing later. As we added the ```store-customer``` dataset as ```“store-customer c”``` we can then later reference the ID of that dataset simply as ```“c.id”```.

You can read about more types of sources and how to use them in the source documentation.

***
## Comparisons
There are multiple comparison statements available. These return a boolean based on the parameters of the statement. ```[“eq”, “_S.title”, “consultant”]``` will return ```“true”``` if the title property of the source dataset has the value “consultant”.
- ```[“eq”]``` - equal to
- ```[“neq”]``` - not equal to
- ```[“gt”]``` - greater than
- ```[“gte”]``` - greater than or equal
- ```[“lt”]``` - less than

More comparisons are listed in the [documentation](https://docs.sesam.io/DTLReferenceGuide.html#comparisons).


***
## Transformation
```json
{
  "_id": "test-pipe-person",
  "type": "pipe",
  "source": {
    "type": "dataset",
    "dataset": "crm-person"
  },
 "transform": {
    "type": "dtl",
    "rules": {
      "default": [
        ["copy", "_id"]
      ]
    } 
}
```
The ```dtl``` transform will receive source entities from the ```crm-person``` dataset. It will transform them and they’ll be written to the ```test-pipe-person``` dataset.\
There are one named rule specified in the DTL transform: ```default```. The default rule is mandatory and is the one that is applied to the entities in the person dataset.\
```["copy", "_id"]``` copies the ```_id``` property from the source entity to the target entity. If you want to copy all the properties from the source to the target you can write ```[“copy”,”*”]```.\
It is inside the transformation you, among others, can add, remove, copy properties. Let’s look at some examples.
```json
"transform": {
    "type": "dtl",
    "rules": {
      "default": [
        ["copy", "*"],
        ["add", "Type", "customer"],
        ["add", "Fullname",
        	["concat","_S.FirstName"," ","_S.LastName"]],
        ["add","Firstname-lower",
        	["lower","_S.FirstName"]],
        ["add", "part-of-string",
        	["substring",0,4,"_S.FirstName"]],
        ["add", "fullname-lower-case",
                ["concat","_T.Firstname-lower"," ","_S.LastName"]],
        ["remove", "Username"]
      ]
    }
  }
```
Here we have the same system setup as before, but we have added some functions inside the transform. 
- The ```["copy","*"]``` copies everything from the dataset into the sink.
- The first ```"add"``` creates a new property named ```Type``` that has the value ```customer```.
- The second ```"add"``` creates a new property named ```Firstname``` which is constructed by using the function  concatenate (```"concat"```).
- The third ```"add"``` uses the function ```"lower"``` to make all characters lower case.
- The fourth ```"add"``` uses the function ```"substring"``` to make a substring of the ```"FirstName"```.
- The fifth ```"add"``` uses the function ```"concat"``` to combine the lower cased first name with the last name.
- The ```"remove"``` function removes the selected property. 

Notice the ```"_S.[property1]"``` and ```"_T.[property2]"```. The ```_S``` and ```_T``` are called variables. There are five built-in variables in the Data Transformation Language. These are ```_S```, ```_T```, ```_P```, ```_B``` and ```_```. They refer to the source entity, the target entity, the parent context, bound endpoint variables and the current value respectively. 
***


## Merge
In this next section we will go through how you can merge (join) datasets in the transformation part of the configuration and the different types of merging.

So, why merge?

Merging gives us an aggregated representation of an object​​.  It also gives us the possibility to define a "golden record"​​. A golden record is a single, well-defined version of all the data entities in an system. Further it gives an option to find reusable properties for an object​​ and grouping of data by concept, without using a canonical data model​.\


## Hops
The ```"hops"```  joins two datasets and return the records from first and matched with second dataset.
```json
"transform": {​
    "type": "dtl",​
    "rules": {​
      "default": [​
        ["copy", "*"],​
        ["add", "order-data"​
          ["hops", {​
            "datasets": ["global-orders glo"],​
            "where": [​
                ["eq", "_S.custno", "glo.custno"]​
            ]​
          }
        ]​
      ]​
    }
  }​
```
In this transform we first copy everything from the dataset into the target. To do a ```"hops"``` you first add a now property to the dataset. Then, in that ```"add"``` you call on the ```"hops"``` function. 

## Apply-hops

We also have another function called ```"apply-hops"```. This is a combined ```"apply"``` and ```"hops"``` function. You can read more about the ```"apply"``` function [here](https://docs.sesam.io/DTLReferenceGuide.html#nested-transformations).

```json
"rules": {
    "default": [
        ["copy", "*"],
        ["merge",
            ["apply-hops", "order", {
            "datasets": ["orders o"],
            "where": ["eq", "_S._id", "o.cust_id"]
            }
            ]
        ]
      ],
      "order": [
          ["add","ID","_S._id"]
      ]
}
```
This will retrieve orders from the hops expression and then transform them using the order transformation rule. The output is the transformed order entities.
***

### Should I "add" or "merge" an apply-hops?

As you can see in the examples below we want to add the "City" and "Municipality" from another dataset to the source. In the two examples we have the same source but the difference lie in how we use the ```"apply-hops"```.
In the first case we ```"add"``` a new property called ```"order-data"``` which you can see in the results creates a dictionary containing "City" and "Municipality" in ```"order-data"```. 
```json
  "transform": {
    "type": "dtl",
    "rules": {
      "default": [
        ["copy", "*"],
        ["add","order-data",
          ["apply-hops", "foobar", {
            "datasets": ["difi-postnummer dip"],
            "where": [
              ["eq", "_S.ZipCode", "dip.postnummer"]
            ]
          }]
        ],
        ["add", "baz", "_T.foo.postnummer-ni"]
      ],
      "foobar": [
        ["add", "Municipality", "_S.kommunenavn"],
        ["add", "City", "_S.poststed"]
      ]
    }
  }
}
```
Results:
![](https://github.com/simenjorgensen/training/blob/master/Screenshot%202019-02-07%20at%2012.00.51.png)
***
In the second example, instead of adding the ```"apply-hops"```, we use ```"merge"```. This will add the "City" and "Municipality" as properties in the source. 


```json
  "transform": {
    "type": "dtl",
    "rules": {
      "default": [
        ["copy", "*"],
        ["merge",
          ["apply-hops", "foobar", {
            "datasets": ["difi-postnummer dip"],
            "where": [
              ["eq", "_S.ZipCode", "dip.postnummer"]
            ]
          }]
        ],
        ["add", "baz", "_T.foo.postnummer-ni"]
      ],
      "foobar": [
        ["add", "Municipality", "_S.kommunenavn"],
        ["add", "City", "_S.poststed"]
      ]
    }
  }
}
```
Results:
![](https://github.com/simenjorgensen/training/blob/master/Screenshot%202019-02-07%20at%2012.01.11.png)

***
## Sinks
Sinks are at the receiving end of pipes and are responsible for writing entities into a internal dataset or a target system.

Sinks can support batching by implementing specific methods and accumulating entities in a buffer before writing the batch. The size of each batch can be specified using the batch_size property on the pipe. See the section on batching for more information. We also recommend that you read about the [sinks](https://docs.sesam.io/configuration.html#sinks) in the documentation.

#### Example configuration of a sink that outputs to an SQL-database\
The outermost object would be your pipe configuration, which is omitted here for brevity:
```json
{
    "sink": {
        "type": "sql",
        "system": "my-sql-system",
        "table": "customers"
    }
}
```


Each object is on the form:
```json
{
    "source_property": "name_of_property",
    "name": "name_of_column",
    "type": "string|integer|decimal|float|bytes|datetime|date|time|uuid|boolean",
    "max_size|max_value": 1234,
    "min_size|min_value": 1234,
    "precision": 10,
    "scale": 2,
    "allow_null": true|false,
    "primary_key": true|false,
    "index": true|false,
    "default": "default-value"
}
```

Let's look at an example:
```json
{
  "_id": "store-crm-endpoint",
  "type": "pipe",
  "source": {
    "type": "dataset",
    "dataset": "crm-store-zipfix"
  },
  "sink": {
    "type": "sql",
    "system": "crm",
    "batch_size": 50,
    "blacklist": ["type", "_hash", "_ts", "_previous", "_updated", "_deleted", "_id"],
    "bulk_operation_queue_size": 3,
    "bulk_operation_timeout": 600,
    "create_table_if_missing": true,
    "keep_failed_bulk_operation_files": false,
    "primary_key": ["SerialNumber"],
    "schema": "dbo",
    "schema_definition": [{
      "type": "integer",
      "name": "SerialNumber",
      "default": 1,
      "allow_null": false,
      "index": false,
      "max_value": 1000,
      "min_value": -1,
      "precision": 10,
      "primary_key": true,
      "scale": 2,
      "source_property": "SerialNumber"
    }, {
      "type": "string",
      "name": "zip-code",
      "default": "0000",
      "allow_null": true,
      "index": false,
      "max_size": 5,
      "min_size": 0,
      "precision": 10,
      "primary_key": false,
      "scale": 2,
      "source_property": "zip-code"
    },{
    ....
    ....
    },{
      "type": "string",
      "name": "StoreName",
      "default": "",
      "allow_null": true,
      "index": false,
      "max_size": 50,
      "min_size": 0,
      "precision": 10,
      "primary_key": false,
      "scale": 2,
      "source_property": "StoreName"
    }],
    "table": "storedetails_enriched",
    "timestamp": "time_added",
    "truncate_table_on_first_run": false,
    "use_bulk_operations": false,
    "whitelist": ["zip-code", "SerialNumber", "StoreName"]
  },
  "transform": {
    "type": "dtl",
    "rules": {
      "default": [
        ["copy",
          ["list", "zip-code", "SerialNumber", "StoreName"]
        ]
      ]
    }
  },
  "pump": {
    "cron_expression": "0 0 * * ?",
  },
  "remove_namespaces": true
}
```
In this example we want to create a SQL dataset containing data from the ```"crm-store-zipfix"``` dataset. As you can see in the sink, we use the functions ```"blacklist"``` and ```"whitelist"```. These functions remove the properties we don't want in the sink and selects the ones we want, respectively. 



***
## Dependency Tracking
Read about it [here](https://docs.sesam.io/concepts.html#dependency-tracking).

## More examples:

#### If
```json
{
  "_id": "paal-global-person",
  "type": "pipe",
  "source": {
	"type": "merge",
	"datasets": ["crm-person crm", "firebase-person fib"],
	"equality": [
  	["eq", "crm.EmailAddress", "fib.EmailAddress"]
	],
	"identity": "first",
	"version": 2
  },
  "transform": {
	"type": "dtl",
	"rules": {
  	"default": [
    	["copy", "*"],
        	["if",
      		["eq", "_S.FirstName", "_S.GivenName"],
      		["remove", "GivenName"]
    	]
  	]
	}
  }
}
```
We can use the transform function  ```[“if”]``` to modify the target entity based on a condition. In the example above  ```["eq", "_S.FirstName", "_S.GivenName"]``` is the condition and ```["remove", "GivenName"]``` is the statement that is THEN executed if the condition is true. An ELSE statement can be added as a fourth parameter of the ```[“if”, , ,]``` function, just like the third parameter.

***

## Coalesce
```[“coalesce”]``` is a handy function that returns the first value of the given parameters in the entity that is not null. In the example below it will return the value of ```"_S.FirstName"``` if not null. Else it will return the value of  ```"_S.GivenName"```, the next parameter. If there are multiple fields with the same name (which can be the case in a merged dataset) only the first value is returned.
```json
["add", "firstname",
      ["coalesce", "_S.FirstName", "_S.GivenName"]
]
```
***

#### Merge, apply-hops, case, add, integer, concat, substring

```json
{
  "_id": "simen-person-age",
  "type": "pipe",
  "source": {
    "type": "dataset",
    "dataset": "firebase-person"
  },
  "transform": {
    "type": "dtl",
    "rules": {
      "default": [
        ["copy", "*"],
        ["merge",
          ["apply-hops", "foobar", {
            "datasets": ["crm-person crm"],
            "where": ["eq", "_S.EmailAddress", "crm.EmailAddress"]
          }]
        ]
      ],
      "foobar": [
        ["add", "SocialSecurity", "_S.Personalnummer"],
        ["add", "Birthday",
          ["integer",
            ["concat", "19",
              ["substring", 4, 6, "_T.SocialSecurity"]
            ]
          ]
        ],
        ["add", "age-group",
          ["case",
            ["gte", "_T.Birthday", 2000], "0-18 years old",
            ["gte", "_T.Birthday", 1979], "19-40 years old",
            ["gte", "_T.Birthday", 1959], "41-60 years old",
            ["gte", "_T.Birthday", 1939], "61-80 years old",
            ["gte", "_T.Birthday", 1919], "81-100 years old", 
            "over 100 years old"]
        ]
      ]
    }
  }
}
```
In this example we want to take all the properties from the dataset ```”firebase-person”``` and just add the ```"Personalnummer”``` from ```"crm-person crm"```. This is done by using the [```"apply-hops”```](https://docs.sesam.io/DTLReferenceGuide.html#nested-transformations) function. 

We then want to create a ```"Birthday”``` property which we use in the [```"case”```](https://docs.sesam.io/DTLReferenceGuide.html#if-then-else) function to create age groups. (As you can see we’re just adding the string “19” to the substring from the ```"SocialSecurity”```. This works here because none of the entities in this test set is born after 2000.)


#### Filter

In the next example we want to filter the data on people that are in the age group 61-80 years old. We start by selecting data from our new dataset ```"simen-person-age”``` and create a new pipe. 
You can read more about filters and other values / collections [here](https://docs.sesam.io/DTLReferenceGuide.html#values-collections)
```json
{
  "_id": "simen-age-person",
  "type": "pipe",
  "source": {
    "type": "dataset",
    "dataset": "simen-person-age"
  },
  "transform": {
    "type": "dtl",
    "rules": {
      "default": [
        ["add", "FirstName", "_S.GivenName"],
        ["add", "LastName", "_S.Surname"],
        ["add", "Gender", "_S.Gender"],
        ["add", "Address", "_S.StreetAddress"],
        ["add", "ZipCode", "_S.ZipCode"],
        ["add", "Email", "_S.EmailAddress"],
        ["add", "Birthday", "_S.Birthday"],
        ["add", "age-group", "_S.age-group"],
        ["filter",
          ["eq", "_S.age-group", "61-80 years old"]
        ]
      ]
    }
  }
}
```


***
## Notifications

Sesam let you specify notification rules. These rules trigger alerts when certain conditions occur. When a notification rule triggers, the user(s) get notified in the GUI and optionally by email.
Notification rules are added under the “Notifications” tab on the “Pipe”-page in the GUI.

You can specify the rules in the notification tab in the pipe. The rules are:
- Pump startet overdue
- Value too high over time
- Value too low over time
- Value too high
- Value too low
- Pattern match

Read all about notifications [here](https://docs.sesam.io/notifications.html)


