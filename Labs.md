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

Scope: Merge multiple datasets in source.​

- Create New pipe , following naming conventions​
- Select source system: system:sesam-node.
- Select provider type: merge prototype.​
- Now list three datasets in the source followed by an alias (e.g. ```"crm-person crm"```, ```"firebase-person fir"``` and ```"azure-person azu"```).
- Use ```"equality"``` to merge the datasets on matching values.
- Set ```"identity"``` to ```"first"```.
- Set ```"version"``` to 2​.
- Add transform​.
- ```["copy" , "*"]```​.
***

## Lab 5

Scope: Hops

* Create new pipe. 
* Select the dataset from Lab 4 as source. 
* ```["copy" , "*"]```.
* Add the property "kommunenavn" from "difi-postnummer" by using ```"hops"```.
***

## Lab 6

Scope: Apply-hops

* Create new pipe. 
* Select the dataset from Lab 5 as source. 
* ```["copy" , "*"]```.
* Add the property "poststed" from "difi-postnummer" by using ```"apply-hops"```.

***

## Lab 7

Scope: Enhancing the Quality of data 

* Create new pipe.
* Select the properties you want in output dataset. 

***

## Lab 8

Scope : Publishing data to Sink [external system/ endpoint]​

* Create new pipe, add source as dataset, transform & SINK.​
* Add timestamps (if needed, if supported)​
* Push data out.​
* Look in the "store-crm-endpoint" pipe and documentation for help.

***
​
For more exercises click [here]()
​
