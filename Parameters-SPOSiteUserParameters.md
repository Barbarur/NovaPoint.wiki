# Parameters Users and Groups

| Parameter | Type | Definition |
| :--- | :--: | :--- |
| All Users | **Required<br> Choice** | The solution will include all |
| Single User | **Required<br> Choice** | The _Solution_ will apply to a single user only. |
| Target user UPN | *Optional*\* | UPN of the user where the _solution_ will apply. |
| All guests | **Required<br>Choice** | The _Solution_ will apply to all external users. |
| System groups | **Required<br>Choice**  | The _solution_ will apply to target system groups below. |
| Everyone | _Optional_ | Includes internal and external users. |
| Everyone except external users | _Optional_ | Includes only internal users. |
| Detailed | Optional | When not selecting *All users* the solution will check if the target user is registered on the site. If user is found, then the solution processes the site checking all the permissions the user might have.<br>It can happen in specific occasions that user has permissions to a site/library/folder, but never access it, on this scenario the user is not registered on the site and the solution might not find it.<br>The **Detailed** will cover this scenario to ensure users' permissions with access but that never accessed the site are also included. |
