
## Hidden Lists

A hidden library is a library that does not appear in the site contents, the quick launch, or the tree view. A hidden library can still be accessed by its URL or by using SharePoint Designer. You can hide or unhide a library by using the library settings page or by using SharePoint Designer.


## Resource Lists

Collection of lists visible on the site content, but not generally being part of the target information by users when running solutions.

`{ "Form Templates", "Site Assets", "Site Pages", "Style Library" }`

## Site Access

Users with access to the site. This does not include users who have only access to specific locations in the Site. Those users are identified in the Unique Permissions section.

## System Lists

A system list is a library that is created by SharePoint to store system files and settings, such as the Master Page Gallery, the Style Library, or the Site Assets Library. System libraries are usually hidden from the user interface and are not intended for user customization.
[List.IsSystemList Property](https://learn.microsoft.com/en-us/dotnet/api/microsoft.sharepoint.client.list.issystemlist?view=sharepoint-csom)

## Unique Permissions

Locations in the Site which have stopped inheriting permissions from the parent location, they have their own permissions. Users with access to this location might nor have access to the Site.