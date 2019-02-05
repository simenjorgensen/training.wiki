# SESAM Basic Course.
***

Welcome to Intro to Sesam! This is meant as a basic course and will guide you through what Sesam is, what we do and how it works. 

Sesam is an Integration Platform that uses a unique Datahub approach for collection, connecting and sharing data. The platform is optimized for collecting or receiving data from source systems, transforming data and pushing or providing data to target systems.


***
## Point-to-point

Point-to-point integration is easy to understand and works well for businesses were there are just a few systems involved. As you can see in figure ?? the number of connections increase rapidly when adding systems. There are also the risk that applications might break when changes has been made in another application. More cons:

the lack of reuse is significantly higher as solutions are adopted locally, not globally.​
It only takes one legacy integration point to restrict applications from necessary upgrades, staying current becomes even more challenging.​
customers are handcuffed at both ends when not enough abstraction is built into the integration layer.


## Enterprise Service Bus (ESB)

ESB is designed to integrate applications that could not previously work together in flexible and easily changeable ways. Some advantages with ESB: Makes it easy to change or add components. Can provide failover support in case if a component or resource failure. The challenge in the ESB concept is there are no single accepted standard for features or behavior. It is not designed for frequent iterations.

## Data oriented Integration

Copies all the data in to the systems. It is data driven, so we can look past the systems. Get what we really want and focus on it. ​ Mass collaboration :​ A multitude of data sources connected, thus freeing them from being manually queried at individual level.​ Internally we translate everything to JSON. You can read more about this in our documentation.

Sesam collects raw data from source systems and stores it in datasets.

A golden record is a single, well-defined version of all the data entities in an organizational ecosystem.


## Pipes, sources, datasets and sinks.
Pipes is a key concept in Sesam. A pipe consists of a source, a list of transformations and a sink. In addition every pipe has a pump that is scheduled to run at selected intervals and pull data entities from the source, through the transformations and put the results into the sink. 

Sources are configured to expose data as streams of entities from source systems such as REST APIs and SQL databases. We’ll revisit this later on.

Let’s say you have an external source, for instance an SQL database. The data is piped into a dataset sink, which writes data into your dataset. This dataset consists of entities. Datasets also act as sources and are used as a source for to the transformation. 

Transformations are described using the Data Transformation Language (DTL). It is here you transform your data from many datasets to construct new entities into new datasets. 

For more on this see documentation. 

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
        ["copy", "*"]  //This copies the whole crm-person dataset into the sink
      ]
    }
  }
}
```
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
Explanation:\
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
The ```["copy","*"]``` copies everything from the dataset into the sink.\
The first ```"add"``` creates a new column named ```Type``` that has the value ```customer```.\
The second ```"add"``` creates a new column named ```Firstname``` which is constructed by using the function  concatenate (```"concat"```).\
The third ```"add"``` uses the function ```"lower"``` to make all characters lower case.\
The fourth ```"add"``` uses the function ```"substring"``` to make a substring of the ```"FirstName"```.\
The fifth ```"add"``` uses the function ```"concat"``` to combine the lower cased first name with the last name.\
The ```"remove"``` function removes the selected column. 

Notice the ```"_S.[Column1]"``` and ```"_T.[Column2]"```. The ```_S.``` and ```_T.``` are called variables. There are five built-in variables in the Data Transformation Language. These are ```_S```, ```_T```, ```_P```, ```_B``` and ```_```. They refer to the source entity, the target entity, the parent context, bound endpoint variables and the current value respectively. 

***

## merge
In this next section we will go through how you can merge (join) datasets and the different types of merging in DTL.\
So, why merge?\
Merging gives us an aggregated representation of an object​​. It also gives us the possibility to define a "golden record"​​. Further it gives an option to find reusable properties for an object​​ and grouping of data by concept, without using a canonical data model​.\


### hops

The ```"hops"```function is the same as a left join. The ```"hops"``` function returns all records from the left dataset (A), and the matched records from the right dataset (B). 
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
In this transform we first copy everything from the dataset into the target. To do a ```"hops"``` you first add a now column to the dataset. Then, in that ```"add"``` you call on the ```"hops"``` function. 

## apply-hops

We also have another function called ```"apply-hops"```. This is a combined ```"apply"``` and ```"hops"``` function. You can read more about the ```"apply"``` function here.\

```json
["apply-hops", "order", {
"datasets": ["orders o"],
"where": ["eq", "_S._id", "o.cust_id"]
}]
```
This will retrieve orders from the hops expression and then transform them using the order transformation rule. The output is the transformed order entities.

***


