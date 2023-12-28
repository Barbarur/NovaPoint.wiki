# OneDrive shortcut report

**Solution Code**: *ShortcutODReport*

## Description

This report will provide the below information for each Shortcut in OneDrive:
- SiteUrl
- ListTitle
- ListType
- ItemID 
- ShortcutName
- ShortcutPath
- TargetSite
- Remarks

## Requirements

Run the solution with and account with access to *SharePoint Admin Center*.

## Parameters

| Parameter | Type |
| :--- | :---: |
| [Admin UPN](https://github.com/Barbarur/NovaPoint/wiki/Definitions#admin-upn) | **Required**
| [Remove Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions#remove-admin) | *Optional*
| [All Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#all-sites) | **Required<br> Choice**
| [Single Site](https://github.com/Barbarur/NovaPoint/wiki/Definitions#single-site) | **Required<br> Choice**
| [Site URL](https://github.com/Barbarur/NovaPoint/wiki/Definitions#site-url) | *Required*\*
| [All files and items](https://github.com/Barbarur/NovaPoint/wiki/Definitions#all-files-and-items) | **Required<br> Choice**
| [Specific location](https://github.com/Barbarur/NovaPoint/wiki/Definitions#specific-location) | **Required<br> Choice**
| [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) | *Optional*\*

## How this Solution works

1. Collects the required **Sites**.
2. Collects the required **Items/Files** inside the recycle bin.
3. **Records** the information for each Item/File in a **CSV** file.
