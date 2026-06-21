# Sharing Links Report

**Solution Code**: *SharingLinksReport*

## Description

It will generate a report with the information of all sharing links on the selected sites.

## Requirements

Run the solution with and account with at least *SharePoint Admin* role.

## Parameters

##### Sharing links filter [*Learn more*](https://learn.microsoft.com/en-us/sharepoint/shareable-links-anyone-specific-people-organization)

| Parameter                |    Type    | Definition                                                                                                                                                                                                       |
| :----------------------- | :--------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| All Types                | *Optional* | [*Learn more*](https://learn.microsoft.com/en-us/sharepoint/shareable-links-anyone-specific-people-organization) of about each type of link.                                                                     |
| Anyone                   | *Optional* | it gives access to the item to anyone who has the link.<br>People using an _Anyone_ link don't have to authenticate, and their access can't be audited.                                                          |
| Organization             | *Optional* | It works for only people inside your Microsoft 365 organization.<br>It doesn't work for guests.                                                                                                                  |
| Specific people          | *Optional* | It only work for the people that users specify when they share the item.                                                                                                                                         |
| Permissions for the link | *Optional* | [*Learn more*](https://support.microsoft.com/en-us/office/share-sharepoint-files-or-folders-1fe37332-0f9a-4719-970e-d2578da4941c) of about each permission for the link.                                         |
| Can edit                 | *Optional* | People can access, can edit and can download.                                                                                                                                                                    |
| Can review               | *Optional* | People can access, can download and make comments, but cannot edit.                                                                                                                                              |
| Can't download           | *Optional* | People can access, but cannot edit and cannot download.                                                                                                                                                          |
| Can view                 | *Optional* | People can access and can download, but cannot edit.                                                                                                                                                             |
| Created by               | *Optional* | User who created the link for the first time.<br>For *Specific people* It doesn't mean this user shared with all the people found inside the link.<br>Other user might have added people on the link afterwards. |
| Number of days old       | *Optional* | Age of the link. Number of days since the link was created.                                                                                                                                                      |

##### Sharing links details

| Parameter         |    Type    | Definition                                                                                                                                                                                                                                       |
| :---------------- | :--------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Breakdown invites | *Optional* | The report will include a individual line for each user inside of the Sharing link, including who invited the user and when.<br>If not selected, the report will only include all the users with permissions on a link combined on a single row. |

##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)

##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)


## How this Solution works

1. Collects the required Sites.
2. Add account as Site collection admin if required.
3. Iterates through each site collecting the SharePoint links per site.
4. Remove account as Site collection admin if required
5. Records the information for each action in a CSV file.
