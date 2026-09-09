# Parameters Files and Items filter

| Parameter | Type | Definition |
| :-- | :-: | :-- |
| All items | **Required<br> Choice** | The _Solution_ will include all the files in the libraries and items on the lists. |
| Filter items | **Required<br> Choice** | The _Solution_ will include only files and items matching the filters below. If no filters selected, the *Solution* will include all files and items. |
| Created after | *Optional* | The *Solution* will apply only on files and items created after the specified date in UTC. |
| Created before | *Optional* | The *Solution* will apply only on files and items created before the specified date in UTC. |
| Created by | *Optional* | The *Solution* will apply only on files and items created by a specific user identified by the specified email. |
| Modified after | *Optional* | The *Solution* will apply only on files and items modified after the specified date in UTC. |
| Modified before | *Optional* | The *Solution* will apply only on files and items modified before the specified date in UTC. |
| Modified by | *Optional* | The *Solution* will apply only on files and items modified by a specific user identified by the specified email. |
| Library relative path of the folder | *Optional* | Specifies the path from the root of the library or list to the target folder. The name of the library or list is **not** part of the path, as it is taken from the *Lists and Libraries filter*.<br><br>The *Solution* will apply only on the files and items inside that folder, including all its subfolders.<br><br>The path accepts the wildcard `*` to target several folders at once, i.e. `/Project*` targets the folders *Project* and *ProjectArch*. [Learn more about wildcards](#wildcards)<br><br>When a path is provided, the *Solution* requires the name of a single library or list.<br><br>The path is resolved on each of the selected sites, so it can be used across several sites even when their libraries have different names on the address bar. i.e. Project sites where libraries and folders follow the same template and organization. The sites where the path doesn't exist are reported on the log and skipped.<br><br>If target folder has less than 5,000 items. Solution will be able to retrieve only the target items and will finish faster.<br><br>[Learn more about the path input](#library-relative-path-of-the-folder) |


## Library relative path of the folder

#### Path input samples

Sample \#1 Folder Url is: <span>https://domain.sharepoint.com/sites/SiteName/Shared Documents/FolderName/Subfolder</span>
The *library relative path of the folder* would be:
    ***/FolderName/Subfolder***

Sample \#2 The library is displayed as *Human Resources* and its Url is <span>https://domain.sharepoint.com/sites/SiteName/HR/FolderName/Subfolder</span>
The *library relative path of the folder* would still be:
    ***/FolderName/Subfolder***

Sample \#3 Folder is on a list and Url is: <span>https://domain.sharepoint.com/sites/SiteName/Lists/ListName/FolderName</span>
The *library relative path of the folder* would be:
    ***/FolderName***

Sample \#4 The folder has the same name as the library holding it, and its Url is: <span>https://domain.sharepoint.com/sites/SiteName/Documents/Documents/Subfolder</span>
The *library relative path of the folder* would be:
    ***/Documents/Subfolder***

The site, the subsite and the name of the library or list are never part of the path. Only the folders inside the library or list are.

#### Wildcards

By default the path targets one single folder, so `/Project` collects the items of the folder *Project* and of all its subfolders, but never those of a folder named *ProjectArch*.

To target several folders at once, write the wildcard `*` on the path. It stands for any sequence of characters, including none, and it applies within a single folder name, never across the `/` separating two of them.

| Path | Folders targeted |
| :-- | :-- |
| `/Project` | *Project* only |
| `/Project*` | *Project*, *ProjectArch*, *Projects 2024* |
| `/*Project` | *Project*, *Old Project* |
| `/*Project*` | every folder with *Project* on its name |
| `/*/Project` | the folders named *Project* inside any folder of the library |
| `/*` | every folder of the library or list |

The items of all the targeted folders are collected together, including those of their subfolders, and each one is reported with its own path.

The wildcard can be written on any part of the path and as many times as needed, i.e. `/*/2024*/Invoices`. The number of folders on the path still fixes the depth, so `/Project*` targets folders at the root of the library and never a *Project* folder nested deeper.

Folder and file names on SharePoint cannot contain `*`, so writing it is never ambiguous and paths without it keep working exactly as before.

#### Notes

Wildcards are not supported by *Copy or Duplicate Files across Sites*, as it builds the path of every file at the destination by replacing the source folder and needs a single one.

Resolving a wildcard is slower than targeting one folder, as the *Solution* has to find every folder matching the path first. The *Solution* reports on the log how many folders were matched. When they are too many, it collects all the items of the library or list and filters them instead, which takes longer and is reported on the log too.

Write spaces as spaces. The address bar shows them encoded as `%20`, but the *Solution* expects the decoded path, so `/Folder Name` will match while `/Folder%20Name` will not.

If the path cannot be found, the *Solution* reports it on the log and collects no items from that library or list, so an empty report with that message means the path is wrong and not that the folder is empty.

Paths written for previous versions, which started with the name of the library or list as it appears on the address bar, i.e. *`/Shared Documents/FolderName/Subfolder`*, are still accepted.
