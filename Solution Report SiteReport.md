# Site Collections & Subsites report

**Solution Code**: *SiteReport*

## Description

- Title
- SiteUrl
- GroupId
- Tempalte
- StorageQuotaGB
- StorageUsedGB
- storageWarningPercentageLevelGB
- LastContentModifiedDate
- LockState
- Remarks

## Requirements

SharePoint Admin Role

## Parameters

- [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-filter)

## How this Solution works

1. It connects to the SharePoint Admin Center and gets all Site Collections as per selection in the Tenant and collects Site Collection parameters.
2. If the any Site data is requested *Global/SharePoint Admin* is added as Site Collection Admin.is required, it adds the *Global or SharePoint Admin* as Site Collection Admin to be able to retrieve the data and removed afterwards if requested.
