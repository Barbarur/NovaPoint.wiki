# Libraries and Lists report

**Solution Code**: *ListReport*

## Description

This report will provide the information for each Document Library and Item List, including its versioning settings.


## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Report

| Column Title | Description |
| :--- | :--- |
| SiteUrl | URL of the site holding the library or list. |
| ListTitle | Title of the library or list. |
| ListType | `DocumentLibrary` for libraries, `GenericList` for item lists. |
| ListServerRelativeUrl | [Server relative URL](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the root folder of the library or list. |
| ListId | Object ID of the library or list. |
| Created | Date and time when the library or list was created. |
| LastModified | Last time an item was modified by a user. |
| TotalFileCount | Number of items in the library or list. |
| TotalSizeGb | Total size in Gb, including all versions. Only filled when *Include list size* is selected, see *Parameters*. |
| ContentApproval | Whether content approval is required for submitted items. |
| EnableVersioning | Whether major versioning is enabled. |
| AutomaticExpiration | Whether the library keeps versions under automatic limits. `NA` for item lists. |
| MajorVersionLimit | Number of major versions kept. |
| ExpireAfter | Number of days each version is kept, when the library expires versions after a set time. `NA` otherwise. |
| MinorVersioning | Whether minor (draft) versions are enabled. |
| MinorVersionLimit | Number of major versions for which minor versions are kept. |
| RequireCheckOut | Whether documents have to be checked out before being edited. |
| IrmEmabled | Whether Information Rights Management is enabled. |
| Hidden | Whether the library or list is [hidden](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-hidden-lists). |
| IsSystemList | Whether it is a [system list](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-system-lists). |
| Remarks | Any additional information for extended clarification or errors. |

## Parameters

##### Additional information to include

| Parameter | Type | Definition |
| :-- | :-: | :-- |
| Include list size | *Optional* | Fills the `TotalSizeGb` column with the total size of the library or list, including all versions. It requires an extra call per library or list, so it makes the report slower on tenants with many of them. Left unselected, the column is empty. |

##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
##### [Library and List filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOListsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the required Lists/Libraries.
4. Records the information for each action in a CSV file.