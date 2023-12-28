# Restore items from the recycle bin

**Solution Code**: *RestoreRecycleBinAuto*

## Requirements

Run the solution with and account with access to *SharePoint Admin Center*.

## Parameters

| Parameter | Type |
| :--- | :---: |
|  [Admin UPN](https://github.com/Barbarur/NovaPoint/wiki/Definitions#admin-upn) | **Required**
| [Remove Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions#remove-admin) | *Optional*
| [All Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#all-sites) | **Required<br> Choice**
| [Include OneDrive](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-onedrive) | *Optional*
| [Include Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-sites) | *Optional*
| [Only Teams Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#only-teams-sites) | *Optional*
| [Single Site](https://github.com/Barbarur/NovaPoint/wiki/Definitions#single-site) | **Required<br> Choice**
| [Site URL](https://github.com/Barbarur/NovaPoint/wiki/Definitions#site-url) | *Required*\*
| [Include Subsites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-subsites) | *Optional*
| All items | **Required<br> Choice**
| Filter items | **Required<br> Choice**
| [First Stage](https://github.com/Barbarur/NovaPoint/wiki/Definitions#first-stage) | **Required<br> Choice**
| [Second Stage](https://github.com/Barbarur/NovaPoint/wiki/Definitions#second-stage) | **Required<br> Choice**
| [Deleted After](https://github.com/Barbarur/NovaPoint/wiki/Definitions#deleted-after) | *Optional*
| [Deleted Before](https://github.com/Barbarur/NovaPoint/wiki/Definitions#deleted-before) | *Optional*
| [Deleted By Email](https://github.com/Barbarur/NovaPoint/wiki/Definitions#deleted-by-email) | *Optional*
| [Original Location](https://github.com/Barbarur/NovaPoint/wiki/Definitions#original-location) | *Optional*
| [File Size Mb](https://github.com/Barbarur/NovaPoint/wiki/Definitions#size-mb) | *Optional*
| [File Size above](https://github.com/Barbarur/NovaPoint/wiki/Definitions#file-size-above) | *Required*\*
| [File Size below](https://github.com/Barbarur/NovaPoint/wiki/Definitions#file-size-below) | *Required*\*

## Actions when conflict

Action to be taken when a file or folder with same name exists on the original location.

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Do nothing | **Required<br> Choice** | The File/Folder will be left on the recycle bin.
| Rename original | **Required<br> Choice** | The File/Folder on the original location will be renamed and try to restore again the file/folder from the recycle bin.

## How this Solution works

1. Collects the required **Sites**.
2. Collects the items from the selected recycle bin stage.
5. Try to restore items from recycle bin.
6. If File or Folder with same name exists on the original location:
	1. File/Folder on the original location can be renamed and try to restore file/folder from the recycle bin.
	2. Leave the file/folder in the recycle bin.
8. **Records** the information for each action in a **CSV** file.

The rename action is only supported for Files and Folders. Meanwhile List Items have no issue on having the same name, so restoration won't have such naming conflicts. Other objects such as List, Libraries and Subsites are not supported at the moment.