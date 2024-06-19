***During initial setup, complete this part of the configuration first.***
OpenNWTB uses Auth0 to facilitate authentication and enable support for FIDO Alliance-compliant passkeys. Configuration and connection with OpenNWTB is simple, and limited to inputting text strings into pre-existing code. These instructions will create this connection.

## Configure your Application
1. Register for a free subscription to [Auth0](https://auth0.com) and configure your ```Tenant.```
2. Create a new Single-Page Web Application [following these guidelines](https://auth0.com/docs/get-started/auth0-overview/create-applications/single-page-web-apps).
3. After creation, navigate to the ```Settings``` tab your Application.
4. Copy and save the following strings from the ```Basic Information``` section. *You'll need them in a moment.*
* Domain
* Client ID
5. In ```Application Properties```, add the link to the OpenNWTB logo so it will display on the log in page.
*By default, the logo is stored at ```https://[YOUR_DOMAIN]/public/img/opennwtb_logo_black.png```*
6. In ```Application URIs```, configure the following URLs. **Ensure you include a trailing slash, or authentication will not work.**:
* ```Allowed Callback URLs```: ```https://[YOUR_DOMAIN]/```
* ```Allowed Logout URLs```: ```https://[YOUR_DOMAIN]/```
* ```Allowed Web Origins```: ```https://[YOUR_DOMAIN]/```
7. Leave all other settings as their default.
8. Save changes.

## User Configuration
1. Navigate to the ```User Management``` tab.
2. Click on your user in the list.
3. In the ```Identity Provider Attributes```, copy and save the ```User Id (user_id)```. You will need this to complete the [Database initial configuration](https://github.com/OpenNWTB/OpenNWTB/wiki/Database-Configuration).

## Connect Auth0 to OpenNWTB
1. In your repository, open ``/public/scripts/auth-module.js`` in your favourite code editor.
2. On line 8 of the file, paste your Auth0 domain from earlier.
3. On line 9 of the file, paste your Auth0 client ID from earlier.
```javascript
// auth-module.js
// [...]
export const initAuth0 = async () => {
  try {
    auth0Client = await auth0.createAuth0Client({
        domain: "[YOUR_AUTH0_DOMAIN_HERE]",
        clientId: "[YOUR_AUTH0_CLIENT_ID_HERE]",
        authorizationParams: {
            redirect_uri: window.location.origin + "/",
        },
        useRefreshTokens: true,
        cacheLocation: "localstorage",
    });

    return auth0Client;
  } catch (error) {
        console.error("Error initializing Auth0:", error);
        throw error;
  }
};
// [...]
```
4. Save the file.
5. Commit the changes to GitHub.

