# Parameters Recycle bin items filter

| Parameter | Type | Definition |
| :--- | :--: | :--- |
| All items | **Required<br> Choice** | The solution apply to all recycle bin items. |
| Filter items | **Required<br> Choice** | The solution apply to only to the recycle bin items matching the below parameters\. |
| First Stage | **Required<br> Choice** | *Solution* will take effect on the first stage of the recycle bin. |
| Second Stage | **Required<br> Choice** | *Solution* will take effect on the second stage of the recycle bin. |
| Deleted After | *Optional* | The *Solution* will apply only on files from recycle bin deleted after the specified date in UTC. |
| Deleted Before | *Optional* | The *Solution* will apply only on files from recycle bin deleted before the specified date in UTC. |
| Deleted By Email | *Optional* | ## Deleted By Email<br>The *Solution* will apply only on files from recycle bin deleted by a specific user identified by the email. |
| Original Location | *Optional* | The *Solution* will apply only on files from recycle bin deleted which original location match with the [Server relative path](https://github.com/Barbarur/NovaPoint/wiki/Definitions#server-relative-url) added. Leave it blank if no need to use this filter. |
| File Size Mb | *Optional* | Size in Mb to be used as filter by the *Solution*. If not need to use it leave it as 0. |
| File Size above | *Required*\* | The *Solution* will apply only on files which size is greater than the specified size. |
| File Size below | *Required*\* | The *Solution* will apply only on files which size is smaller than the specified size. |
