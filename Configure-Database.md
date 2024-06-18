> It is important you complete this step **__before__** initial deployment, but **after** you configure Auth0 in your instance of OpenNWTB.
---
Initial database configuration is simple. Go to the [Google Firebase console](https://console.firebase.google.com) and access Cloud Firestore from within your Project. 

## Instructions
*These instructions will complete the configuration necessary to initialize your OpenNWTB instance. You will create a system administrator user in the process.*
1. Create a new **collection** called ```accountDetail```
2. Create a new **document** in the collection with the following fields and values:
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