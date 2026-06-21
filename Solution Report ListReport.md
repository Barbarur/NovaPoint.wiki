# Libraries and Lists report

**Solution Code**: *ListReport*

## Description

This report will provide the below information for each Item and File:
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

## Requirements

Run the solution with and account with at least *SharePoint Admin* role.

## Parameters

- [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
- [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
- [Library and List filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOListsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the required Lists/Libraries.
4. Records the information for each action in a CSV file.