# Getting started with GDPR

# 1. Table of contents

# 2. Portal setup

## 2.1 Setting up

1. Go to [https://portal.sesam.io](https://portal.sesam.io) and click on sign up.

2. Once you have signed up click on **New GDPR portal**.

3. Fill in your contact and payment information.

4. You will then see your GDPR portal on the dashboard. From here you can add members to your site and administrate your subscription as shown in the picture below. 
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/DashBoard.PNG" width="650" height="370">



5. When inside settings, set **name** of your GDPR portal and add a **description** that will be seen by the data subject. 
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/name_descr_gdpr.png" width="650" height="370">



6. Select **GDPR** in the left column navigator and fill in your domain name.
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/yourcompanydomain.png" width="650" height="370">

The domain name is the internet address (DNS name) where your GDPR data access portal should be available to the users (data subjects in GDPR lingo). You can choose any name you want, as long as it's not already in use by someone else. Your GDPR data access portal will then be available on the web (e.g. https://your-selected-name.sesamdata.com).


7. Click on [Learn more](https://docs.sesam.io/gdpr-data-types-purposes-configuration.html) and download the Excel file. 

![GDPR excel](https://github.com/simenjorgensen/training/blob/master/GDPR_download_excel.gif)



## 2.2 Filling out the Excel template

1. Fill in the **Purposes and Datatypes**. There are examples for you to follow. 
Remember to fill in the contact information for the person responsible for each system. This contact will receive a mail when somebody asks for request. 

2. What you really need to identify your systems, which types of personal data are in those systems and what purposes gives you the right to have the personal data.
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/excel-GDPR%20setup%20data.PNG" width="650" height="370">

## 2.3 Uploading file to portal

1. Navigate to **GDPR** in the left column. 

2. **Upload** the GDPR setup data Excel file after you have filled-in the necessary information. 
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/excel-upload.PNG" width="650" height="370">

## 2.4 Customize your portal

You can customize you portal by **uploading your own logo** if you want to. 
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/yourcompany.png" width="650" height="370">

That's it! Your GDPR portal is all set.
***
# 3. Data access request

## 3.1 Request data

1. **The data subject can now log in** to your portal to request their data.

The URL will be the one you chose in the setup process, for example yourcompany.sesamdata.com

![](https://github.com/simenjorgensen/training/blob/master/GDPR/login-GDPR.PNG)

2. The data subject can log in with their email or phone number. This is a two-factor secure login that requires the subject to confirm a one-time password. **Test logging in yourself!**

3. The data subject can now request their data or ask to be deleted
![](https://github.com/simenjorgensen/training/blob/master/GDPR/Request-for-GDPR_Data.PNG)

## 3.2 Request handling by system owner

1. The **system owners** specified in the GDPR Excel setup will receive an email about the request made by the data subject.
***
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/EmailRequest-for-GDPR_Data.PNG" width="500" height="150">

***
2. **Download** Request template for handling the access request

<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/GDPR-AccessRequest.PNG" width="600" height="350">

3. **Fill in** the Request template for the specific data subject. You can use field names that you find fitting and add as many columns as needed. Then **save** the Excel document.

<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/access-request-gdpr.png" width="670" height="350">

4. **Upload** the filled-in Request template in the portal. The access request is now handled.

5. The data subject will now be informed via email or text message that the data is available.
***
<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/Email_GDPR_result_available_2.PNG" width="600">

***
## 3.3 Data subject can view data and execute their rights
When the data subject logs back in he or she can now **view their data** and **execute all their rights**.

<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/data_exposed.png" width="600" height="420">

- Right of access (art. 15)

- Consent (art. 7)

- Right to be forgotten (art. 17)

- Right to rectification (art. 16)

- Right to data portability (art. 20)

- Breach notification (art. 34)

- Right to object (art. 21)

- Right to not be subject to automated decision-making (art. 22)

- Right to restriction of processing (art. 18)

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

- [salesforce-contact](https://github.com/simenjorgensen/training/blob/master/GDPR/salesforce-contact.json?raw=true)
- [salesforce-eventrelation](https://github.com/simenjorgensen/training/blob/master/GDPR/salesforce-eventrelation.json?raw=true)
- [salesforce-lead](https://github.com/simenjorgensen/training/blob/master/GDPR/salesforce-lead.json?raw=true)
- [salesforce-task](https://github.com/simenjorgensen/training/blob/master/GDPR/salesforce-task.json?raw=true)


## excel
In the excel file  you now have to specify from which dataset the data is pulled. To do this you need to match the **rdf:type** in the pipes with the **TypeID** the excel file. As you can see in the picture below. 

<img src="https://github.com/simenjorgensen/training/blob/master/GDPR/gdpr-automated-setup.png" width="720" height="210">

You also need to specify the identifiers in the Excel file. These identifiers are what connects the data in the datasets and the data subject which is requesting their data. As you can see we have chosen **EmailAddress** in this example, but it could be almost anything. It could also be multiple identifiers separated by comma.


Once you are done with required datasets creation in your GDPR node , you need to follow below steps to complete the automation process.
1. Open in-built pipe **custom-subject-data** and  update this pipe with all your relevant datasets .Here,we are adding four datasets **salesforce-contact** , **salesforce-eventrelation**, **salesforce-lead** and **salesforce-task**.Make sure,pipe should look like below, after updation.

```{
  "_id": "custom-subject-data",
  "type": "pipe",
  "source": {
    "type": "merge",
    "datasets": ["salesforce-contact sc", "salesforce-eventrelation se", "salesforce-lead sl", "salesforce-task st"],
    "equality": [],
    "identity": "first",
    "strategy": "compact",
    "version": 2
  }
}```

2.Now, you can open the one more in-built pipe ** gdpr-subject-data-update ** (make sure, you have removed the "user" filter to see complete list of in-buit pipes).check the output of this pipe and you should see all the entities from all your about four datsets .These entities will eventually goes to data-subject as per his/her request.

3.You are done now ! please make a request using your brand new GDPR portal to see the your related data stored with company.
