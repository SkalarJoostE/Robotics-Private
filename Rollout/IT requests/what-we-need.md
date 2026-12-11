# Robotics-AI web app: what we need from IT

To run the Robotics-AI web app for colleagues inside the Skalar network:

1. **A Windows VM** in the network (Windows Server 2022 or newer, about 4 vCPU, 16 GB memory, 100 GB disk).
2. **A domain service account** for it, with a password, allowed to log on as a service and as a batch job.
3. **Read access to SVN** for that account (`https://172.16.0.17/svn/SPD_Projects/`).
4. **Outbound HTTPS** from the VM to `api.anthropic.com`, `bitbucket.org` and `login.microsoftonline.com`.
5. **Inbound port 5190** from the Skalar network.
6. **An app registration in Entra ID** for signing in with the Skalar account, preferably with Joost as owner or
   Application Developer so he can set it up and maintain it himself.
7. **A nightly backup** of the VM's `Robotics-AI\data` folder.

Joost installs and maintains the software himself.
