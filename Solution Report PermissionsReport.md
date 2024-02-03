# Permissions report

**Solution Code**: *PermissionsReport*

## Description

This report will provide the below information:

| Colum Title | Description |
| ---- | ---- |
| LocationType | Identify if the location is a Site, a List or an Item. |
| LocationName | Name of the Site, List or Item. |
| LocationUrl | Full URL or [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) of the location.  |
| AccessType | Identify if the user or group has direct access or through a SharePoint Group. |
| AccountType | Identifies if it is a user or a group. |
| Users | User UPN or list of users' UPN if the access is through a Security group. |
| PermissionsLevels | Permission level that the users have. |
| Remarks | Any additional information for extended clarification or errors. |

## Requirements

Run the solution with and account with at least *SharePoint Admin* role and *Azure AD* role.

## Parameters

##### Permissions filter
| Parameter | Type | Definition |
| :--- | :--: | :--- |
| Site user list only | **Required<br> Choice** | The Solution will bring a list of all users in *All People* page of the Site. It's an overview of all users and groups that are registered on the site, independently of the permissions level, the location where they have access, or even if they don't have access anymore to the site. |
| Detailed report | **Required<br> Choice** | Report will include the permissions for the users on each of the locations selected below. |
| Site Collection Admin | *Optional* | List of users and groups that are Site Collection Admins |
| Site Permissions | *Optional* | List of users and groups that have access to the Site and their permissions levels. |
| Unique permissions | *Optional* | List of users, groups and shared links that have access to some part of the Site, due the list/library/folder/file/item having unique permissions. |
| All users | **Required<br> Choice** | The report will include all users. |
| Single user | **Required<br> Choice** | The report will include only the locations where the target user has access. |
| System Group | **Required<br> Choice** | The report will include the locations where the system groups *Everyone* and *Everyone except external users* have access. |
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-collection-admin)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-filter)
##### [Library and List filter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-library-and-list-filter)
##### [Files and Items filter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-files-and-items-filter)


## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Iterates through each site collecting the permissions per location as defined on the parameters permissions filter.
4. Connects to Azure AD to collect users inside Security groups.
5. Records the information for each action in a CSV file.


## Notes

The system groups ***Everyone*** and ***Everyone except external users*** are added automatically in every SharePoint Site and OneDrive at the creation during its creation, even though they don't have any permissions. Therefore running the Solution for ***Site user list only*** and selecting ***System Group*** won't bring any meaningful result as the report will bring all Sites in your tenant.

If you want to know the access of ***System Group*** you need to select at least ***Site Permissions***.
