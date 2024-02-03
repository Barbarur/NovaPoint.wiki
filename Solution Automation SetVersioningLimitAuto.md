# Set versioning limit

**Solution Code**: *SetVersioningLimitAuto*

## Requirements

Run the solution with and account with at least *SharePoint Admin* role.

## Parameters

##### Actions
| Parameter | Type | Description|
| :--- | :---: | :--- |
| Library major versioning limit | **Required** | Number of major versioning limit to set for the Document Libraries.
| Library major versioning limit | **Required** | Number of draft versioning limit to set for the Document Libraries.
| Library major versioning limit | **Required** | Number of major versioning limit to set for the Item Lists.
##### [Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-collection-admin)
##### [Site filter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-site-filter)
##### [Library and List filter](https://github.com/Barbarur/NovaPoint/wiki/Definitions-library-and-list-filter)


## How this Solution works

1. Collects the required Sites.
2. Add account as Site Collection Admin.
3. Collects the required Lists/Libraries.
4. Set the versioning limits for each library and list.
5. Records the information for each action in a CSV file.