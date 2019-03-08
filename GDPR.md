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



```json
{
  "_id": "salesforce-contact",
  "type": "pipe",
  "source": {
    "type": "embedded",
    "entities": [{
      "_id": "0",
      "EmailAddress": "pal.a@bouvet.no",
      "SSN": 44434333333,
      "Username": "hallohallo",
      "phone_number": 2343462
    }, {
      "_id": "1",
      "EmailAddress": "ravish.ranjan@bouvet.no",
      "SSN": 32222222,
      "Username": "hadethadet",
      "phone_number": 77373563
    }, {
      "_id": "2",
      "EmailAddress": "simen.jorgensen@bouvet.no",
      "SSN": 1111111111,
      "Username": "heihei",
      "phone_number": 8633773773
    }]
  },
  "transform": {
    "type": "dtl",
    "rules": {
      "default": [
        ["copy", "*"],
        ["add", "rdf:type",
          ["ni", "salesforce", "lead"]
        ]
      ]
    }
  },
  "pump": {
    "cron_expression": "0 0 1 1 ?"
  },
  "metadata": {
    "tags": ["lead", "embedded"]
  }
}
```