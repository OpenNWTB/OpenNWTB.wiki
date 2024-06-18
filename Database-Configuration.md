> It is important you complete this step **__before__** initial deployment, but **after** you configure Auth0 in your instance of OpenNWTB.
---
Initial database configuration is simple. Go to the [Google Firebase console](https://console.firebase.google.com) and access Cloud Firestore from within your Project. 

## Initial Setup
*These instructions will complete the configuration necessary to initialize your OpenNWTB instance. You will create a system administrator user in the process.*
1. Create a new **collection** called ```accountDetail```
2. Create a new **document** in the collection with the following fields and values: *The document ID should be using Auto-ID.*
  ```json
  "accountClass (string)": "SYSOP",
  "accountHolderName (array)": [
    "[0] (string)": "YOUR_FIRST_NAME",
    "[1] (string)": "YOUR_LAST_NAME",
  ],
  "accountNumber (string)": "ANY_16-CHARACTER_INTEGER",
  "athenaea (array)": [],
  "auth0UserId": "COPY_FROM_USER_IN_AUTH0_CONSOLE",
  ```
3. Save the document.
---
## Other database configuration
Serverless functions in OpenNWTB will create two additional collections upon first usage by any user: ```athenaeum_data``` and ```athenaeum_roster```. These are required for Athenaeum and Bookmark. The first stores all of the records, the second tracks the databases themselves. Athenaeum IDs are stored in ```athenaeum_roster``` and in ```accountDetail.DOC_ID.athenaea[]```