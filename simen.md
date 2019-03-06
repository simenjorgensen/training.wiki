## Getting started with GDPR

### Setting up the portal

1. Go to [https://portal.sesam.io](https://portal.sesam.io) and click on sign up.

2. Once you have signed up click on **New GDPR portal**.

3. Fill in your contact and payment information.

4. You will then see your GDPR portal on the dashboard. From here you can add members to your site and administrate your subscription as shown in the pictures below. 
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/DashBoard.PNG" width="650" height="370">



5. When inside settings, set **name** of your GDPR portal and add a **description** that will be sees by the data subject. 
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/name_descr_gdpr.png" width="650" height="370">



6. Select **GDPR** in the left column navigator and fill in your domain name.
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/GDPR-setup.PNG" width="650" height="370">

7. Click on [Learn more](https://docs.sesam.io/gdpr-data-types-purposes-configuration.html) and download the Excel file. 

![GDPR excel](https://github.com/simenjorgensen/training/blob/master/GDPR_download_excel.gif)



### Filling out the Excel template

1. Fill in the **Purposes and Datatypes**. There are examples for you to follow. 
Remember to fill in the contact information for the person responsible for each system. This contact will receive a mail when somebody asks for request. 

2. What you really need to identify your systems, which types of personal data are in those systems and what purposes gives you the right to have the personal data.
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/excel-GDPR%20setup%20data.PNG" width="650" height="370">

### Uploading file to portal

1. Navigate to **GDPR** in the left column. 

2. **Upload** the GDPR setup data Excel file after you have filled inn the necessary information. 
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/excel-upload.PNG" width="650" height="370">

### Customize your portal

You can customize you portal by **uploading your own logo** if you want to. 
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/excel-GDPR%20setup%20data.PNG" width="650" height="370">

That's it! Your GDPR portal is all set.


***
***
***

![testgif](https://gfycat.com/ElegantJovialAmericanalligator)


First you need to sign up on [Docker](www.docker.com) and create a new repository.

<img src="https://github.com/simenjorgensen/training/blob/master/Docker__repo.png" height="400" width="650"> 

Then [download](https://www.docker.com/get-started) docker desktop. 

You now need to download Python. Here we're using Python 3.6 but you can use any version after 3.5.
Then install pip and flask. If you need help with this, just follow the instructions [here](https://docs.sesam.io/overview.html#getting-started).

<img src="https://github.com/simenjorgensen/training/blob/master/flaskInstall.PNG" height="400" width="650"> 

Now you are ready to create the microservice.

Create a new project in Pycharm (or whatever text editor you prefer). This tutorial will be using Pycharm. 
Name your project “Demo_MicroserviceProject”.

Inside your Demo_MicroserviceProject folder create a new text file called Dockerfile and paste:
Then create a new folder called service inside your project.

<img src="https://github.com/simenjorgensen/training/blob/master/MSproject.PNG" height="400" width="650"> 

Inside the service folder create a text file called requirements.txt and the python script called Demo_Microservice. Inside requirements paste:
Inside the python file paste: 

<https://github.com/simenjorgensen/training/blob/master/DemoService.PNG" height="400" width="650"> 

Create an image of the microservice
```docker build -t <docker_username>/<your_repository_name>:<tagname> .```

To check that the you have created image:
``docker images```


To test you image locally you can run it in command line/terminal.
Next we'll need to run the image to create the container. 
```docker run -p <local_port>:<container_port> <docker_username>/<your_repository_name>:<tagname>```

Set ```<local_port>``` to 5000 and the ```<container_port>``` should be the same as the you expose in the Dockerfile. 

Then to check you can either go to the url in the browser or do:
```curl -v http://localhost:5000/api/orders``` in terminal


Then we need to push the in to the repository:
```docker push <docker_username>/<your_repository_name>:<tagname>```

Go to docker.com and check that you can see the tagname in you repository

<img src="https://github.com/simenjorgensen/training/blob/master/docker_push.png" height="400" width="650"> 


Now we need to spin up the container in our Sesam node.

Create a new system in your node. Choose ```microservice prototype``` as template. Give it a proper name. 
Inside the ```"docker"``` write 
```json
"docker": {
    "image": "<docker_username>/<your_repository_name>:<tagname>",
    "port":5000
}
```

<img src="https://github.com/simenjorgensen/training/blob/master/systemconfigms.PNG" height="400" width="650"> 

Save it and click on **Status**. Click **Pull and request**, then **Refresh** and **Check health**. You can also hit **Refresh** in the **log** so you see that it's running as it should. 

<img src="https://github.com/simenjorgensen/training/blob/master/ms-sytemstatus.PNG" height="400" width="650"> 

Then create a new pipe

<img src="https://github.com/simenjorgensen/training/blob/master/pipe-orders-ms.PNG" height="400" width="650"> 

<img src="https://github.com/simenjorgensen/training/blob/master/pipe-orders-ms-output.PNG" height="400" width="650"> 


***
***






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

### Using secrets

<img src="https://github.com/simenjorgensen/training/blob/master/new_system2.png" height="400" width="600">

As you can see we are using secrets for the database, password and username. To do this go into the **Secrets** tab, click **Add secret**, give it a name (e.g. "password" for the password and "username" for the username) and paste the values from ElephantSQL. Read more about secrets [here](https://docs.sesam.io/security.html).

### Creating a table in the database

Until now your database has been empty. If you are not familiar with SQL do not worry. We have created some sample data for you. In ElephantSQL, click on **Browser** in the left menu. 

<img src="https://github.com/simenjorgensen/training/blob/master/elephantQuery.png" height="150" width="700">

1. Copy/paste:
```
CREATE TABLE EmployeeTable (
id SERIAL PRIMARY KEY,
firstname varchar(40),
lastname varchar(40),
DateOfBirth varchar(10),
Address varchar(40),
Sallary int,
Department varchar(40)
);
```
Then click on **Execute**.

2. Copy/paste:
```
INSERT INTO EmployeeTable (id, firstname ,lastname ,DateOfBirth ,address,Sallary,Department)
VALUES (1,'Larry','Johnson','27-05-1989','Country road 1',58000,'Sales'),
(2,'Mike', 'Jensen','05-27-1989','Upper street 3',62000, 'Marketing'),
(3,'Hannah', 'Jackson','10-12-1982','East road 5',60000,'Production'),
(4,'Phillip', 'Blackstone','08-02-1978','Sourt Street 23',49000,'Sales'),
(5,'Otto', 'Greene','03-20-1969','North street 65',48000,'HR'),
(6,'Siri', 'Stone','03-05-1989','Middle street 5',62000, 'Marketing'),
(7,'Olav', 'Olsen','11-30-1989','Down street 2',54000, 'Accounting');
```

Then click on **Execute**. We have now created a sample table with some properties with values. 

Head back to your Dev node. Now you can create a new pipe that pulls this table from the database. 

<img src="https://github.com/simenjorgensen/training/blob/master/new-pipe-db.png" height="400" width="500">




<img src="https://github.com/simenjorgensen/training/blob/master/csv-sink.png" height="400" width="500">
Click **Download**. Open a new Excel document. Go to **Data** then select **From text**. Find the CSV-file and click **Get Data**.

Select as shown in figures below:
<img src="https://github.com/simenjorgensen/training/blob/master/csv-test.png" height="400" width="500">
<img src="https://github.com/simenjorgensen/training/blob/master/csv-test2.png" height="400" width="500">
***
***





