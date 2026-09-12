# Restore Files from Preservation

**Solution Code**: *RestorePHLItemAuto*

## Description

Copy files from the Preservation Hold Library across the selected sites, to their original location. This _solution_ only supports files and no items.
Metadata from columns won't be copied at this time. Only the file.

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Parameters

##### Actions
| Parameter | Type | Description |
| :-- | :-: | :-- |
| Original location | **Required<br> Choice** | Files will be restored on their original location. Folders will be created if needed. |
| Target location | **Required<br> Choice** | If needed the restoration to take place on a specific folder instead of the original location. |
| Target location path | *Required*\* | [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the target location where files should be restored.<br>*Required when choosing Target location, and only supported when the [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters) targets a single site.* |
##### [Preservation Hold Library items](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOPreservationHoldLibraryParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the Preservation Hold Library.
4. Collects the required Items in the PHL.
5. Make a copy of the file from the PHL in the selected location.
6. Records the information for each action in a CSV file.

## Notes

If choosing to copy the files to a specific location, the solution should target a single site only. 
