# Files and Items report

**Solution Code**: *ItemReport*

## Requirements

Run the solution with and account with access to *SharePoint Admin Center*.

<br>

## Parameters

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Admin UPN | **Required** | Global Admin or SharePoint Admin UPN used to authenticate while running the solution.<br> It will be added as Site Collection Administrator in order to perform the changes on each Site. |
| Remove Admin | *Optional* | It removes the above user UPN as Site Collection Administrator from each site collection |
| All Sites | **Required<br> Choice** | The solution will include all Sites as per filters below
| Include OneDrive | *Optional* | Includes all OneDrive Sites in the Tenant |
| Include Sites | *Optional* | Includes all SharePoint Site Collections in the Tenant |
| Only Teams Sites | *Optional* | It only includes SharePoint Team Site collections connected to a MS365 Group <br> It cannot be combined if OneDrive are included |
| Single Site | **Required<br> Choice** | Includes only one Site on the solution
| Site URL | *Optional*\* | Site URL of the single site to include on the solution
| Include Subsites | *Optional* | Includes all subsites and their children
| All Libraries and Lists | **Required<br> Choice** | The Solution will include all Libraries and Lists as per filters below |
| Include hidden lists | *Optional* | Includes the [Hidden Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#hidden-lists)
| Include system lists | *Optional* | Includes the [System Lists](hhttps://github.com/Barbarur/NovaPoint/wiki/Definitions#system-lists)
| Single library or list | **Required<br> Choice** | The _Solution_ will include a single library only
| Library or List title | *Optional*\* | Name of the list to be identified by the solution.
| All files and items | **Required<br> Choice** | The _Solution_ will include all the files in the libraries and items on the lists.
| Relative path | **Required<br> Choice** | The _Solution_ will include only files matching the specific relative path below.
| Relative URL | *Optional*\* | Relative URL pointing to the specific location where to limit the _Solution_.

<br>

## How this Solution works

1. Collects the required **Sites**.
2. Collects the required **Lists/Libraries**.
5. Collects the required **Items/Files** for each Library.
6. For Items it collects also the all the **Attachment** files in order to measure the size of them.
7. **Records** the information for each Item/File in a **CSV** file.
