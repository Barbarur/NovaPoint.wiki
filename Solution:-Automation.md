# Site Collection and Subsite #

## Set user Site Collection Admin property fo all Site Collections ##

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

&nbsp;

&nbsp;

&nbsp;






# File / Item #

## Remove versions for all Files / Items in a Site ##

### Requirements ###

Run the solution using an acount with at least *Edit* permissions. It is recommended to use a Site Collection Admin account.

### Parameters ###

| Parameter | Type | Description|
| :--- | :---: | --- |
| Site Url | Required | Full url of the target site from where obtain the Libraries and List for the report |
| List Name | Required | Name of the list from where the solution will get the Files / Items |
| Delete All Versions | Required Choice | Delete all the versions except the current active one |
| Versions to keep | Required Choice | Number of versions to keep in case not required to delete them all |
| Recycle | *Optional* | Deleted versions will be moved to the recycle bin|

### How this Solution works ###

Gets all Document Libraries and Item Lists and all their Files and Items. For each File and Item, it gets its versions and deleted the number of versions defined on the parameters.

&nbsp;

&nbsp;

&nbsp;






# User #

### All Users in a Site ###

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

&nbsp;

&nbsp;
