# Libraries and Lists report

**Solution Code**: *ListReport*

## Description

This report will provide the information for each Item and File.


## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Report

- SiteURL
- ListType
- ListDefaultViewUrl
- ListID
- Created
- LastModifiedDate
- ItemCount
- MajorVersioning
- MajorVersionLimit
- MinorVersioning
- MinorVersionLimit
- IRM_Emabled
- Rquest_ForceCheckout
- Remarks

## Parameters

- [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
- [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
- [Library and List filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOListsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the required Lists/Libraries.
4. Records the information for each action in a CSV file.