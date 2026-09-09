# Site Membership report

**Solution Code**: *MembershipReport*

## Description

This report will provide the list of users inside each of the Membership groups for the target sites.

## Requirements

Run the solution with an account with at least *SharePoint Admin* and *Azure AD* role.

## Parameters

##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)


## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin if required.
3. Iterates through each site getting the membership users and connect with Entra ID for getting users of any MS365 group or Security Group. [Directory Roles](https://github.com/Barbarur/NovaPoint/wiki/Definitions#directory-role) are reported without listing their users.
4. Removes account as Site Collection Admin if required.
5. Records the information for each action in a CSV file.
