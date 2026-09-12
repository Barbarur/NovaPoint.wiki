# Files and Items report

**Solution Code**: *ItemReport*

## Description

This report will provide the information for each Item and File.

## Requirements

| API | Delegated | Application |
| :-- | :-- | :-- |
| Microsoft Graph | User.Read | Sites.Read.All
| SharePoint  | AllSites.FullControl | Sites.FullControl.All
| RBAC | SharePoint Admin | NA

## Report

| Column Title | Description |
| :--- | :--- |
| SiteUrl | URL of the site holding the item or file. |
| ListTitle | Title of the library or list holding the item or file. |
| ListType | `DocumentLibrary` for libraries, `GenericList` for item lists. |
| ListServerRelativeUrl | [Server relative URL](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the root folder of the library or list. |
| ItemID | ID of the item or file within its library or list. |
| ItemUniqueID | Object ID of the item or file, unique across the tenant. |
| ItemTitle | File name for files and folders, *Title* column for list items. |
| ItemPath | [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the item or file. |
| ItemType | `File` for files and list items, `Folder` for folders. |
| ItemCreated | Time in UTC when the item or file was created. |
| ItemCreatedBy | Email of the user who created the item or file. |
| ItemModified | Time in UTC of the last modification. |
| ItemModifiedBy | Email of the user who last modified the item or file. |
| ItemVersion | Current version number. |
| ItemVersionsCount | Number of versions kept. |
| ItemSizeMb | Size in Mb of the current version. For a list item, the combined size of its attachments. |
| ItemSizeTotalMB | Size in Mb including all versions. For a list item, the same as `ItemSizeMb`. |
| FileCheckOut | Check-out state of the file. Only filled for files in a document library. |
| Remarks | Any additional information for extended clarification or errors. |

Folders are reported without size or check-out information.

## Parameters

- [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
- [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
- [Library and List filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOListsParameters)
- [Files and Items filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOItemsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the required Lists/Libraries.
4. Collects the required Items/Files.
5. For Items it collects also all the Attachment files in order to measure the size of them.
6. Records the information for each action in a CSV file.
