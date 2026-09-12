# Site Collections & Subsites report

**Solution Code**: *SiteReport*

## Description

It generates a report of SharePoint Sites.

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Report

*Basic* columns are always filled. *Optional* ones are filled only when the matching *Site Details filter* option is selected, see *Parameters*.

| Column Title | Site Collection<br>Basic | Subsite<br>Basic | Optional |
| :-- | :-: | :-: | :-: |
| SiteTitle | x | x |  |
| SiteUrl | x | x |  |
| SiteId | x | x |  |
| GroupId | x |  |  |
| SiteTemplate | x | x |  |
| IsSubsite | x | x |  |
| ConnectedToTeams | x |  |  |
| TeamsChannel | x |  |  |
| StorageQuotaGB | x |  |  |
| StorageUsedGB | x | x |  |
| StorageWarningPercentageLevel | x |  |  |
| LastContentModifiedDate | x | x |  |
| LockState | x |  |  |
| IsHubSite |  |  | x |
| HubSiteId |  |  | x |
| ParentHubSiteId |  |  | x |
| Classification |  |  | x |
| SharingLinks |  |  | x |
| Privacy |  |  | x |
| Remarks | x | x |  |

A subsite has no Microsoft 365 group, no Teams connection, no storage quota of its own and no lock state, so those columns are left empty for it.

`TeamsChannel`, `HubSiteId` and `ParentHubSiteId` hold `NA` when they don't apply, rather than being empty.

## Parameters

##### Site Details filter

| Parameter | Type | Definition |
| :-- | :-: | :-- |
| Basic report | **Required<br> Choice** | Base properties per site. |
| Include Hub details | *Optional* | Request the report to include the information about Hub association for the site collections. |
| Include Classification | *Optional* | Request the report to include the Site Classification. |
| Include Sharing Links | *Optional* | Request the report to include the number of Sharing Links on the site. |
| Include Privacy | *Optional* | Request the report to include the Privacy settings of the MS365 group connected to the Teams sites. |
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)


## How this Solution works

1. Collects the required Sites.
2. If the Solution requires to include Site Collection Admins or Subsites, it will add account as Site Collection Admin.
3. Iterates through each site getting information defined on the parameters permissions filter.
4. Removes account as Site Collection Admin if required.
5. Records the information for each action in a CSV file.

## Notes

Due to the nature of this Solution to give an overall review of Tenant sites, when requesting a report for a single site, it only accepts Site Collections URLs as inputs. This differs from other solutions where including a Subsite URL is accepted.