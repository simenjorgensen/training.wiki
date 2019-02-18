## Getting started

### Sign up

1. Go to https://portal.sesam.io/ and click on sign up.



2. Once you've signed up you'll see this page.
<img src="https://github.com/simenjorgensen/training/blob/master/dashboard%20view.PNG" height="200" width="650"> 

3. Click on Request private trail.

4. Once you get the access from the Sesam team you'll get your own Dev Node card in the Dashboard. 

### Import data

1. The first thing you need to do is to download the Training Node - config.json file from HERE.

2. Go into you Dev Node. Click on Datahub in the left menu, and select the **Tools** tab.

<img src="https://github.com/simenjorgensen/training/blob/master/importdata.png" height="290" width="650"> 

3. Upload the file. Remember to check the box "Force upload (ignore validation errors)".
Because the data is password encrypted we need to work around that. Go to **Variables** tab and paste the code below inside the curly brackets.
```json
  "azure-person:original-or-hardcoded": "hardcoded",
  "crm-person:original-or-hardcoded": "hardcoded",
  "firebase-person:original-or-hardcoded": "hardcoded"
```


<img src="https://github.com/simenjorgensen/training/blob/master/CreateDatasets.png" height="370" width="700"> 



## Transform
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



***

## SQL table to CSV file

In this next chapter we will walk you through the steps of using a SQL database as a source and create a CSV endpoint. First, if you don't have access to a SQL server you can sign up at [ElephantSQL](https://elephantsql.com) and select free trail. 

Once you've set up you account click on details in the left menu. It should look like this:
<img src="https://github.com/simenjorgensen/training/blob/master/Elephant_SQL.png" height="400" width="600"> 

Now you are ready to create a new system. In [Sesam](https://portal.sesam.io/) go to **Systems** and select **New system**. In the **Choose template** select ```postgresql prototype``` (Because we're using ElephantSQL. Will be different for other sources). 

To fill inn the ```"database"```, ```"host"```, ```"password"``` and ```"username"``` go to your ElephantSQL and select details. From the figure above you'll see that you have the **Server**, **User & Default database** and **Password**. 

In the ```"_id"``` you'll create the name of the system (the same as creating a pipe). 
- ```"type"```: "system:postgresql" 
- ```"database"```: **User & Default database** 
- ```"host"```: **Server**
- ```"password"```: **Password**
- ```"username"```: **User & Default database**

<img src="https://github.com/simenjorgensen/training/blob/master/new_system2.png" height="400" width="600">

As you can see we are using secrets for the database, password and username. To do this go into the **Secrets** tab, click **Add secret**, give it a name (e.g. "password" for the password and "username" for the username) and paste the values from ElephantSQL. Read more about secrets [here](https://docs.sesam.io/security.html).
