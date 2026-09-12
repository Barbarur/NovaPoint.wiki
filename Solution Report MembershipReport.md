# Site Membership report

**Solution Code**: *MembershipReport*

## Description

This report will provide the list of users inside each of the Membership groups for the target sites.

## Requirements

Run the solution with an account with at least *SharePoint Admin* and *Azure AD* role.

## Report

One row per site and membership group selected on the *Membership filter*.

| Column Title | Description |
| :--- | :--- |
| SiteTitle | Name of the site. |
| SiteUrl | URL of the site. |
| SiteTemplate | Template of the site. |
| IsSubsite | Whether the row is a subsite. |
| Membership | Which group this row reports: *Site Admins*, *Owners*, *Members*, *Site Owners*, *Site Members* or *Site Visitors*. |
| AccountType | Whether the members are Users, a Security Group or a [Directory Role](https://github.com/Barbarur/NovaPoint/wiki/Definitions#directory-role). |
| Users | Users of that membership group. |
| Remarks | Any additional information for extended clarification or errors. |

A site with no default *Owners*, *Members* or *Visitors* group — common on classic sites — is reported as *No group associated* instead of as an error. A subsite inheriting its permissions is reported as *Inherits Site Membership*.

## Parameters

##### Membership filter

| Parameter | Type | Definition |
| :-- | :-: | :-- |
| Owners | *Optional* | Owners of the Microsoft 365 group connected to the site. Selected by default. |
| Members | *Optional* | Members of the Microsoft 365 group connected to the site. |
| Site Admins | *Optional* | Site Collection Administrators of the site. Selected by default. |
| Site Owners | *Optional* | Users of the site's default *Owners* SharePoint group. |
| Site Members | *Optional* | Users of the site's default *Members* SharePoint group. |
| Site Visitors | *Optional* | Users of the site's default *Visitors* SharePoint group. |

*Owners*, *Members* and *Site Admins* only apply to site collections. *Owners* and *Members* additionally require the site to be connected to a Microsoft 365 group, so they return nothing for OneDrive or for sites with no group.

A subsite is reported only for *Site Owners*, *Site Members* and *Site Visitors*, and only when it has unique permissions; otherwise it is reported as *Inherits Site Membership*.

##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)


## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin if required.
3. Iterates through each site getting the membership users and connect with Entra ID for getting users of any MS365 group or Security Group. [Directory Roles](https://github.com/Barbarur/NovaPoint/wiki/Definitions#directory-role) are reported without listing their users.
4. Removes account as Site Collection Admin if required.
5. Records the information for each action in a CSV file.
