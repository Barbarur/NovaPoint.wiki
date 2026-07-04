# Remove Files from Preservation

**Solution Code**: *RemovePHLItemAuto*

## Description

Delete files from the Preservation Hold Library across the selected sites.

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

*Target sites should be excluded from the retention policy applied on them.*

## Parameters

##### Actions
| Parameter | Type | Description |
| :-- | :-: | :-- |
| Delete | **Required<br> Choice** | Files will be hard deleted from the target sites. |
| Recycle | **Required<br> Choice** | Files will be sent to the recycle bin of the target sites. |
##### [Preservation Hold Library items](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOPreservationHoldLibraryParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the Preservation Hold Library.
4. Delete/Recycle the required Items in the PHL.
5. Records the information for each action in a CSV file.
