# Site Collections & Subsites report

**Solution Code**: *SiteReport*

## Description

This report will provide the below information:

| Column Title | Site Collection<br>Standard | Site Collection<br>Detailed | Subsite |
| :--- | :--: | :--: | :--: |
| Title | x | x | x |
| SiteUrl | x | x | x |
| GroupID | x | x | x |
| SiteTemplate | x | x | x |
| IsSubsite | x | x | x |
| StorageQuotaGB | x | x |  |
| StorageUsedGB | x | x |  |
| StorageWarningPercentageLevel | x | x |  |
| LastContentModifiedDate | x | x | x |
| LockState | x | x |  |
| IsHubSite |  | x |  |
| HubSiteId |  | x |  |
| Remarks | x | x | x |

Additionally if selected *Include Site Admins*:

| Colum Title | Description |
| ---- | ---- |
| LocationType | Identify if the location is a Site, a List or an Item. |
| LocationName | Name of the Site, List or Item. |
| LocationUrl | Full URL or [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the location. |
| AccessType | Identify if the user or group has direct access or through a SharePoint Group. |
| AccountType | Identifies if it is a user or a group. |
| Users | User UPN or list of users' UPN is the access if through a group. |
| PermissionsLevels | Permission level that the users have. |
| Remarks | Any additional information for extended clarification or errors. |

## Requirements

Run the solution with and account with at least *SharePoint Admin* role. It would require *Azure AD* role if Site Collection Admins is also requested.

## Parameters

##### Report type
| Parameter | Type | Definition |
| :--- | :--: | :--- |
| Standard | **Required<br> Choice** | Base level of properties per site. |
| Detailed | **Required<br> Choice** | Additional properties for each site will be added, but the Solution will take longer to run. |
| Include Site Admin | *Optional* | List of users and groups that are Site Collection Admins |
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-filter)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-collection-admin)


## How this Solution works

1. Collects the required Sites.
2. If the Solution requires to include Site Collection Admins or Subsites, it will add account as Site Collection Admin.
3. Iterates through each site collecting the permissions per location as defined on the parameters permissions filter.
4. Connects to Azure AD to collect users inside Security groups in case Site Collection Admins is required.
5. Records the information for each action in a CSV file.

## Notes

Due the nature of this Solution to give overall review of Tenant sites, when requesting a report for a single site, it only accepts Site Collections URLs as inputs. This differs from other solutions where including a Subsite URL is accepted.