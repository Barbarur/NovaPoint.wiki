# Copy or Duplicate Files across Sites

**Solution Code**: *CopyDuplicateFileAuto*

## Description

Copy or duplicate files between libraries within the same site or different sites.

## Requirements

Run the solution with an account with at least *SharePoint Admin* role.

## Parameters

##### [Report Mode](https://github.com/Barbarur/NovaPoint/wiki/Definitions#report-mode)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### Source location
| Parameter | Type | Description |
| :-- | :-: | :-- |
| Site Url | **Required<br>choice** | Site where the source files are located. |
| Document Library Title | **Required** | Document library where the source files are located, written exactly as its title shows in SharePoint (not its URL).<br>Be aware this is case sensitive. |
| [Files and Items filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOItemsParameters) | *Optional* | Selects which source files will be copied. It could be all files in the document library or only some of them.<br><br>Wildcards are not supported on the *Library relative path of the folder*. The path of every file at the destination is built by replacing the source folder, so it has to target a single one. |
##### Action

| Parameter | Type | Description |
| :-- | :-: | :-- |
| Copy | **Required<br>choice** | A copy of the last version will be created. Metadata (Created, Created by, Modify and Modify By) of the new file will reflect the copy action. |
| Duplicate | **Required<br>choice** | A full duplication will be created on the target location. All versions will be recreated and metadata will be the same as the original file. |
##### Destination location
| Parameter | Type | Description |
| :-- | :-: | :-- |
| Site Url | **Required<br> Choice** | Destination site where the sites will be copied. |
| Document Library Title | **Required** | Name of the library where the files will be copied, written exactly as its title shows in SharePoint (not its URL).<br>Be aware this is case sensitive. |
| [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) | *Optional* | You can specify a folder in the document library where the files will be copied.
| Create the destination folder if it does not exist | *Optional* | If the folder specified above does not exist, the *Solution* will create it, including any missing parent folder. If not selected, the *Solution* will fail when the folder is missing. No folder is created when running in [Report Mode](https://github.com/Barbarur/NovaPoint/wiki/Definitions#report-mode). |


## How this Solution works

1. Add account as Site Collection Admin for source site.
2. Add account as Site Collection Admin for destination site.
3. Checks the source site exists.
4. Checks the destination site exists.
5. Checks the source Library exists.
6. Checks the destination Library exists.
7. Checks the source library exists.
8. Checks the destination Library exists.
9. Checks the destination folder exists. If it does not and *Create the destination folder if it does not exist* is selected, the folder is created, including any missing parent folder. Nothing is created when running in Report Mode.
10. Gets all the files from the source location.
11. Iterates through all the files and perform:
    - Copy/Duplicate item on the target location.
1. Removes account as Site Collection Admin for source site.

## Limitations

This solution covers copy and duplication of the files at the moment. Only custom metadata that exists in the source and destination library will be copied.

In the future, it is planned to include the full recreation of a Document library.

