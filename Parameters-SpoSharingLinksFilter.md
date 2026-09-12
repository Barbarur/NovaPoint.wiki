# Parameters Sharing links filter

Selects which Sharing links the *Solution* applies to. A link is included only when it matches **all** of the parameters below, so at least one *type* and one *permission* have to be selected for the *Solution* to return anything.

##### Type of Sharing link [*Learn more*](https://learn.microsoft.com/en-us/sharepoint/shareable-links-anyone-specific-people-organization)

| Parameter | Type | Definition |
| :-- | :-: | :-- |
| All Types | *Optional* | Selects the three types below at once. |
| Anyone | *Optional* | It gives access to the item to anyone who has the link.<br>People using an _Anyone_ link don't have to authenticate, and their access can't be audited. |
| Organization | *Optional* | It works for only people inside your Microsoft 365 organization.<br>It doesn't work for guests. |
| Specific people | *Optional* | It only works for the people that users specify when they share the item. |

##### Permissions for the link [*Learn more*](https://support.microsoft.com/en-us/office/share-sharepoint-files-or-folders-1fe37332-0f9a-4719-970e-d2578da4941c)

| Parameter | Type | Definition |
| :-- | :-: | :-- |
| All permissions | *Optional* | Selects the four permissions below at once. |
| Can edit | *Optional* | People can access, can edit and can download. |
| Can review | *Optional* | People can access, can download and make comments, but cannot edit. |
| Can't download | *Optional* | People can access, but cannot edit and cannot download. |
| Can view | *Optional* | People can access and can download, but cannot edit. |

##### Additional filters

| Parameter | Type | Definition |
| :-- | :-: | :-- |
| Created by | *Optional* | User who created the link for the first time. Leave it blank if the filter is not needed.<br>For *Specific people* it doesn't mean this user shared with all the people found inside the link.<br>Other users might have added people on the link afterwards. |
| Number of days old | *Optional* | Age of the link. The *Solution* applies only on links created that number of days ago or earlier. Leave it as 0 to include links of any age. |
