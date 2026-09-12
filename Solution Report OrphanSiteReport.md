# Orphan sites report

**Solution Code**: *OrphanSiteReport*

## Description

This report will look on the Primary Admin for each site and will consider orphan if:
- Primary admin account is deleted.
- Primary admin is a group and group is empty.
- Unable to identify primary admin.

If you need a report with all Site Collection Admins or additional details, have a look at [Site memberships](https://github.com/Barbarur/NovaPoint/wiki/Solution-Report-MembershipReport) and [User permissions](https://github.com/Barbarur/NovaPoint/wiki/Solution-Report-PermissionsReport) reports.

## Requirements

Run the solution with an account with at least *SharePoint Admin* and *Azure AD* role.

## Report

| Column Title | Description |
| :--- | :--- |
| SiteTitle | Name of the site collection. |
| SiteUrl | URL of the site collection. |
| SiteTemplate | Template of the site collection. |
| AdminName | Display name of the Primary Admin. |
| AdminUpnOrId | UPN of the Primary Admin, or its Object ID when the account is a group. |
| AdminLoginName | Login name of the Primary Admin as SharePoint stores it. |
| AdminEmail | Email of the Primary Admin. |
| AdminInfo | Users behind the Primary Admin, when it is a group. |
| AccountType | Whether the Primary Admin is a User, a Security Group or a [Directory Role](https://github.com/Barbarur/NovaPoint/wiki/Definitions#directory-role). |
| Status | Whether the site is considered orphan, and why. |
| Remarks | Any additional information for extended clarification or errors. |

## Parameters

##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

## How this Solution works

1. Collects the required Sites.
2. Checks Primary Admin account (Owner parameter) for each Site collection.
3. Records the information for each action in a CSV file.
