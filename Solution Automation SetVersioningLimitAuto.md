# Set versioning limit

**Solution Code**: *SetVersioningLimitAuto*

## Requirements

Run the solution with and account with access to *SharePoint Admin Center*.

## Parameters

| Parameter | Type |
| :--- | :---: |
| [Report Mode](https://github.com/Barbarur/NovaPoint/wiki/Definitions#report-mode) | *Optional*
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

## Actions

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Library major versioning limit | **Required** | Number of major versioning limit to set for the Document Libraries.
| Library major versioning limit | **Required** | Number of draft versioning limit to set for the Document Libraries.
| Library major versioning limit | **Required** | Number of major versioning limit to set for the Item Lists.

## How this Solution works

1. Collects the required **Sites**.
2. Collects the required **Lists/Libraries**.
3. Set the versioning limits for each library and list.
4. 7. **Records** the information for each Item/File in a **CSV** file.