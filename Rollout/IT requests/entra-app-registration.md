# Robotics-AI web app: app registration in Microsoft Entra ID

The Robotics-AI web app lets Skalar colleagues sign in with their own Skalar Microsoft account (the one they use for
Outlook and Teams). For that it needs an **app registration** in Skalar's Microsoft Entra ID. The web app itself is
ready (decision 13 in `decisions.md`); it only needs the two ids the registration produces.

This page is the request to IT: what to create, and what to send back.

## What to create

1. **App registrations → New registration**
   - Name: `Robotics-AI`
   - Supported account types: **Accounts in this organizational directory only** (Skalar only, single tenant).
   - Redirect URI: platform **Single-page application (SPA)**, `http://localhost:5173` (the development address), and
     the server's address `http://<server>:5190` once the server from the other request (`server.md`) has a name.
     The outside address is added later, when there is one.

2. **Expose an API**
   - Application ID URI: accept the proposed `api://<application (client) id>`.
   - Add a scope:
     - Scope name: `access_as_user`
     - Who can consent: **Admins and users**
     - Admin consent display name: `Use Robotics-AI as the signed-in user`
     - Admin consent description: `Lets the Robotics-AI page call its own back end on behalf of the signed-in user.`
     - State: Enabled

3. **App roles** (Create app role, four times). Allowed member types: **Users/Groups**. The **value** must be exactly as
   below; the web app reads it.

   | Display name | Value | Description |
   |---|---|---|
   | General | `General` | Questions about robots, orders and logs; no implementation detail. |
   | Support | `Support` | General, plus full technical detail (settings, sequences, code). |
   | Engineering | `Engineering` | Support, plus feasibility and implementation. |
   | Admin | `Admin` | Engineering, plus all conversations, feedback, budgets and the answer tests. |

   Someone who signs in without a role is treated as General.

4. **API permissions**: the default `Microsoft Graph / User.Read` is enough. Please **grant admin consent for Skalar**, so
   colleagues are not asked to consent the first time they sign in.

5. **Owners**: add Joost Essebaggers as an owner, so he can add the server's address and change the roles later.

6. **Enterprise applications → Robotics-AI**
   - **Assignment required**: **Yes** during the pilot, so only the people and groups assigned below can sign in.
   - **Users and groups**: assign Joost Essebaggers the **Admin** role. Further people or groups are added for the pilot
     group (RBTAI-49); with Entra ID P2, whole groups can be assigned to a role.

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
