# Site Permissions for a Site Collection and its Subsites

**Solution Code**: *PermissionSiteAccessSiteAllReport*

## Requirements

Run the solution with an account with *Site Collection Admin* role for the target site and has access to *Azure AD*.

<br>

## Parameters

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Site URL | **Required** | The URL of the Site Collection or Subsite which information we want the report
| Include Site Collection Admins | *Optional* | Includes all Site Collection Administrators for each Site Collection. <br>  In case of the target site to be a Subsite, it will include the Admins of the site collection where it belongs. |
| Include Site Access | *Optional* | Includes users who have [Site Access](https://github.com/Barbarur/NovaPoint/wiki/Definitions#site-access) permissions |
| Include Unique Permissions | *Optional* | Report will include [Unique Permissions](https://github.com/Barbarur/NovaPoint/wiki/Definitions#unique-permissions) |
| Include Subsites | *Optional* | Includes all subsites and their children
| Include System Lists | *Optional* | Report will include [System Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#system-lists) |
| Include Resource Lists | *Optional* | Report will include [Resource Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#resource-lists) |

<br>

## How this Solution works

1. It connects to the target site and collects users with the Permissions requested, including users inside SharePoint Groups and Security Groups. Therefore the account used to run the *Solutions* needs to have access permissions to SharePoint Online and Azure AD.