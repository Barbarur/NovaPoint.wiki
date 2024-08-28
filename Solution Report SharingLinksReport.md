# Sharing Links Report

**Solution Code**: *SharingLinksReport*

## Description

It will generate a report with the information of all sharing links on the selected sites.

## Requirements

Run the solution with and account with at least *SharePoint Admin* role.

## Parameters

##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-collection-admin)

##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-filter)


## How this Solution works

1. Collects the required Sites.
2. If the Solution requires to include Site Collection Admins or Subsites, it will add account as Site Collection Admin.
3. Iterates through each site collecting the SharePoint links per site.
4. Removes account as Site Collection Admin if required.
5. Records the information for each action in a CSV file.
