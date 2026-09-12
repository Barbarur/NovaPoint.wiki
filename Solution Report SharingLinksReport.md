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

## Report

One row per Sharing link, or one row per invited user when *Breakdown invites* is selected.

| Column Title | Description |
| :--- | :--- |
| SiteTitle | Name of the site holding the shared item. |
| SiteUrl | URL of the site holding the shared item. |
| ListTitle | Title of the library or list holding the shared item. |
| ListId | Object ID of the library or list. |
| ItemId | ID of the shared item within its library or list. |
| ItemUniqueId | Object ID of the shared item, unique across the tenant. |
| ItemPath | [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the shared item. |
| SharingLink | Type and permission of the link, i.e. *Anyone Can edit*. |
| SharingLinkRequiresPassword | Whether the link is protected with a password. |
| SharingLinkExpiration | Date when the link expires, when one is set. |
| SharingLinkIsActive | Whether the link is currently active. |
| SharingLinkCreated | Time in UTC when the link was created. |
| SharingLinkCreatedBy | User who created the link for the first time. |
| SharingLinkModified | Time in UTC of the last modification of the link. |
| SharingLinkModifiedBy | User who last modified the link. |
| SharingLinkUrl | The link URL itself. |
| SharingLinkShareId | Share ID of the link. |
| InvitedBy | User who invited this user to the link. Only filled when *Breakdown invites* is selected. |
| InvitedOn | Time in UTC when this user was invited. Only filled when *Breakdown invites* is selected. |
| InvitedTo | User who was invited. Only filled when *Breakdown invites* is selected. |
| GroupId | ID of the SharePoint group backing the link. |
| GroupTitle | Title of the SharePoint group backing the link. |
| Users | All the users with permissions on the link, combined on a single row. |
| Remarks | Any additional information for extended clarification or errors. |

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
