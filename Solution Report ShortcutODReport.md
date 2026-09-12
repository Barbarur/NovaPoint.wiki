# OneDrive shortcut report

**Solution Code**: *ShortcutODReport*

## Description

This report will provide the information for each Shortcut in OneDrive.

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Report

- SiteUrl
- ListTitle
- ListType
- ItemID 
- ShortcutName
- ShortcutPath
- TargetSite
- Remarks

## Parameters

- [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
- [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
- [Files and Items filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOItemsParameters)

## How this Solution works

1. Collects the required **Sites**.
2. Add account as Site Collection Admin if required.
3. Collects the required **Items/Files** from the *Documents* library of each OneDrive.
4. Remove account as Site Collection Admin if required.
5. **Records** the information for each Item/File in a **CSV** file.

<br>

[![ShortcutODReport 0.8.1](https://img.youtube.com/vi/8XJe-ea7BG0/hqdefault.jpg)](https://youtu.be/8XJe-ea7BG0)
