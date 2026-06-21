# Parameters Preservation Hold Library

| Parameter | Type | Definition |
| :--- | :--: | :--- |
| All files | **Required<br> Choice** | The _Solution_ will include all the files in the Preservation Hold Library. |
| Filter items | **Required<br> Choice** | The *Solution* will include only items matching  the below conditions. |
| Filter by date | *Optional* | Apply filter by date for the files to include in the _Solution_. |
| Retained after date | *Optional* | Time in UTC when file got retained in the PHL. |
| Retained before date | *Optional* | Time in UTC when file got retained in the PHL. |
| Item Name | *Optional* | Name or part of the name that should be used to match the target files. It can be used for including specific file extension. |
| Original Location path | *Optional* | [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the original location of files to be included. Leave it empty if the field is not needed. |
| File size Mb | *Optional* | Minimum size in Mb of the files to be included. Leave it as 0 to include all files. |
