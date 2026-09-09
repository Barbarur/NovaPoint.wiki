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

<br>

## 4. What a Delegated app can actually do

A Delegated app never has more access than the person signed in. The permissions granted in step 2 only decide *which* APIs the app may call on your behalf — what happens on each service is still decided by your user permissions and Entra ID access.

In practice that means:

- **Both sides must allow the action.** If *AllSites.FullControl* is consented but your account is not an admin of a site, the Solution still fails for that site.
- **Admin-scope Solutions need an admin role.** Anything that reads the whole tenant or writes at tenant level expects your account to hold *SharePoint Administrator* (or *Global Administrator*).
- **Your actions are logged as you.** Every change a Solution makes is attributed to the signed-in user, not to the app.
- **Site Collection Admin options apply.** Because the app acts as you, the
  [Add or Remove user as Site Collection Admin](https://github.com/Barbarur/NovaPoint/wiki/Parameters-SPOAdminAccessParameters) options are available and are often what makes a site reachable in the first place.

<br>

## 5. Signing in and the access token cache

Because this is a Delegated app, you will be asked to sign in the first time you run a Solution. Keep *Should NovaPoint cache access token for this client?* enabled to avoid signing in on every run — the token is then stored by the operating system (Windows Credential store, macOS Keychain, Linux keyring).

**Settings** > **Delete Cache** purges the stored tokens for all Delegated apps. Use it when you want to:
- Sign in with a different account,
- Force a fresh sign-in after your permissions or roles changed.

### Roles activated through PIM

If your admin roles are *eligible* rather than permanently assigned and you activate them through **Privileged Identity Management (PIM)**, Microsoft does not always issue NovaPoint a new access token that carries the freshly activated role. The cached token is still valid — it simply predates the activation — so Solutions keep failing with *access denied* or *401 / 403* errors even though the Entra ID portal shows the role as active.

If that happens:

1. Confirm in [Entra ID](https://entra.microsoft.com/) that the role activation is **Active**, not just **Eligible** or pending approval.
2. In NovaPoint, go to **Settings** and click **Delete Cache**.
3. Run the Solution again and sign in when prompted. The new token is issued after the activation and includes the role.

The same applies in reverse: after a PIM activation expires, a cached token may keep working for a while. Delete the cache if you want NovaPoint to reflect your current roles exactly.

<br>

Your app is now ready. Head back to [Setup](https://github.com/Barbarur/NovaPoint/wiki/Start-Setup) to install NovaPoint (if you haven't yet) and run your first Solution.
