# Check-In files

**Solution Code**: *CheckInFileAuto*

## Description

Check-in or discard check-out of all checked out files on the target locations.

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Parameters

##### [Report Mode](https://github.com/Barbarur/NovaPoint/wiki/Definitions#report-mode)
##### Check in Actions
| Parameter | Type | Description |
| :-- | :-: | :-- |
| Major version | **Required<br> Choice** | Check in file as a major version. |
| Minor version | **Required<br> Choice** | Check in file as a minor version. |
| Discard check out | **Required<br> Choice** | it will discard any changes made on the file and revert to the latest version. |
| Check in comment | *Optional* | Comment to be recorded on the checked in version. |
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
##### [Library and List filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOListsParameters)
##### [Files and Items filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOItemsParameters)


## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the required Libraries.
4. Collects the Checked out files.
5. Check in files as per selected action.
6. Records the information for each action in a CSV file.

<br>

[![CheckInFileAuto 0.8.1](https://img.youtube.com/vi/oI6_pYsKcZs/hqdefault.jpg)](https://youtu.be/oI6_pYsKcZs)