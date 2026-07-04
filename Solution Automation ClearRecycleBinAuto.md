# Delete items from recycle bin

**Solution Code**: *ClearRecycleBinAuto*

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |


## Parameters

##### [Recycle bin items filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPORecycleBinItemParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)


## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the items from the selected recycle bin stage.
4. Clear the items from the recycle bin
5. Records the information for each action in a CSV file.