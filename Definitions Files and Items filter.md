
| Parameter | Type | Definition |
| :--- | :---: | :-- |
| All files and items | **Required<br> Choice** | The _Solution_ will include all the files in the libraries and items on the lists. |
| Specific location    | **Required<br> Choice** | The _Solution_ will include only files matching the specific server relative URL. |
| Server relative path | *Optional*\* | [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) specifies a complete path from top-level website to folder name. For example, */sites/Site_Name/ Lists/List_Title/Folder/SubFolder*.<br>If items under the target folder has more than 5,000 items, it will hit the view threshold limitation and the solution will have to collect all items from the library and then filter.<br>If target folder has less than 5,000 items. Solution will be able to retrieve only the target items and will finish faster. |
