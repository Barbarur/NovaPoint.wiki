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
| Site relative path of the folder | *Optional* | Specifies a path from site to folder name.<br><br>This helps to run the solution across different sites if the target library and folder structure is the same for those sites. i.e. Project sites where libraries and folder follows the same template and folder organization.<br><br>If target folder has less than 5,000 items. Solution will be able to retrieve only the target items and will finish faster.<br><br>[Learn more about Absolute and relative urls](https://learn.microsoft.com/en-us/office/client-developer/access/desktop-database-reference/absolute-and-relative-urls) |


## Site relative path of the folder

#### Path input samples for different type of sites

Sample \#1 Folder Url is: <span>https://domain.sharepoint.com/sites/SiteName/Library Name/FolderName/Subfolder</span>
The *site relative Url of the folder* would be:
    ***/Library Name/FolderName/Subfolder***

Sample\#2 Folder is on the root site and Url is:
<span>https://domain.sharepoint.com/Library Name/FolderName/Subfolder</span>
The *site relative Url of the folder* would still be:
    ***/Library Name/FolderName/Subfolder***

Sample \#3 Folder is on a subsite and Url is: <span>https://domain.sharepoint.com/sites/SiteName/SubsiteName/Library Name/FolderName/Subfolder</span>
The *site relative Url of the folder* would still be:
    ***/Library Name/FolderName/Subfolder***
