# Users in a single Site report

**Solution Code**: *UserAllSiteSingleReport*

## Requirements

Run the solution with an account with *Site Collection Admin* role for the target.

<br>

## Parameters

| Parameter | Type | Description|
| :--- | :---: | :--- |
| Site URL | Required | Site URL of the single site to include on the solution

<br>

## How this Solution works

1. Connects to the target site
2. Collects all users registered to the site, this doesn't include the permissions, neither if the users still has permissions to the site or not.