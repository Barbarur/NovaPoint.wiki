# Report of all Site Collections and Subsites

**Solution Code**: *SiteAllReport*

### Requirements ###

Run the solution with and account with access to *SharePoint Admin Center*. Access to *Azure AD* would be needed if requesting Site Collection Admins or *Site Access*.

<br>

## Parameters

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Include OneDrive | *Optional* | Includes all OneDrive Sites in the Tenant |
| Include Site Collections | *Optional* | Includes all SharePoint Site Collections in the Tenant |
| Include only MS365 Group connected Team Sites | *Optional* | It only includes SharePoint Team Site collections connected to a MS365 Group <br> It cannot be combined if OneDrive are included |
| Global or SharePoint Admin UPN | *Optional*\* | ***Required if selecting any of the options below*** <br>Global Admin or SharePoint Admin UPN used to authenticate while running the solution.<br> It will be added as Site Collection Administrator in order to perform the changes on each Site. |
| Remove Admin after finish solution | *Optional* | It removes the above user UPN as Site Collection Administrator from each site collection |
| Include Site Collection Admins | *Optional* | Includes all Site Collection Administrators for each Site Collection on the report |
| Include Site Access | *Optional* | Includes user who has access to the site |
| Include Subsites | *Optional* | Includes all subsites and their children

<br>

## How this Solution works

1. It connects to the SharePoint Admin Center and gets all Site Collections as per selection in the Tenant and collects Site Collection parameters.
2. If the any Site data is requested *Global/SharePoint Admin* is added as Site Collection Admin.is required, it adds the *Global or SharePoint Admin* as Site Collection Admin to be able to retrieve the data and removed afterwards if requested.
