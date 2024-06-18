## Initial Setup
   
***Complete this step __before__ deploying, but after Auth0 is configured in the management console and in your repository.***
   
Initial database configuration is simple. Go to the [Google Firebase console](https://console.firebase.google.com) and access Cloud Firestore from within your Project. *These instructions will complete the configuration necessary to initialize your OpenNWTB instance. You will create a system administrator user in the process.*
   
1. Create a new ```collection``` with a ```collection ID``` of ```accountDetail```
2. Create a new ```document``` with an automatic ```document ID``` in the ```accountDetail``` collection. Within it, create the following fields. Create each field with the relevant key, data type and value as indicated below. 
  ```json
  "accountClass (string)": "SYSOP",
  "accountHolderName (array)": [
    "[0] (string)": "YOUR_FIRST_NAME",
    "[1] (string)": "YOUR_LAST_NAME",
  ],
  "accountNumber (string)": "ANY_16-CHARACTER_INTEGER",
  "athenaea (array)": [],
  "auth0UserId": "YOUR_AUTH0_USER_ID_FROM_AUTH0_CONFIGURATION_INSTRUCTIONS",
  ```
3. Save the document.

## Service account configuration
1. Navigate to ```Service Accounts``` tab in ```Project Settings``` in your Firebase project.
2. Under ```Firebase Admin SDK``` click ```Generate new private key```.
3. Copy the downloaded file into your GitHub repository and save it as ```firebase.json``` in ```/netlify/functions/```. *Ensure the file name is as shown here or serverless will not work.*
4. Save the file and commit the changes to GitHub.
---
## Other database configuration
Serverless functions in OpenNWTB will create two additional collections upon first usage by any user: ```athenaeum_data``` and ```athenaeum_roster```. These are required for Athenaeum and Bookmark. The first stores all of the records, the second tracks the databases themselves. Athenaeum IDs are stored in ```athenaeum_roster``` and in ```accountDetail.DOC_ID.athenaea[]```