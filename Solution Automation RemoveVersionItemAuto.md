# Remove versions for Files in the Libraries of a Site

**Solution Code**: *RemoveVersionItemAuto*

## Requirements

Run the solution with an account with *Site Collection Admin* role for the target site.

<br>

## Parameters

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Site URL | **Required** | The URL of the Site Collection or Subsite which information we want the report. |
| All List | ***Required Choice*** | If selected the solution will run across all Libraries in the Site. |
| Include System Lists | *Optional* | The *Solution* will run also for [System Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#system-lists). |
| Include Resource Lists | *Optional* | The *Solution* will run also for [Resource Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#resource-lists). |
| Specific Library | ***Required Choice*** | If selected the solution will run for only the target Library. |
| Library Title | *Optional*\* | Tile of the library in case the *Solution* should run for only a target Library. |
| All Files | ***Required Choice*** | If selected the solution will run across all Files is the Library. |
| Specific Location | ***Required Choice*** | If selected the solution will run only for a specific location in the target Library. |
| Remove all versions | ***Required Choice*** | Delete all the versions except the current active one. |
| Keep specific number of versions | ***Required Choice*** | Number of versions to keep in case not required to delete them all. |
| Number of versions to keep | *Optional*\* | Any older version above will be remove. |
| Recycle | *Optional*\* | Removed versions will be sent to the recycle bin, if no selected they will be completely deleted. |
| Report Mode | *Optional* | The *Solution* won't make any changes on the but a report will be created with the changes that would had performed. |

<br>

## How this Solution works

1. It connects to the target **Site**.
2. Collects the required **Libraries**.
3. Collects the required **Files** for each Library.
4. Iterates through each File and **removes** the required **versions**.
5. **Records** the changed performed on each Files in a **CSV** file.