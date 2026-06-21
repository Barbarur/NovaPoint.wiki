# Orphan sites report

**Solution Code**: *OrphanSiteReport*

## Description

This report will look on the Primary Admin for each site and will consider orphan if:
- Primary admin account is deleted.
- Primary admin is a group and group is empty.
- Unable to identify primary admin.

If you need to a report with all Site Collection Admins or additional details, have a look at [Site memberships](https://github.com/Barbarur/NovaPoint/wiki/Solution-Report-MembershipReport) and [User permissions](https://github.com/Barbarur/NovaPoint/wiki/Solution-Report-PermissionsReport) reports.

## Requirements

Run the solution with and account with at least *SharePoint Admin* and *Azure AD* role.

## Parameters

##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

## How this Solution works

1. Collects the required Sites.
2. Checks Primary Admin account (Owner parameter) for each Site collection.
3. Records the information for each action in a CSV file.
