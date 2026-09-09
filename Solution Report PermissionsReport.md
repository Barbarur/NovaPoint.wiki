# Permissions report

**Solution Code**: *PermissionsReport*

## Description

This report will provide the below information:

| Column Title | Description
| --- | --- |
| LocationType | Identify if the location is a Site, a List or an Item.
| LocationName | Name of the Site, List or Item.
| LocationUrl | Full URL or [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the location.
| AccessType | Defines if the users have "Direct access" or through a "SharePoint Group".
| GroupId | Id of the SharePoint Group if Access type is a "SharePoint Group"
| AccountType | Defines if the account is a User, a Security Group or a [Directory Role](https://github.com/Barbarur/NovaPoint/wiki/Definitions#directory-role).
| Users | List of users with access.
| PermissionsLevels | Permission level that the users have.
| Remarks | Any additional information for extended clarification or errors.

## Requirements

Run the solution with an account with at least *SharePoint Admin* role and *Azure AD* role.

## Parameters

##### Permissions filter
| Parameter | Type | Definition |
| :-- | :-: | :-- |
| Site user list only | **Required<br> Choice** | The Solution will bring a list of all users in *All People* page of the Site. It's an overview of all users and groups that are registered on the site, independently of the permissions level, the location where they have access, or even if they don't have access anymore to the site. |
| Detailed report | **Required<br> Choice** | Report will include the permissions for the users on each of the locations selected below. |
| Site Collection Admin | *Optional* | List of users and groups that are Site Collection Admins |
| Site Permissions | *Optional* | List of users and groups that have access to the Site and their permissions levels. |
| Unique permissions | *Optional* | List of users, groups and shared links that have access to some part of the Site, due to the list/library/folder/file/item having unique permissions. |
##### [Users and groups](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOSiteUserParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
##### [Library and List filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOListsParameters)
##### [Files and Items filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOItemsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Iterates through each site collecting the permissions per location as defined on the parameters permissions filter.
4. Connects to Azure AD to collect users inside Security groups. [Directory Roles](https://github.com/Barbarur/NovaPoint/wiki/Definitions#directory-role) are reported without listing their users.
5. Records the information for each action in a CSV file.

## Notes

The system groups ***Everyone*** and ***Everyone except external users*** are added automatically in every SharePoint Site and OneDrive at the creation during its creation, even though they don't have any permissions. Therefore running the Solution for ***Site user list only*** and selecting ***System Group*** won't bring any meaningful result as the report will bring all Sites in your tenant.

If you want to know the access of ***System Group*** you need to select at least ***Site Permissions***.

<br>

[![PermissionsReport 0.8.1](https://img.youtube.com/vi/05J6HkqaDM0/hqdefault.jpg)](https://youtu.be/05J6HkqaDM0)
