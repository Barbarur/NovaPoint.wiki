# Remove user from Site

**Solution Code**: *RemoveSiteUserAuto*

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Parameters

##### [Users and groups](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOSiteUserParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Check if the user is on the User list of the site.
4. If the user is found on the site, the account will be removed from site users list.
5. Records the information for each action in a CSV file.
