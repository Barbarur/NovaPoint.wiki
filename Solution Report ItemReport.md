# Files and Items report

**Solution Code**: *ItemReport*

## Description

This report will provide the below information for each Item and File:
- SiteUrl
- ListTitle
- ListType
- ItemID 
- ItemName
- ItemPath
- ItemType
- ItemCreated
- ItemCreatedBy
- ItemModified
- ItemModifiedBy
- ItemVersion
- ItemVersionsCount
- ItemSizeMb
- ItemSizeTotalMB
- Remarks

<br>

## Requirements

Run the solution with and account with access to *SharePoint Admin Center*.

<br>

## Parameters


| Parameter | Type |
| :--- | :---: |
| [Admin UPN](https://github.com/Barbarur/NovaPoint/wiki/Definitions#admin-upn) | **Required**
| [Remove Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions#remove-admin) | *Optional*
| [All Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#all-sites) | **Required<br> Choice**
| [Include OneDrive](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-onedrive) | *Optional*
| [Include Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-sites) | *Optional*
| [Only Teams Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#only-teams-sites) | *Optional*
| [Single Site](https://github.com/Barbarur/NovaPoint/wiki/Definitions#single-site) | **Required<br> Choice**
| [Site URL](https://github.com/Barbarur/NovaPoint/wiki/Definitions#site-url) | *Required*\*
| [Include Subsites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-subsites) | *Optional*
| [All Libraries and Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#all-libraries-and-Lists) | **Required<br> Choice**
| [Include hidden lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-hidden-lists) | *Optional*
| [Include system lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-system-lists) | *Optional*
| [Single library or list](https://github.com/Barbarur/NovaPoint/wiki/Definitions#single-library-or-list) | **Required<br> Choice**
| [Library or List title](https://github.com/Barbarur/NovaPoint/wiki/Definitions#library-or-list-title) | *Requited*\*
| [All files and items](https://github.com/Barbarur/NovaPoint/wiki/Definitions#all-files-and-items) | **Required<br> Choice**
| [Specific location](https://github.com/Barbarur/NovaPoint/wiki/Definitions#specific-location) | **Required<br> Choice**
| [File server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) | *Optional*\*

## How this Solution works

1. Collects the required **Sites**.
2. Collects the required **Lists/Libraries**.
5. Collects the required **Items/Files** for each Library.
6. For Items it collects also the all the **Attachment** files in order to measure the size of them.
7. **Records** the information for each Item/File in a **CSV** file.
