## Register the App on Azure AD ##

1. Sign in to the [Azure portal](https://portal.azure.com/).

2. If you have access to multiple tenants, use the Directories + subscriptions filter  in the top menu to switch to the tenant in which you want to register the application.

3. Search for App registrations > New registration.

4. Fill the Register an application form:
   - Enter a display Name for your application.
   - Specify which accounts will be using this application. [It can be modified later if needed](https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-modify-supported-accounts)  
     *This app has been tested using "Accounts in this organizations directory only" But shoul not be a problem to use other types.*
   - At the Redirect URI, Select "Public client.native (mobile & desktop)" and write "http://localhost/" as URI.

[More information regarding app registration](https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)
 
&nbsp; 
 
## Provide permissions to the App ##

1. Search for App registrations > Click on your App. *You should have been redirected already from the previous step though*

2. On the left options click on API permissions

3. Add Permissions > SharePoint > Delegated permissions > Select *AllSites.FullControl* > Add permissions.

4. Grant Admin consent for *Contoso*.

&nbsp; 

## App Settings ##

1. SharePoint Domain: You can see it on your SharePoint Admin Center URL *https://<DOMAIN>-admin.sharepoint.com*

2. Tenant ID: Can be found on your App Registration; Nagivate to Azure AD > App registrations > Click on your App > Overview > **Directory (tenant) ID**

3. Client ID: Can be found on your App Registration; Nagivate to Azure AD > App registrations > Click on your App > Overview > **Application (client) ID**

4. Save Access Token. This is optional. If you use it, remember to *Delete Cache* if you want to use a different account for using the app.

&nbsp; 
