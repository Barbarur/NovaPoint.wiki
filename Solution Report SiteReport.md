# Site Collections & Subsites report

**Solution Code**: *SiteReport*

## Description

This report will provide the below information:

| Column Title                  | Site Collection<br>Standard | Site Collection<br>Detailed | Subsite |
| :---------------------------- | :-------------------------: | :-------------------------: | :-----: |
| Title                         |              x              |              x              |    x    |
| SiteUrl                       |              x              |              x              |    x    |
| GroupID                       |              x              |              x              |    x    |
| SiteTemplate                  |              x              |              x              |    x    |
| IsSubsite                     |              x              |              x              |    x    |
| StorageQuotaGB                |              x              |              x              |         |
| StorageUsedGB                 |              x              |              x              |         |
| StorageWarningPercentageLevel |              x              |              x              |         |
| LastContentModifiedDate       |              x              |              x              |    x    |
| LockState                     |              x              |              x              |         |
| IsHubSite                     |                             |              x              |         |
| HubSiteId                     |                             |              x              |         |
| Remarks                       |              x              |              x              |    x    |

## Requirements

Run the solution with and account with at least *SharePoint Admin* role. It would require *Azure AD* role if Site Collection Admins is also requested.

## Parameters

##### Report type
| Parameter          |          Type           | Definition                                                                                   |
| :----------------- | :---------------------: | :------------------------------------------------------------------------------------------- |
| Standard           | **Required<br> Choice** | Base level of properties per site.                                                           |
| Detailed           | **Required<br> Choice** | Additional properties for each site will be added, but the Solution will take longer to run. |
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-filter)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-collection-admin)


## How this Solution works

1. Collects the required Sites.
2. If the Solution requires to include Site Collection Admins or Subsites, it will add account as Site Collection Admin.
3. Iterates through each site getting information defined on the parameters permissions filter.
4. Removes account as Site Collection Admin if required.
5. Records the information for each action in a CSV file.

## Notes

Due the nature of this Solution to give overall review of Tenant sites, when requesting a report for a single site, it only accepts Site Collections URLs as inputs. This differs from other solutions where including a Subsite URL is accepted.