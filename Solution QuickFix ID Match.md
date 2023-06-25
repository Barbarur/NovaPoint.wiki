# Resolve user ID Mismatch

**Solution Code**: *IdMismatchTrouble*

## Requirements

Run the solution as *Global Admin* or *SharePoint Admin*.

<br>

## Parameters

| Parameter                          | Type | Description                                                                                                                                                                                |
| :--------------------------------- | :---: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Affected User UPN                  | Required | UPN of the affected used by the ID Mismatch issue. |
| Affected Site URL                  | Required | URL of the Site where the user has access issues due the ID Mismatch. |
| Global or SharePoint Admin UPN     | Required | Global Admin or SharePoint Admin UPN used to authenticate while running the solution. <br> It will be added as Site Collection Administrator in order to perform the changes on each Site. |
| Remove Admin after finish solution | *Optional* | Removing the above account as Site Collection Administrator after performing the changes on the site.<br> It will take the solution longer to run if selected. |
| Prevent this issue in all Sites    | *Optional* | User ID will be reviewed in every Site Collection and removed if found a mismatch. |
| Run it as Report Mode Only         | *Optional* | The Solution will check if the user has ID Mismatch issue across the Sites in the Tenant. <br> But there won't be any changes on the Sites |
| Site where user has **CORRECT** access | *Optional*\* | Required if choosing the option "Run it as Report Mode Only". <br> The solution will use the ID of the user on this site to cross check with the other Sites. |

<br>

## How this Solution works

1. *Global/SharePoint Admin* will be added as Site Collection Administrator of the *affected site URL*.
2. Affected user is removed as Site Collection Admin and from the user list of the affected Site, and *Global/SharePoint Admin* will be removed if the option is selected.
3. If *Prevent this issue in all Sites* the user will be registered on the *affected site URL* in order to get the correct user ID. Then iterate through all Site Collections, adding *Global/SharePoint Admin* as Site Collection Admin and removing the user from each site where the ID doesn't match. Finally removing the *Global/SharePoint Admin* as Site Collection Admin if the option is selected.