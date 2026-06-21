# Parameters Site filter

| Parameter                   |          Type           | Definition                                                                                                                                              |
| :-------------------------- | :---------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ActiveSites                 | **Required<br> Choice** | The solution will include all Sites as per options below.                                                                                               |
| Include OneDrive            |       *Optional*        | Includes all OneDrive Sites in the Tenant.                                                                                                              |
| Include all Sites           |       *Optional*        | Modern Includes all SharePoint Site Collections in the Tenant.                                                                                          |
| Team sites                  |       *Optional*        | Modern Teams sites connected to a MS365 Group.                                                                                                          |
| Team sites (with Teams)     |       *Optional*        | Modern Teams sites connected to a MS365 Group and to a MS Teams.                                                                                        |
| Team sites (no group)       |       *Optional*        | Modern Teams sites not connected to a MS365 Group.                                                                                                      |
| Communication sites         |       *Optional*        | Modern Communication Site.                                                                                                                              |
| Channel sites               |       *Optional*        | Site Collections linked to a Private or Shared channel from MS Teams.                                                                                   |
| Classic sites               |       *Optional*        | All Classic sites.                                                                                                                                      |
| Single Site                 | **Required<br> Choice** | The *Solution* will apply to a single Site only.                                                                                                        |
| Site URL                    |       *Required*        | Site URL of the single site to include on the solution.                                                                                                 |
| List of Sites               | **Required<br> Choice** | The *Solution* will apply to a specific number of sites. A single text file with the list of all sites URLs that wants to be included in the _Solution_. |
| File with the list of sites |       *Optional*        | A single text file with the list of all sites URLs.                                                                                                     |
| Include Subsites            |       *Optional*        | Includes all subsites and their children.                                                                                                               |
Please note that you might get sites which are not visible from SharePoint Admin Center. Microsoft has documented Site Collections are not visible based on their template; [Manage sites in the SharePoint admin center](https://learn.microsoft.com/en-us/sharepoint/manage-sites-in-new-admin-center)
