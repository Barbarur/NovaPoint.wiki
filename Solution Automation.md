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

<br>

# User #

## Remove a user from all Site Collections ##

### Requirements ###

Run the solution as Global Admin or SharePoint Admin.

### Parameters ###

| Parameter | Type | Description|
| :--- | :---: | --- |
| User to remove UPN | Required | Target users that needs to be removed |
| Global or SharePotin Admin UPN | Required | It should be the same account you logging when running this solution <br> The solution need to add the account as Site Collection Admin for each Site Collection in order to access its content |
| Remove Admin after finish solution | *Optional* | It will take the solution longer to run |
| Include OneDrive | *Optional* | Includes all OneDrive Sites in the Tenant |
| Include Site Collections | *Optional* | Includes all SharePoint Site Collections in the Tenant |
| Include only Ms365 Group connected Team Sites | *Optional* | It only includes SharePoint Team Site collections connected to a MS365 Group <br> It cannot be combined if OneDrives are included |

### How this Solution works ###

Adds the *Global or SharePoint Admin* as Site Collection Admin, connects to the Site Collection and checks if the target useris on the site. If the target user is found, the user is deleted from the site user list and as Site Collection Admin.
