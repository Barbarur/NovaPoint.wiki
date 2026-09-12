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

##### [Sharing links filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SpoSharingLinksFilter)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

> [!WARNING]
> This *Solution* has no [Report Mode](https://github.com/Barbarur/NovaPoint/wiki/Definitions#report-mode). Every link matching the filter is deleted as soon as the *Solution* runs. Use the [Sharing Links report](https://github.com/Barbarur/NovaPoint/wiki/Solution-Report-SharingLinksReport) with the same filter first to review what would be removed.

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects all SharePoint Groups matching sharing link configuration.
4. Deletes all collected sharing links.
5. Remove account as Site Collection Admin.
6. Records the information for each action in a CSV file.
