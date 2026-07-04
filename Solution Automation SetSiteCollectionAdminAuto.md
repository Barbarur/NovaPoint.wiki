# Add or Remove user as Admin

**Solution Code**: *SetSiteCollectionAdminAuto*

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Parameters

##### Target user account
| Parameter | Type | Definition |
| :-- | :-: | :-- |
| User UPN | **Required** | User UPN from which you want to modify the Site Collection Admin access. |
| Add as Admin | **Required<br> Choice** | Target user will be added as Site Collection Admin of the selected sites. |
| Remove as Admin | **Required<br> Choice** | Target user will be removed as Site Collection Admin of the selected sites. |
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)


## How this Solution works

1. Collects the required Sites.
2. Add or remove target user as Site Collection Admin
5. Records the information for each action in a CSV file.