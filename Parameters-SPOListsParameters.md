# Parameters Library and List filter

| Parameter | Type | Definition |
| :--- | :--: | :--- |
| All Libraries and Lists | **Required<br> Choice** | The Solution will include all Libraries and Lists as per filters below. |
| Item Lists | *Optional* | Include all lists that are neither hidden nor system |
| Document Libraries | *Optional* | Include all Document libraries that are neither hidden nor system managed. |
| System lists | *Optional* | A system list is a library that is created by SharePoint to store system files and settings, such as the Master Page Gallery, the Style Library, or the Site Assets Library. System libraries are usually hidden from the user interface and are not intended for user customization.<br>[List.IsSystemList Property](https://learn.microsoft.com/en-us/dotnet/api/microsoft.sharepoint.client.list.issystemlist?view=sharepoint-csom) |
| Hidden lists | *Optional* | A hidden library is a library that does not appear in the site contents, the quick launch, or the tree view. A hidden library can still be accessed by its URL or by using SharePoint Designer. You can hide or unhide a library by using the library settings page or by using SharePoint Designer. |
| Collection of Lists | **Required<br> Choice** | The *Solution* will apply to a specific number of lists/libraries.<br>Be aware this is case sensitive. |
| Select file | *Required*\* | A simple text file with the titles of the target lists/libraries. |
| Single library or list  | **Required<br> Choice** | The _Solution_ will include a single library only. |
| Title | *Required*\* | Title of the list to be identified by the solution.<br>Be aware this is case sensitive. |

