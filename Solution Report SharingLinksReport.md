# Sharing Links report

**Solution Code**: *SharingLinksReport*

## Description

It will generate a report with the information of all sharing links on the selected sites.

## Requirements

| API | Delegated | Application |
| :--- | :-- | :--- |
| Microsoft Graph | Sites.Read.All | Sites.Read.All |
| SharePoint | Sites.FullControl.All | AllSites.FullControl |
| RBAC | SharePoint Administrator | NA |

## Parameters

##### [Sharing links filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SpoSharingLinksFilter)

##### Sharing links details

| Parameter | Type | Definition |
| :-- | :-: | :-- |
| Breakdown invites | *Optional* | The report will include an individual line for each user inside of the Sharing link, including who invited the user and when.<br>If not selected, the report will only include all the users with permissions on a link combined on a single row.<br>Selected by default. It only applies to *Specific people* links, as *Anyone* and *Organization* links have no individual invitations to break down. |

##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)

##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)


## How this Solution works

1. Collects the required Sites.
2. Add account as Site collection admin if required.
3. Iterates through each site collecting the SharePoint links per site.
4. Remove account as Site collection admin if required
5. Records the information for each action in a CSV file.
