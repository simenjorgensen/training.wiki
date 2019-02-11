## Point-to-point integration

Point-to-point integration is easy to understand and works well for businesses were there are just a few systems involved. As you can see in figure 1 the number of connections increase rapidly when adding systems. There are also the risk that applications might break when changes has been made in another application.
![](https://github.com/simenjorgensen/training/blob/master/Screenshot%202019-02-05%20at%2009.26.19.png)

More cons on this integration method is the lack of reuse is significantly higher as solutions are adopted locally, not globally.​ It only takes one legacy integration point to restrict applications from necessary upgrades, staying current becomes even more challenging.​
customers are handcuffed at both ends when not enough abstraction is built into the integration layer.

***
## Enterprise Service Bus (ESB)

ESB is designed to integrate applications that could not previously work together in flexible and easily changeable ways. Some advantages with ESB: Makes it easy to change or add components. Can provide failover support in case if a component or resource failure. The challenge in the ESB concept is there are no single accepted standard for features or behaviour. It is not designed for frequent iterations.

***
## Data Oriented Integration

We use Sesam as the general name for a Sesam service instance. A given service instance exposes a single API endpoint and user interface. Internally, the service instance consists of configuration for all the pipe definitions, processes to execute the pumps and datasets for the storage of data.

<p>
    <img src="https://github.com/simenjorgensen/training/blob/master/System%20structure.PNG" height="450" 
    width="450"> 

    Diagram showing the Sesam hub as the central component of an architecture connecting to external 
    systems
</p>

All your data, from all your systems, connected together and available as a single shared resource.

A service instance is configured via the API. Configuration in Sesam is quite cool. It is entity based. This means that we can track and understand if the configuration has changed in the same way we understand if any data has changed.

It is data driven, so we can look past the systems, and get what we really want and focus on it. ​ 

Mass collaboration:​ A multitude of data sources connected, thus freeing them from being manually queried at individual level.​ Internally we translate everything to JSON. 

You can read more about this in our [documentation](https://docs.sesam.io/concepts.html#introduction).

***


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





