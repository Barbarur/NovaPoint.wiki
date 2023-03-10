# Site Collection and Subsite #

## All site collections in the tenant ##
### Parameters ###
| Parameter | Type | Description|
| :--- | :---: | --- |
| Include Site Collection Admins | *Optional* | Includes all Site Collection Administrators for each Site Collection on the report |
| Global or SharePotin Admin UPN | *Optional* | *Required including Site Collection Admins to the report* <br> It should be the same account you logging when running this solution |
| Remove Admin after finish solution | *Optional* | It removes the above user UPN as Site Collection Administrator from each site collection |
| Include OneDrive | *Optional* | Includes all OneDrive Sites in the Tenant |
| Include Site Collections | *Optional* | Includes all SharePoint Site Collections in the Tenant |
| Include only Ms365 Group connected Team Sites | *Optional* | It only includes SharePoint Team Site collections connected to a MS365 Group <br> It cannot be combined if OneDrives are included |

&nbsp;

### How this Solution works ###

It connects to the SharePoint Admin Center and retrives all Site Collections in the Tenant and basic properties.

&nbsp;

&nbsp;

# Document Library / Item List #

## all lists in a single site collections ##
| Parameter | Type | Description|
| :--- | :---: | --- |
| Site URL | Required | X |
| Include System Lists | *Optional* | X |
| Include Source Lists | *Optional* | X |

&nbsp;

## all lists in all site collections ##
| Parameter | Type | Description|
| :--- | :---: | --- |
| Global or SharePotin Admin UPN | Required | X |
| Remove Admin after finish solution | *Optional* | It will take the solution longer to run |
| Include OneDrive | *Optional* | X |
| Include Site Collections | *Optional* | X |
| Include only Ms365 Group connected Team Sites | *Optional* | It cannot be combined if OneDrives are included |
| Include System Lists | *Optional* | X |
| Include Source Lists | *Optional* | X |

&nbsp;

&nbsp;

# File / Item #

## Item for a single list in a site ##
| Parameter | Type | Description|
| :--- | :---: | --- |
| Site URL | Required | X |
| List Name | Required | X |

&nbsp;

## Item for all list in a site ##
| Parameter | Type | Description|
| :--- | :---: | --- |
| Site URL | Required | X |
| Include System Lists | *Optional* | X |
| Include Source Lists | *Optional* | X |

&nbsp;

&nbsp;

# User #

### Set Admin for all Site Collections ###
| Parameter | Type | Description|
| :--- | :---: | --- |
| Site URL | Required | X |
