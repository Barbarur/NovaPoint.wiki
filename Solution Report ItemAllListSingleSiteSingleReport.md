## All Files/Items in a Library/List of a Site

## Requirements

Run the solution using an account with at least *Read* permissions, although it is recommended to use a *Site Collection Admin* account.

<br>

## Parameters

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Site URL | **Required** | The URL of the Site Collection or Subsite which information we want the report
| List Name | Required | Name of the list from where the solution will get the Files / Items |

<br>

## How this Solution works

1. It connects to the target **Document Libraries/Item Lists** in the target Site.
2. Collects all **Files/Items** inside.
3. For Items it collects also the all the **Attachment** files in order to measure the size occupied for that Item.
4. Record each **Files/Item** in a CSV file for reporting.
