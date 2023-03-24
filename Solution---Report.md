# Site Collection and Subsite #

## All Site Collections ##

### Requirements ###

Run the solution as *Global Admin* or *SharePoint Admin*.

### Parameters ###

| Parameter | Type | Description|
| :--- | :---: | --- |
| Include Site Collection Admins | *Optional* | Includes all Site Collection Administrators for each Site Collection on the report |
| Global or SharePotin Admin UPN | *Optional* | *Required including Site Collection Admins to the report* <br> It should be the same account you logging when running this solution |
| Remove Admin after finish solution | *Optional* | It removes the above user UPN as Site Collection Administrator from each site collection |
| Include OneDrive | *Optional* | Includes all OneDrive Sites in the Tenant |
| Include Site Collections | *Optional* | Includes all SharePoint Site Collections in the Tenant |
| Include only Ms365 Group connected Team Sites | *Optional* | It only includes SharePoint Team Site collections connected to a MS365 Group <br> It cannot be combined if OneDrives are included |

### How this Solution works ###

It connects to the SharePoint Admin Center and gets all Site Collections in the Tenant and basic properties. If the Site Collection Admins are required, it adds the *Global or SharePoint Admin* as Site Collection Admin to be able to retreave the data.

&nbsp;

&nbsp;

## All Site Collection Admins in a Site Collection ##

### Requirements ###

Run the solution as Site Collection Admin.

### Parameters ###

| Parameter | Type | Description|
| :--- | :---: | --- |
| Site Collection Url | Required | Full url of the target site from where obtain the Libraries and List for the report |

### How this Solution works ###

Adds the *Global or SharePoint Admin* as Site Collection Admin, connects to the Site Collection and gets the users which property 'IsSiteAdmin' is set as true.

&nbsp;

&nbsp;

&nbsp;



# Document Library / Item List #

## All Document Libraries / Item Lists of a Site ##

### Requirements ###

Run the solution using an acount with at least *view* permissions. It is recommended to use a Site Collection Admin account.

### Parameters ###

| Parameter | Type | Description|
| :--- | :---: | --- |
| Site Url | Required | Full url of the target site from where obtain the Libraries and List for the report |
| Include System Lists | *Optional* | Report will include [System Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#system-lists) |
| Include Resource Lists | *Optional* | Report will include [Resource Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#resource-lists) |

### How this Solution works ###

It connects to the target site and gets all Document Libraries and Item List from the site.

&nbsp;

&nbsp;

## All Document Libraries / Item Lists of all Site Collections ##

### Requirements ###

Run the solution as Global Admin or SharePoint Admin.

### Parameters ###

| Parameter | Type | Description|
| :--- | :---: | --- |
| Global or SharePotin Admin UPN | Required | It should be the same account you logging when running this solution <br> The solution need to add the account as Site Collection Admin for each Site Collection in order to access its content |
| Remove Admin after finish solution | *Optional* | It will take the solution longer to run |
| Include OneDrive | *Optional* | Includes all OneDrive Sites in the Tenant |
| Include Site Collections | *Optional* | Includes all SharePoint Site Collections in the Tenant |
| Include only Ms365 Group connected Team Sites | *Optional* | It only includes SharePoint Team Site collections connected to a MS365 Group <br> It cannot be combined if OneDrives are included |
| Include System Lists | *Optional* | Report will include [System Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#system-lists) |
| Include Resource Lists | *Optional* | Report will include [Resource Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#resource-lists) |

### How this Solution works ###

Adds the *Global or SharePoint Admin* as Site Collection Admin, connects to the Site Collection and gets all Document Libraries and Item Lists of each Site Colleciton.

&nbsp;

&nbsp;



# File / Item #

## All Files / Items in a Document Library / Item List of a Site ##

### Requirements ###

Run the solution using an acount with at least *view* permissions. It is recommended to use a Site Collection Admin account.

### Parameters ###
| Parameter | Type | Description|
| :--- | :---: | --- |
| Site Url | Required | Full url of the target site from where obtain the Libraries and List for the report |
| List Name | Required | Name of the list from where the solution will get the Files / Items |

### How this Solution works ###

It connects to the target Site and gets all Files / Items from the target Document Library or Item List.

&nbsp;

## All Files / Items in all Document Libraries / Item Lists of a Site ##

### Requirements ###

Run the solution using an acount with at least *view* permissions. It is recommended to use a Site Collection Admin account.

### Parameters ###
| Parameter | Type | Description|
| :--- | :---: | --- |
| Site Url | Required | Full url of the target site from where obtain the Libraries and List for the report |
| Include System Lists | *Optional* | Report will include [System Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#system-lists) |
| Include Resource Lists | *Optional* | Report will include [Resource Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#resource-lists) |

### How this Solution works ###

It connects to the target Site and gets all Files / Items from all the Document Libraries or Item Lists at the target site.

&nbsp;

&nbsp;



# User #

### All Users in a Site ###

### Requirements ###

Run the solution using an acount with at least *view* permissions. It is recommended to use a Site Collection Admin account.

### Parameters ###
| Parameter | Type | Description|
| :--- | :---: | --- |
| Site Url | Required | Full url of the target site from where obtain the Libraries and List for the report |

### How this Solution works ###

It connects to the target Site and gets users registered on the Site independently if the user has access permissions or not

&nbsp;

&nbsp;
