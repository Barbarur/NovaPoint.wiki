# Solution Outputs

Every run of a *Solution* writes its own folder, so runs never overwrite each other.

## Where the files are written

```
<Documents>/NovaPoint/<SolutionCode>/<yyMMddHHmmss>/
```

`<SolutionCode>` is the code shown at the top of every *Solution* page, and `<yyMMddHHmmss>` is the UTC time the run started. On Windows and macOS `<Documents>` is your *Documents* folder; on Linux it is `~/Documents`.

Inside that folder every file is named `<SolutionCode>_<yyMMddHHmmss>_<Kind>`, i.e.:

```
Documents/NovaPoint/SiteReport/250928143012/
├── SiteReport_250928143012_Logs.txt
└── SiteReport_250928143012_Report.csv
```

The **Solution folder** button on the progress view opens that folder. It becomes available once the run has finished.

<br>

## Logs File

`..._Logs.txt` contains all the activities performed by the *Solution*. Its value is for troubleshooting in case of the solution having issues while running.

<br>

## Report Files

`..._Report.csv` contains the information of the major activities performed by the *Solution*. The columns of each one are documented on its own *Solution* page, under *Report*.

Some *Solutions* write more than one report:

| Solution | Files |
| :-- | :-- |
| [Page assets](https://github.com/Barbarur/NovaPoint/wiki/Solution-Report-PageAssetsReport) | `..._PageAssetsReport.csv` and `..._UnusedAssetsReport.csv` |
| [Intune Managed Devices](https://github.com/Barbarur/NovaPoint/wiki/Solution-GetManagedDevices) | `..._Report.csv` and `..._Summary.csv` |
| [Add users to groups by installed app](https://github.com/Barbarur/NovaPoint/wiki/Solution-AddUsersToGroupInstalledApps) | `..._Report.csv` and `..._Summary.csv` |

### Opening a report in Excel

To ensure the data is correctly formatted follow below steps:
- Open Excel and create new blank workbook.
- Click on the tab *Data* and select *Get Data > From File > From Text/CSV*.
- Select the .csv files report.
- At the File Origin drop-down select the encoding you need/prefer (i.e. UTF-8)
- Click on Load.

### When a run fails

Report rows are collected while the *Solution* runs and written to the CSV when it ends. A *Solution* that fails or is cancelled still writes what it had collected up to that point, so a partial report is normal after an error — the reason is at the end of the log file, and usually on the `Remarks` column of the last rows too.

The only thing lost is a report that never reached its end, such as the `..._Summary.csv` above, which is only written once the *Solution* completes.

<br>

## Crash Reports

If **NovaPoint** itself fails, rather than a *Solution*, it writes a crash report to:

```
<Documents>/NovaPoint/CrashReport/<yyMMddHHmmss>_<Name>_v<Version>.Log
```

The first line is the version of NovaPoint that produced it. Attach the file when you [report a bug](https://github.com/Barbarur/NovaPoint/issues).

A stack trace is only meaningful for the build that produced it, so crash reports left by an earlier version are deleted when you start a newer one. Copy any report you still need before upgrading.

<br>

## Other locations

Reports are accumulated in a working database while the *Solution* runs, at `<LocalAppData>/NovaPoint/cache/sqlite` on Windows and `$XDG_CACHE_HOME/NovaPoint` (or `~/.cache/NovaPoint`) on macOS and Linux. It is cleared at the end of every run and holds no results afterwards — the CSV files above are the output to keep.

Your app settings are stored separately, at `<LocalAppData>/NovaPoint/config` on Windows and `~/.local/share/NovaPoint/config` on macOS and Linux.
