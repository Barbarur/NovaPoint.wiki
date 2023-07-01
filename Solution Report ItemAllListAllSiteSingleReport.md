## All Files/Items in all Libraries/Lists of a Site

## Requirements

Run the solution using an account with at least *Read* permissions, although it is recommended to use a *Site Collection Admin* account.

<br>

## Parameters

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Site URL | **Required** | The URL of the Site Collection or Subsite which information we want the report
| Include System Lists | *Optional* | Report will include [System Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#system-lists) |
| Include Resource Lists | *Optional* | Report will include [Resource Lists](https://github.com/Barbarur/NovaPoint/wiki/Definitions#resource-lists) |

<br>

## How this Solution works

1. It connects to the target Site and gets all **Document Libraries** and **Item Lists** in the Site.
2. Iterate through the different libraries and list and collects all **Files** and **Items** inside each. 
3. For Items it collects also the all the **Attachment** files in order to measure the size occupied for that Item.
