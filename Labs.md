## Lab 1

Scope: Get data from a source system – through a pipe – in to a dataset in Sesam.

* Create a new pipe​.
* Use the ```"firebase-person"``` as source.
* Name it "[yourname]-firebase-person".
* Add the transform and copy everything from the source.
* Run pipe and look at dataset.​
​
***

## Lab 2
Scope: Transforming data.

* Create a new pipe​.
* Use the ```"crm-person"``` as source.
* Name it "[yourname]-crm-person".
* Create a new property called "FullName" by using the functions ```"add"``` and ```"concat"```.
* Run pipe and look at dataset.​
​

***
## Lab 3
Scope: Remove and add.

* Create a new pipe.
* Use the source that contains the property "Personalnummer".
* Copy all the properties.
* Remove the property "Personalnummer".
* By using the ```"add"``` function, add a new property called "Birthday" by using the ```"substring"```function.


***
## Lab 4

Scope : Merge multiple datasets in source.​

- Create New pipe , following naming conventions​
- Select source system: system:sesam-node.
- Select provider type: merge prototype.​
- Now list three datasets in the source followed by an alias (e.g. ```"crm-person crm"```, ```"firebase-person fir"``` and ```"azure-person azu"```).
- Use ```"equality"``` to merge the datasets on matching values.
- Set ```"identity"``` to ```"first"```.
- Set ```"version"``` to 2​.
- Add transform​.
- ["copy" , "*"]​.

***

## Lesson 3

Scope : Enhancing the Quality of data ​

- Add transformation to the global pipe​
- Add  global properties​
- Make decisions based on source data​
- Namespaces usage​
- Best Practices​

***

## Lesson 4

Scope : Shaping data based on receiving system.​

- Create new pipe , add source as dataset, add transform​
- Add filter, cleaning, transforming.​
- Add data-structures to match requirements of the receiving system.​
- Hops​
- Store output data in a dataset​

***

## Lesson 5

Scope : Get data from a source system – through a pipe – in to a dataset in Sesam. ​

i. Set up pipe​
- Properties : Blocks  (Source, Transform, Pump)​
- Name the pipe –  ```”<yourname>-<system>-<content>”​```
- Select the source type from template​
- Depending on PK, might have to add transform and ​
```["copy", "*"]```, ​
```["add", "_id", "_S.SOMEID"]```​

ii. Run pipe and look at dataset.​


***

## Lesson 6
​
Scope : Add consents to a pipe with users ​

- Add transformation to the global pipe​
- Add  global properties​
- Make decisions based on source data​
- Namespaces usage​
- Best Practices​

***

## Lesson 7

​Scope : Create a new table in database (if it doesn't exist) when running output pipe ​

- Create new pipe, add source as dataset, transform & SINK.​
- Specify the database schema​
- Look in the docs.​

​
***

## Lesson 8

Scope : Publishing data to Sink [external system/ endpoint]​

- Create new pipe, add source as dataset, transform & SINK.​
- Add timestamps (if needed, if supported)​
- Push data out.​

***
​

​
