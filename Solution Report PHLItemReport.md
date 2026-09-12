# Preservation Hold Library report

**Solution Code**: *PHLItemReport*

## Description

Report of files in the Preservation Hold Library across the selected sites.

## Requirements

Run the solution with an account with at least *SharePoint Admin* role.

## Report

| Column Title | Description |
| :--- | :--- |
| SiteUrl | URL of the site holding the Preservation Hold Library. |
| ListTitle | Title of the library, always *Preservation Hold Library*. |
| ListType | Base type of the library. |
| ListServerRelativeUrl | [Server relative URL](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the root folder of the library. |
| ItemID | ID of the file within the Preservation Hold Library. |
| ItemName | Name of the file inside the Preservation Hold Library. |
| ItemOriginalName | Name the file had on its original location. |
| ItemType | Always `File`; folders in the Preservation Hold Library are skipped. |
| FileType | File extension. |
| ItemPath | [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the file inside the Preservation Hold Library. |
| ItemOriginalPath | [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) the file had on its original location. |
| ItemCreated | Time in UTC when the file was created. |
| ItemCreatedBy | Email of the user who created the file. |
| ItemModified | Time in UTC of the last modification. |
| ItemModifiedBy | Email of the user who last modified the file. |
| ItemPreserved | Time in UTC when the file was retained in the Preservation Hold Library. |
| ItemVersion | Current version number. |
| ItemVersionsCount | Number of versions kept. |
| ItemSizeMb | Size in Mb of the current version. |
| ItemSizeTotalMB | Size in Mb including all versions. |
| Remarks | Any additional information for extended clarification or errors. |

## Parameters

##### [Preservation Hold Library items](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOPreservationHoldLibraryParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the Preservation Hold Library.
4. Collects the required Items in the PHL.
5. Records the information for each action in a CSV file.
