# Site Collection and Subsite

## Set user Site Collection Admin property for all Site Collections

### Parameters ###

| Parameter | Type | Description|
| :--- | :---: | --- |
| Target user UPN | Required | Target users that needs to added ot removed as Site Collection Admin |
| Add as Site Collection Admin | Required Choice | Target user will be added as Site Collection Admin for the filtered Site Collections |
| Remove as Site Collection Amdin | required Choice | Target user will be removed as Site Collection Admin for the filtered Site Collections |
| Include OneDrive | *Optional* | Includes all OneDrive Sites in the Tenant |
| Include Site Collections | *Optional* | Includes all SharePoint Site Collections in the Tenant |
| Include only Ms365 Group connected Team Sites | *Optional* | It only includes SharePoint Team Site collections connected to a MS365 Group <br> It cannot be combined if OneDrives are included |

## How this Solution works ###

It connects to the SharePoint Admin Center and gets all Site Collections in the Tenant and basic properties. Edits the *IsSiteAdmin* property for the target user as per choice.
