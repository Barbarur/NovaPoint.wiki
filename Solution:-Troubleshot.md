# User #

## ID Mismatch ##

### Requirements ###

Run the solution as Global Admin or SharePoint Admin.

### Parameters ###

| Parameter | Type | Description|
| :--- | :---: | --- |
| Affected User UPN | Required | User UPN who is having the ID Mismatch issue |
| Affected Site Url | Required | Full url of the Site where the user has an ID Mismatch issue |
| Global or SharePotin Admin UPN | Required | Full url of the target site from where obtain the Libraries and List for the report |
| Remove Admin after finish solution | *Optional* | It will take the solution longer to run |
| Prevent this issue in all Sites | *Optional* | Affected user will be removed from every Site in the Tenant where user is registered with the incorrect ID |


### How this Solution works ###

Affected user is removed as Site Collection Admin and from the user list of the affected Site. If *Prevent this issue in all Sites*	the user will be registered on the affected site in order to get the correct user ID. Then it will iterate through all Site Collecitons and remove the user from the Site user list and as Site Collection Admin.

&nbsp;

&nbsp;

