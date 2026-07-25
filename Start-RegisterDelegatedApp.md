# Register a Delegated App

A **Delegated** app signs in as *you* (or whoever runs it) and can only do what that user is
allowed to do. Use it for interactive, day-to-day work where actions should be tied to a real
user account. For the difference between app types, see
[Understanding Entra ID App Types](https://github.com/Barbarur/NovaPoint/wiki/Definitions-EntraIdApps).

<br>

## 1. Register the App on Entra ID

1. Sign in to [Entra ID](https://entra.microsoft.com/).

2. If you have access to multiple tenants, use the *Directories + subscriptions* filter in the top menu to switch to the tenant where you want to register the application.

3. Go to **App registrations** > **New registration**.

4. Fill in the ***Register an application*** form:
   - Enter a display **Name** for the application (e.g. *NovaPoint Delegated*).
   - Under *Supported account types*, select **Accounts in this organizational directory only**. [This can be changed later if needed](https://learn.microsoft.com/en-us/azure/active-directory/develop/howto-modify-supported-accounts).
   - Under *Redirect URI*, select **Public client/native (mobile & desktop)** and enter `http://localhost/`.

5. Click **Register**.

![AppRegister](https://github.com/Barbarur/NovaPoint/blob/main/res/doc/AppRegister.png)

[More information regarding app registration](https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)

<br>

## 2. Provide permissions to the App

> [!NOTE]
> These permissions cover every Solution, so they may be more than a specific Solution needs. Each Solution's own page lists the minimal permissions it requires.

1. Open your App in **App registrations** (you may already be there from the previous step).

2. On the left, click **API permissions**.

3. Click **Add a permission** and add the following **Delegated** permissions:
   - **Microsoft Graph** → Delegated
     - *Directory.ReadWrite.All*
     - *User.Read*
   - **SharePoint** → Delegated
     - *AllSites.FullControl*

4. Click **Grant admin consent for *\<your tenant\>***.

> [!NOTE]
> Some of the newer Directory and Device Management Solutions need extra **Delegated** permissions (for example *Application.Read.All*, *AuditLog.Read.All* or *DeviceManagementManagedDevices.Read.All*). Add them only if you plan to use those Solutions — each one is listed on its own page.

> [!NOTE]
> *Add users to groups by installed app* is the only Solution that **writes** group membership. The *Directory.ReadWrite.All* permission above already allows this; grant the narrower *GroupMember.ReadWrite.All* instead if you prefer to keep the App to the least privilege it needs.

![AppAPIPermissions](https://github.com/Barbarur/NovaPoint/blob/main/res/doc/AppAPIPermissions.png)

<br>

## 3. Configure the App in NovaPoint

1. Open **NovaPoint** and go to the **Settings** page.

2. Add a new **Delegated** app and fill in:

| Setting | Where to find this value |
| :-- | :-- |
| Name | Any label you choose to identify this app in NovaPoint. |
| Tenant ID | *Entra ID > App registrations > your App > Overview* > **Directory (tenant) ID** |
| Client ID | *Entra ID > App registrations > your App > Overview* > **Application (client) ID** |

3. Save the settings.

> [!NOTE]
> Because this is a Delegated app, you will be asked to sign in the first time you run a Solution. Enable **Save Access Token** to avoid signing in every time. To switch the account used, run **Delete Cache** so the stored credentials are purged and you can authenticate again.

Your app is now ready. Head back to [Setup](https://github.com/Barbarur/NovaPoint/wiki/Start-Setup) to install NovaPoint (if you haven't yet) and run your first Solution.
