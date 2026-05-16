# Understanding Entra ID App Types

When granting permissions to an application in Microsoft Entra ID, you will encounter two distinct API models. Choosing the correct one depends entirely on who or what needs to authenticate.

This article clarifies the naming, the differences, and how to configure each type for your desktop app.

## The Two App Types
### 1. Delegated Permissions (Delegated app)
The app acts on behalf of a signed-in user.

How it works:
- A user must interactively sign in.
- The app inherits exactly what that user is allowed to do.
- If the user cannot access a resource, the app cannot either.

When to choose this for your desktop app:
- Your app needs to access only the resources the user has already access.
- You want individual user identities to appear in audit logs.

### 2. Application Permissions (App-Only)
The app acts with its own identity, independent of any user.

How it works:
- No user signs in.
- The app uses its own client credential (certificate).
- Permissions are granted directly to the app via admin consent.

When to choose this for your desktop app:
- You need to access tenant-wide data regardless of which user is present.
- The operation shouldn't be linked to a single user account.


## Configuration Summary

| | Delegated permissions | Application permissions |
| :--- | :-- | :--- |
| Needs a certificate | No | Yes
| User sees login prompt  | Yes | No
| Admin consent required | Only for sensitive scopes | Always
