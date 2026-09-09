# Setup

Follow these steps to connect **NovaPoint** to your SharePoint Online tenant.

## 1. Install NovaPoint

[Download](https://github.com/Barbarur/NovaPoint/releases/latest) the installer (*NovaPointSetup.msi*) for the latest version of **NovaPoint** and run it.

## 2. Register an app on Entra ID

**NovaPoint** connects to your tenant through an app you register in Entra ID. Pick the type that fits how you want to run your Solutions:

- **[Delegated app](https://github.com/Barbarur/NovaPoint/wiki/Start-RegisterDelegatedApp)** — acts as the signed-in user; best for interactive, day-to-day use.
- **[App-Only app](https://github.com/Barbarur/NovaPoint/wiki/Start-RegisterApp-Only)** — acts with its own identity using a certificate; best for unattended work.

Not sure which to choose? See [Understanding Entra ID App Types](https://github.com/Barbarur/NovaPoint/wiki/Definitions-EntraIdApps). Each page ends by showing how to enter the app details on NovaPoint's **Settings** page.

## 3. Run a Solution

Open **NovaPoint** and on the left navigation pane you can access the different group of solutions available. Once you select which solution you want to run, you will need to fill up the solution form with the information required and select the desired options to run the *Solution*.

At the top-right of each solution form, you can see the button *Learn More* which will redirect you to the documentation of that specific *Solution*.

## Solutions fail with *access denied*?

With a **Delegated** app the signed-in user's own access decides what each Solution can do, and the access token is cached between runs. If you have just been granted a permission or activated an admin role — especially through **Privileged Identity Management (PIM)** — the cached token may still be the old one. Go to **Settings** > **Delete Cache** and sign in again. Details: [Signing in and the access token cache](https://github.com/Barbarur/NovaPoint/wiki/Start-RegisterDelegatedApp#5-signing-in-and-the-access-token-cache).
