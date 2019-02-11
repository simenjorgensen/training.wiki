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

