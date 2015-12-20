### DASH Management Portal ###

Every DASH service deployed to Azure includes a separate web application available on port 8080 that is the Management Portal. It is a *Single Page Application (SPA)* that interacts with the [Managment API](./dash-management-api) to perform the following functions:

- Manage configuration for the Dash service
- Provision storage accounts that are utilized by the Dash service
- Update the software version
- (Future) Monitor the status of the service
- (Future) Analyze throughput, capacity and other metrics for the storage endpoint

### Accessing the Management Portal ###

The Management Portal is a separate endpoint on the Dash service. It may be accessed via the URL; http(s)://mydashservice.cloudapp.net**:8080**/. Note that if you deployed the Dash package featuring a HTTPS endpoint, the portal is ONLY available via HTTPS. 

![](./management-portal-page-index.png)

### Signing Into the Portal ###

The Management Portal is protected by *Azure Active Directory* as the cloud identity provider. Users must have a valid AAD user account as well as being a co-administrator to the Azure subscription where the Dash service is deployed.

This article - [Configure Authentication for Management API](./Configure-Authentication-for-Management-API) fully describes the steps to configure AAD for authentication to the Dash Management Portal.

To sign in, click the 'Login' link in the top-right corner of the page. Enter your AAD credentials. After successful login you will be returned back to this page with your *User Principal Name* (email address) displayed.

AAD offers the ability to have *Single Sign On (SSO)*. If you are already logged into another application in another browser window/tab (eg. The Azure Portal) you will be automatically logged into the Dash Management Portal using that same identity and you will not have to re-enter your credentials.

To sign out of the application, click the drop-down control in the top-right corner that displays your email address. Click the 'Logout' link from the drop-down to have all user access removed from the current session.

### Configuration Section ###

Click the 'Configuration' link in the top navbar to view and update the configuration for the Dash service. If you have not already logged into the application at this point you will be prompted to login now.