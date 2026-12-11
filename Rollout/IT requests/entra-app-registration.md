# Robotics-AI web app: app registration in Microsoft Entra ID

The Robotics-AI web app lets Skalar colleagues sign in with their own Skalar Microsoft account (the one they use for
Outlook and Teams). For that it needs an **app registration** in Skalar's Microsoft Entra ID. The web app itself is
ready (decision 13 in `decisions.md`); it only needs the two ids the registration produces.

This page is the technical reference for creating the registration, for Joost once he has the access, or for IT. The
request to IT itself is the short list in `what-we-need.md`.

## What to create

1. **App registrations → New registration**
   - Name: `Robotics-AI`
   - Supported account types: **Accounts in this organizational directory only** (Skalar only, single tenant).
   - Redirect URI: platform **Single-page application (SPA)**, `http://localhost:5173` (the development address), and
     the server's address `http://<server>:5190` once the server has a name.
     The outside address is added later, when there is one.

2. **Expose an API**
   - Application ID URI: accept the proposed `api://<application (client) id>`.
   - Add a scope:
     - Scope name: `access_as_user`
     - Who can consent: **Admins and users**
     - Admin consent display name: `Use Robotics-AI as the signed-in user`
     - Admin consent description: `Lets the Robotics-AI page call its own back end on behalf of the signed-in user.`
     - State: Enabled

3. **Roles: not yet.** Which roles there are and how people get them is decided by Joost once he has access to Entra
   ID and has seen how other applications at Skalar handle roles. The web app's four roles (General, Support,
   Engineering, Admin) are placeholders until then. Whatever is chosen, the web app reads the role from the sign-in's
   `roles` claim; someone without a role is treated as General.

4. **API permissions**: the default `Microsoft Graph / User.Read` is enough. Please **grant admin consent for Skalar**, so
   colleagues are not asked to consent the first time they sign in.

5. **Owners**: add Joost Essebaggers as an owner, so he can add the server's address and set up the roles later.

6. **Enterprise applications → Robotics-AI**
   - **Assignment required**: **Yes** during the pilot, so only the people and groups assigned can sign in.
   - **Users and groups**: assign Joost Essebaggers; the pilot group (RBTAI-49) follows.

No client secret or certificate is needed: the page signs in with Microsoft directly, and the back end only checks the
tokens Microsoft signs.

## What to send back

From the registration's **Overview** page:

- **Directory (tenant) ID**
- **Application (client) ID**

Neither is a secret: both appear in the address of Microsoft's login page anyway.

## Alternative

Instead of creating the registration, IT can give Joost the **Application Developer** role (ideally time-limited
through Privileged Identity Management, which Skalar's Entra ID P2 includes), so he can create and maintain it himself
following this page.

## After the ids arrive (for whoever runs the web app)

Put them in the back end's settings (`backend/RoboticsAI.WebAPI/appsettings.json`, or `appsettings.Development.json`
on a development machine):

```json
"EntraId": {
  "TenantId": "<Directory (tenant) ID>",
  "ClientId": "<Application (client) ID>",
  "Scope": "access_as_user"
}
```

On the server they go in `app\appsettings.Local.json` instead (`docs/server.md` in robotics-ai-web).

Restart the back end. The page then shows **Sign in with Microsoft**, and every request carries the user's Microsoft
token; the development sign-in is no longer used.
