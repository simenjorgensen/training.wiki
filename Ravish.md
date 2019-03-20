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
## 3.3 Automation of GDPR data
Once you are done with required datasets creation in your GDPR node , you need to follow below steps to complete the automation process.
1. Open in-built pipe **custom-subject-data** and  update this pipe with all your relevant datasets .Here,we are adding four datasets **salesforce-contact** , **salesforce-eventrelation**, **salesforce-lead** and **salesforce-task**.Make sure,pipe should look like below, after updation.

```json{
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
}
```

2.Now, you can open the one more in-built pipe **gdpr-subject-data-update** (make sure, you have removed the "user" filter to see complete list of in-buit pipes).check the output of this pipe and you should see all the entities from all your about four datsets .These entities will eventually goes to data-subject as per his/her request.

3.You are done now ! please make a request using your brand new GDPR portal to see the your related data stored with company.


**********************
### Working with "Related" data type levels:
1. Until now , we are able to fetch data based on "Personal" data type level for corresponding identifier.
Now, we will see , how does any related data also gets fetch using  "Related" data type level.
To test this functionality , we have now added new row for "Related" data type level in our excel sheet as showing below.

2. Save this excel file and upload to sesam GDPR node.

3. Create the new pipe for "Related" level called **salesforce-attendee** in GDPR node and add this data set entry info to pre-built pipe **custom-subject-data**.
```json
{
  "_id": "custom-subject-data",
  "type": "pipe",
  "source": {
    "type": "merge",
    "datasets": ["salesforce-contact sc", "salesforce-eventrelation se", "salesforce-lead sl", "salesforce-task st", "salesforce-attendee sa"],
    "equality": [],
    "identity": "first",
    "strategy": "compact",
    "version": 2
  }
}
```
4. That's it. you can now make the request and will be able to see the all the personal data as well as related data.
																																																																																																																																																																																																																																																																																																															
### GDPR unstructured data handling
As of now, we were working with "structured" data however it is not going to be always structured in real world. Fortunately ,Sesam GDPR node also supports handling of  GDPR unstructured data. Go to 
[GDPR unstructured data support](https://docs.sesam.io/gdpr-platform-developer-docs.html#gdpr-unstructured-data) to know more about this. 




JWT 👍 
eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpYXQiOjE1NTMxMTQ1NDIuNjE2NzMsImV4cCI6MTU4NDczNjg5OCwidXNlcl9pZCI6ImF1dGgwfDVjNTk2YzQwNzYzYmYxNDhlMWVjMGIxMiIsInVzZXJfcHJvZmlsZSI6eyJlbWFpbCI6InJhdmlzaC5yYW5qYW5Ac2VzYW0uaW8iLCJuYW1lIjoiUmF2aXNoIFJhbmphbiIsInBpY3R1cmUiOiJodHRwczovL3MuZ3JhdmF0YXIuY29tL2F2YXRhci8wODZhNjg4ZTBiZjM3NWE1NWFiMzhmZDNiYzJkZGZlZj9zPTQ4MCZyPXBnJmQ9aHR0cHMlM0ElMkYlMkZjZG4uYXV0aDAuY29tJTJGYXZhdGFycyUyRnJyLnBuZyJ9LCJ1c2VyX3ByaW5jaXBhbCI6Imdyb3VwOkV2ZXJ5b25lIiwicHJpbmNpcGFscyI6eyJiNGRkMDQ1Mi1iZTdkLTRjMDItODc2NC1jNWQ5YzJlZjc3MzciOlsiZ3JvdXA6QWRtaW4iXX0sImFwaV90b2tlbl9pZCI6Ijg2MWI4NzEwLTZkOWYtNDUzZC1hNTA2LTVjMDFlN2QzYTA3ZSJ9.Lp5OcUj2hxxVVRmge4lmK9jNdMMN_riBI19XHdkpCM6n6rJGWkokYfXiVkDjhxDH-ynmt_hf2IyyKgD7EyWVDK29BDMlh-fwQ7T6aycOqAsMKJsDcdJz67bk8kaoRYXwQiDnhboWYBzDi_F9Ma9mDqG-pQoAXEBXF_pyH2-ApNTBzJl10JDucPxioYRuS-R1hWUUUm5K5jq9DwsrqsOHWvYtWrf5u-_AhmGwQkfpblBuYdfcoOnsiaCtzN57XNJK1pNKUkUvMqa7J01iD4XtLbRmAnVTKQ5xtPb5G3S91EN_37uuCJQDY6xN-_X6BMiwSTm14gq-WuDpto3393fDJQ
