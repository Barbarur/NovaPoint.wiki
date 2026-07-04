# Remove Sharing Links

**Solution Code**: *RemoveSharingLinksAuto*

## Description

Deletes all the Sharing Links from the target sites.

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Parameters

##### [Report Mode](https://github.com/Barbarur/NovaPoint/wiki/Definitions#report-mode)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects all SharePoint Groups matching sharing link configuration.
4. Deletes all collected sharing links.
5. Remove account as Site Collection Admin.
6. Records the information for each action in a CSV file.
