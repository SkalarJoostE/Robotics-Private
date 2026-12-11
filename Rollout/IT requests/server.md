# Robotics-AI web app: the server

The Robotics-AI web app answers colleagues' questions about Skalar's robots: general questions from the written
knowledge, and questions about one robot from its own software and logs. It runs on one Windows machine inside the
Skalar network and is used in the browser. This page is the request to IT for that machine and its access.

The sign-in is a separate request: `entra-app-registration.md`, next to this page.

For the pilot the web app only has to be reachable **inside** the Skalar network. Access from outside without VPN
(the Entra application proxy) comes later and is not part of this request.

## 1. The machine

A Windows VM inside the Skalar network: Windows Server 2022 or newer (Windows 11 works too), 64-bit.

Suggested size, based on what the web app holds today:

| | Suggested | Why |
|---|---|---|
| Processor | 4 vCPU | Each question in progress runs its own Claude Code process; the search model runs on the processor. |
| Memory | 16 GB | The search model takes about 2 GB in memory; each running question adds its own process. |
| Disk | 100 GB data disk (for example `D:`) | Search model 2.2 GB; workspace copy about 0.3 GB; every question about a robot gets a copy of that robot's software (180–260 MB each), kept up to 30 days and capped at 20 GB in total; database and uploaded robot logs grow slowly. |

No IIS, SQL Server or .NET runtime is needed: the web app is one self-contained program that runs as a Windows
service and serves the page itself.

## 2. The service account

The web app and its nightly update run as one **domain account**, for example `svc-robotics-ai`:

- A normal domain account with a password, **not a group-managed service account**: the installer asks for the
  password to register the service, and the account's stored credentials (the API key, SVN, Bitbucket) are saved by
  signing in as that account once.
- The right **Log on as a service** on the machine.
- The right **Log on as a batch job**, for the nightly update (a scheduled task under the same account).
- Not a local administrator. The installation itself is run once by an administrator.
- Full control over the install folder (for example `D:\Robotics-AI`); nothing else on the machine.

## 3. Access the account needs

| What | Where | Why |
|---|---|---|
| **SVN, read only** | `https://172.16.0.17/svn/SPD_Projects/` (port 443) | A question about a robot checks that robot's software out of SVN. A read-only SVN user for the service account is enough; it never commits. |
| **Bitbucket, read only** | `https://bitbucket.org/skalaranalytical/robotics-ai.git` | The nightly update pulls the released knowledge (the Robotics-AI workspace). An access key or app password with read rights on that one repository. Joost can create it; IT only needs to allow the traffic. |
| **Anthropic API** | `https://api.anthropic.com` (outbound, port 443) | The AI that writes the answers. The API key is the company's API account (a separate request, RBTAI-35); it is stored in the account's Windows Credential Manager, never in a file. |
| **Microsoft sign-in** | `https://login.microsoftonline.com` (outbound, port 443) | The web app checks the sign-in tokens against Microsoft's published keys. |

## 4. Network

- **Inbound TCP 5190** from the Skalar network to the machine. Colleagues open `http://<server>:5190` in their
  browser. The port can be changed if 5190 is taken.
- Nothing else inbound.

## 5. Backups

Back up nightly, keep as your standard policy:

- `D:\Robotics-AI\data\robotics-ai.db`: users, budgets, conversations, feedback, the cost ledger.
- `D:\Robotics-AI\data\deep-dives\`: the robot logs colleagues uploaded. These cannot be fetched again. (The robot
  software copies in the same folders can be left out if that is easier: they are checked out again when needed.)
- `D:\Robotics-AI\app\appsettings.Local.json`: the server's own settings (no secrets in it).

Everything else is rebuilt from SVN, Bitbucket or a new version.

## Who does what

| IT | Joost (Software) |
|---|---|
| The VM (section 1) | Installs Git, an SVN command-line client, Claude Code (at a fixed version, automatic updates off) and the Loupe log reader |
| The service account and its two rights (section 2) | Copies in the search model and runs the installer, which registers the service and the nightly update |
| The read-only SVN user for the account | Stores the API key, SVN and Bitbucket credentials for the account |
| Outbound access in section 3 and the inbound port in section 4 | Creates the Bitbucket read key |
| The backups in section 5 | Checks that `http://<server>:5190/health` answers `Healthy` and tells IT the address for the app registration |

Joost needs to sign in on the machine as an administrator for the installation, and once as the service account to
store its credentials.

## What to send back

- The machine's name (and its address inside the network).
- The service account's name, and its password through the usual secure channel.
- The read-only SVN user, or confirmation that the service account's own domain login has read access to SVN.
- Confirmation that outbound HTTPS to `api.anthropic.com`, `bitbucket.org` and `login.microsoftonline.com` is open.

The technical details for whoever installs it are in `docs/server.md` in the robotics-ai-web repository.
