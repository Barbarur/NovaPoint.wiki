# Permissions in a Site report

**Solution Code**: *PermissionAllSiteSingleReport*

## Requirements

Run the solution with an account with *Site Collection Admin* role for the target site and has access to *Azure AD*.

<br>

## Parameters

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Site URL | Required | Site URL of the single site to include on the solution
| Site Admins | *Optional* | Includes all Site Collection Administrators for the site
| Site Access | Choice | Includes all the users and their permissions levels at the site level.
| Unique permissions | *Optional* | Includes all the users and their permissions on each location with unique permissions
| Include Subsites | *Optional* | Includes all subsites and their children
| Include System Lists | *Optional* | Report will include [System Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#system-lists) |
| Include Resource Lists | *Optional* | Report will include [Resource Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#resource-lists) |

<br>

## How this Solution works

1. Connects to the target site
2. Collects users with the Permissions requested as per filters. It includes users inside SharePoint Groups and Security Groups, for which the _Solutions_ connects to Azure AD.