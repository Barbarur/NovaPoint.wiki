# Site Collections & Subsites report

**Solution Code**: *SiteAllReport*

## Description

- Title
- SiteUrl
- GroupId
- Tempalte
- StorageQuotaGB
- StorageUsedGB
- storageWarningPercentageLevelGB
- IsHubSite
- LastContentModifiedDate
- LockState
- AccessType
- AccountType
- User
- PermissionsLevel
- Remarks

## Requirements

Run the solution with and account with access to *SharePoint Admin Center*. Access to *Azure AD* would be needed if requesting Site Collection Admins or *Site Access*.

## Parameters

| Parameter | Type |
| :--- | :---: |
| [Admin UPN](https://github.com/Barbarur/NovaPoint/wiki/Definitions#admin-upn) | **Required**
| [Remove Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions#remove-admin) | *Optional*
| [Include OneDrive](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-onedrive) | *Optional*
| [Include Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-sites) | *Optional*
| [Only Teams Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#only-teams-sites) | *Optional*
| [Include Subsites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-subsites) | *Optional*
| [Include Site Admins](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-site-admins) | *Optional*
| [Include Site Access](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-site-access) | *Optional*

## How this Solution works

1. It connects to the SharePoint Admin Center and gets all Site Collections as per selection in the Tenant and collects Site Collection parameters.
2. If the any Site data is requested *Global/SharePoint Admin* is added as Site Collection Admin.is required, it adds the *Global or SharePoint Admin* as Site Collection Admin to be able to retrieve the data and removed afterwards if requested.
