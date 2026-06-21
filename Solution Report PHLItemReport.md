# Preservation Hold Library report

**Solution Code**: *PHLItemReport*

## Description

Report of files in the Preservation Hold Library across the selected sites.

## Requirements

Run the solution with and account with at least *SharePoint Admin* role.

## Parameters

##### [Preservation Hold Library items](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOPreservationHoldLibraryParameters)
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOTenantSiteUrlsParameters)

## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the Preservation Hold Library.
4. Collects the required Items in the PHL.
5. Records the information for each action in a CSV file.
