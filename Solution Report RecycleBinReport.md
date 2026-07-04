# Recycle bin report

**Solution Code**: *RecycleBinReport*

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Parameters

- [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
- [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
- [Recycle bin items filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPORecycleBinItemParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects recycle bin items.
4. Records the information for each action in a CSV file.

<br>

[![RecycleBinReport 0.8.1](https://img.youtube.com/vi/LxCGtlWtHwI/hqdefault.jpg)](https://youtu.be/LxCGtlWtHwI)
