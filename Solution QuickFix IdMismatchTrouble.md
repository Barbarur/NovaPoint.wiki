# Resolve user ID Mismatch

**Solution Code**: *IdMismatchTrouble*

## Description

It resolves the [ID Mismatch](https://github.com/Barbarur/NovaPoint/blob/main/kb/ID%20Mismatch%20the%20most%20common%20Site%20Access%20Issue.md) issue for a specific affected user.

## Requirements
> [!WARNING]
> This solution is limited to Delegated permissions. Due to SharePoint API limitations to handle users' information.

| API | Delegated | Application |
| :--- | :--: | :--- |
| Microsoft Graph | User.Read | NA
| SharePoint  | AllSites.FullControl | NA
| RBAC | SharePoint Admin | NA

> [!IMPORTANT]
> If you are not Site Collection Admin of all Sites, the solution will complete without issues, but the report might be incomplete.

## Parameters

#### [Report Mode](https://github.com/Barbarur/NovaPoint/wiki/Definitions#report-mode)
#### Affected user
| Parameter | Type | Description |
| :--- | :--: | :--- |
| User UPN | **Required** | UPN of the user affected by the ID Mismatch issue. |
#### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
#### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

## How this Solution works

1. Collects the affected user SID number from SharePoint Admin Center.
2. Collects the required Sites.
3. Add account as Site Collection Admin.
4. Check if the target user is registered on the site.
5. If target user is found on the site compares the SID number.
6. If SID number doesn't match, the target user is removed from the site.
7. Records the changes performed in a CSV file.

## Alternative solution
[Using PowerShell](https://github.com/Barbarur/NovaPointPowerShell)

<br>

## Sample

[![IdMismatchTrouble 0.8.1](https://img.youtube.com/vi/7--7LQJ-lNY/hqdefault.jpg)](https://youtu.be/7--7LQJ-lNY)