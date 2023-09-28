# Remove file versions

**Solution Code**: *ItemReport*

## Requirements

Run the solution with and account with access to *SharePoint Admin Center*.

<br>

## Parameters

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Report Mode | *Optional* | The *Solution* won't make any changes on the but a report will be created with the changes that would had performed. |
| Admin UPN | **Required** | Global Admin or SharePoint Admin UPN used to authenticate while running the solution.<br> It will be added as Site Collection Administrator in order to perform the changes on each Site. |
| Remove Admin | *Optional* | It removes the above user UPN as Site Collection Administrator from each site collection |
| All Sites | **Choice** | The solution will include all Sites as per filters below
| Include OneDrive | *Optional* | Includes all OneDrive Sites in the Tenant |
| Include Sites | *Optional* | Includes all SharePoint Site Collections in the Tenant |
| Only Teams Sites | *Optional* | It only includes SharePoint Team Site collections connected to a MS365 Group <br> It cannot be combined if OneDrive are included |
| Single Site | **Choice** | Includes only one Site on the solution
| Site URL | *Optional* | Site URL of the single site to include on the solution
| Include Subsites | *Optional* | Includes all subsites and their children
| All Libraries and Lists | **Choice** | The Solution will include all Libraries and Lists as per filters below |
| Include hidden lists | *Optional* | Includes the [Hidden Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#hidden-lists)
| Include system lists | *Optional* | Includes the [System Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#hidden-lists)
| Single library or list | Choice | The _Solution_ will include a single library only
| Library or List title | *Optional* | Name of the list to be identified by the solution
| All files and items | **Choice** | The _Solution_ will include all the files in the libraries and items on the lists.
| Specific Location | *Optional* | The _Solution_ will include only files matching the specific relative path below.
| Delete all versions | **Choice** | Delete all the versions except the current active one. Versions are deleted completely and not sent to the recycle bin.
| Keep few versions | **Choice** | Number of versions to keep in case not required to delete them all.
| Number of versions to keep | *Optional*\* | Any older version above will be remove.
| Recycle | *Optional*\* | Removed versions will be sent to the recycle bin, if no selected they will be completely deleted.
| Recycle | *Optional*\* | Deleted versions **won't** be sent to the recycle bin.

<br>

## How this Solution works

1. Collects the required **Sites**.
2. Collects the required **Libraries**.
5. Collects the required **Files** for each Library.
6. Iterates through each File and **removes** the required **versions**.
7. **Records** the information for each Item/File in a **CSV** file.