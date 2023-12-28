# Remove file versions

**Solution Code**: *RemoveFileVersionAuto*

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
| [All files and items](https://github.com/Barbarur/NovaPoint/wiki/Definitions#all-files-and-items) | **Required<br> Choice**
| [Specific location](https://github.com/Barbarur/NovaPoint/wiki/Definitions#specific-location) | **Required<br> Choice**
| [File server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) | *Optional*\*

## Actions

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Delete all versions | **Required<br> Choice**  | Delete all the versions except the current active one. Versions are deleted completely and not sent to the recycle bin.
| Keep few versions | **Required<br> Choice**  | Number of versions to keep in case not required to delete them all.
| Number of versions to keep | *Optional*\* | Any older version above will be remove.
| Recycle | *Optional*\* | Removed versions will be sent to the recycle bin, if no selected they will be completely deleted.
| Recycle | *Optional*\* | Deleted versions **won't** be sent to the recycle bin.

## How this Solution works

1. Collects the required **Sites**.
2. Collects the required **Libraries**.
5. Collects the required **Files** for each Library.
6. Iterates through each File and **removes** the required **versions**.
7. **Records** the information for each Item/File in a **CSV** file.