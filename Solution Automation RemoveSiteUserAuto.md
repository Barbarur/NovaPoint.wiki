# Remove a user from all Site Collections

**Solution Code**: *RemoveSiteUserAuto*

## Requirements

Run the solution with and account with access to *SharePoint Admin Center*.

## Parameters

| Parameter | Type |
| :--- | :--: |
| Target user UPN | **Required** |
| [Admin UPN](https://github.com/Barbarur/NovaPoint/wiki/Definitions#admin-upn) | **Required** |
| [Remove Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions#remove-admin) | *Optional* |
| [All Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#all-sites) | **Required<br> Choice** |
| [Include OneDrive](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-onedrive) | *Optional* |
| [Include Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-sites) | *Optional* |
| [Only Teams Sites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#only-teams-sites) | *Optional* |
| [Single Site](https://github.com/Barbarur/NovaPoint/wiki/Definitions#single-site) | **Required<br> Choice** |
| [Site URL](https://github.com/Barbarur/NovaPoint/wiki/Definitions#site-url) | *Required*\* |
| [Include Subsites](https://github.com/Barbarur/NovaPoint/wiki/Definitions#include-subsites) | *Optional* |


## How this Solution works

1. Collects the required Sites.
2. Add account used to run the solution as Site Collection Admin
3. Check is the user is on the User list of the site.
4. If the user if found on the site, it will be removed.
5. Clear the items from the recycle bin
6. Record the information for each action in a CSV file.
