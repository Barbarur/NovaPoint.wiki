# Recycle bin report

**Solution Code**: *RecycleBinReport*

## Description

Report of the items in the first and second stage recycle bin of the selected sites.

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Report

| Column Title | Description |
| :--- | :--- |
| SiteUrl | URL of the site holding the recycle bin. |
| ItemId | Object ID of the recycle bin item. |
| ItemTitle | Name of the deleted item. |
| ItemType | Kind of deleted object: `File`, `FileVersion`, `ListItem`, `List`, `Folder`, `Web` or similar. |
| ItemState | Recycle bin stage holding the item: `FirstStageRecycleBin` or `SecondStageRecycleBin`. |
| DateDeleted | Time in UTC when the item was deleted. |
| DeletedByName | Display name of the user who deleted the item. |
| DeletedByEmail | Email of the user who deleted the item. |
| CreatedByName | Display name of the user who created the item. |
| CreatedByEmail | Email of the user who created the item. |
| OriginalLocation | [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) the item was deleted from. |
| SizeMB | Size of the item in Mb. |
| Remarks | Any additional information for extended clarification or errors. |

## Parameters

- [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
- [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
- [Recycle bin items filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPORecycleBinItemParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects recycle bin items.
4. Records the information for each action in a CSV file.

<br>

[![RecycleBinReport 0.8.1](https://img.youtube.com/vi/LxCGtlWtHwI/hqdefault.jpg)](https://youtu.be/LxCGtlWtHwI)
