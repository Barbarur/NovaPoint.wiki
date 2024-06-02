
| Parameter                   |          Type           | Definition                                                                                                                                              |
| :-------------------------- | :---------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| All Sites                   | **Required<br> Choice** | The solution will include all Sites as per options below.                                                                                               |
| Include OneDrive            |      *Optional*\*       | Includes all OneDrive Sites in the Tenant.                                                                                                              |
| Include Sites               |      *Optional*\*       | Includes all SharePoint Site Collections in the Tenant.                                                                                                 |
| Only Teams Sites            |       *Optional*        | It only includes SharePoint Team Site collections connected to a MS365 Group. <br> It cannot be combined if OneDrive are included.                      |
| Single Site                 | **Required<br> Choice** | The *Solution* will apply to a single Site only.                                                                                                        |
| Site URL                    |      *Required*\*       | Site URL of the single site to include on the solution.                                                                                                 |
| Include Subsites            |       *Optional*        | Includes all subsites and their children.                                                                                                               |
| List of Sites               | **Required<br> Choice** | The *Solution* will apply to a specific number of sites.A single text file with the list of all sites URLs that wants to be included in the _Solution_. |
| File with the list of sites |      *Optional*\*       | A single text file with the list of all sites URLs.                                                                                                     |
