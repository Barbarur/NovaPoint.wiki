# Parameters Preservation Hold Library

| Parameter | Type | Definition |
| :-- | :-: | :-- |
| All files | **Required<br> Choice** | The _Solution_ will include all the files in the Preservation Hold Library. |
| Filter items | **Required<br> Choice** | The *Solution* will include only items matching  the below conditions. |
| Filter by date | *Optional* | Apply filter by date for the files to include in the _Solution_. |
| Retained after date | *Optional* | Time in UTC when file got retained in the PHL. |
| Retained before date | *Optional* | Time in UTC when file got retained in the PHL. |
| Item Name | *Optional* | Name or part of the name that should be used to match the target files. It can be used for including specific file extension, i.e. `.docx` includes every Word file.<br><br>The name is matched ignoring uppercase and lowercase.<br><br>It accepts the wildcard `*` to match the whole name instead of part of it, i.e. `Report*` includes only the files whose name starts with *Report*. [Learn more about wildcards](#wildcards) |
| Original Location path | *Optional* | [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the original location of files to be included. Leave it empty if the field is not needed.<br><br>The path is matched ignoring uppercase and lowercase, and by whole folder names, so `/Project` includes the files of the folder *Project* and of all its subfolders, but never those of a folder named *ProjectArch*.<br><br>It accepts the wildcard `*` to include several folders at once, i.e. `/Project*` includes both. [Learn more about wildcards](#wildcards) |
| File size Mb | *Optional* | Minimum size in Mb of the files to be included. Leave it as 0 to include all files. |


## Wildcards

Both *Item name* and *Original location path* accept the wildcard `*`. It stands for any sequence of characters, including none, and it applies within a single name, never across the `/` separating two folders of a path.

#### Item name

By default the value matches anywhere on the name of the file, so `Report` includes *Report_2024.docx* and *Old_Report.docx*. Writing a `*` instead matches the value against the whole name.

| Item name | Files included |
| :-- | :-- |
| `Report` | every file with *Report* on its name |
| `.docx` | every file with *.docx* on its name, so every Word file |
| `Report*` | *Report_2024.docx*, but not *Old_Report.docx* |
| `*Report` | *Old_Report*, but not *Report_2024.docx* |
| `Report*.docx` | the Word files whose name starts with *Report* |
| `*Report*` | the same as `Report` |

#### Original location path

The path is matched by whole folder names and can start at any folder, so it is not necessary to write the site or the library. The folders written have to be consecutive and in order.

| Original location path | Files included |
| :-- | :-- |
| `/Project` | the folder named *Project*, at any level of the path, and all its subfolders |
| `/Project*` | *Project*, *ProjectArch*, *Projects 2024* |
| `/*Project*` | every folder with *Project* on its name |
| `/Shared Documents/Project` | the folder *Project* directly inside *Shared Documents* |
| `/Project/Q1` | the folder *Q1* directly inside *Project* |

A value matching only part of a folder or file name is no longer included, so `.docx` on this field matches nothing. Use *Item name* to filter by extension.

Writing more folders is what narrows the match, as they all have to be found consecutive and in the same order. A single folder is matched wherever it appears, so it is not necessary to write the site or the library in front of it.

#### Notes

Folder and file names on SharePoint cannot contain `*`, so writing it is never ambiguous.

The wildcard can be written on any part of the path and as many times as needed, i.e. `/2024*/Invoices`.
