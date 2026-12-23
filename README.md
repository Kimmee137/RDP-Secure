# RDP-Secure

A manually started, temporary Windows GitHub-hosted runner with RDP reachable **only through your Tailscale network**. It is not a permanent Windows machine: each session gets a fresh `windows-2022` runner and ends automatically after 30, 60, 120, or 330 minutes (5 hours 30 minutes).

## One-time setup

### 1. Configure Tailscale

1. In your tailnet access policy, define the `tag:rdp-runner` tag and allow this repository's GitHub workload identity to create ephemeral nodes with that tag. Use Tailscale [workload identity federation](https://tailscale.com/kb/1581/workload-identity-federation), with the GitHub Actions issuer `https://token.actions.githubusercontent.com` and the repository subject `repo:Kimmee137/RDP-Secure:ref:refs/heads/main`. Grant only the `auth_keys` scope needed to register nodes. The workflow pins the official Tailscale action to its v4 commit.
2. Restrict access to the runner in your tailnet policy. For example, replace the source with your Tailscale user identity and add a grant allowing only that identity to reach `tag:rdp-runner` on TCP port 3389:

   ```json
   {
     "tagOwners": {
       "tag:rdp-runner": ["autogroup:admin"]
     },
     "grants": [
       {
         "src": ["your-user@example.com"],
         "dst": ["tag:rdp-runner"],
         "ip": ["tcp:3389"]
       }
     ]
   }
   ```

   Merge these entries into your existing policy rather than replacing it. Do not publish or port-forward TCP 3389 to the public internet.

### 2. Add GitHub Actions secrets

In **Settings → Secrets and variables → Actions**, add these repository secrets:

- `TS_OAUTH_CLIENT_ID` — the client ID for the Tailscale workload identity federation configuration.
- `TS_AUDIENCE` — the audience configured for that federation.
- `RDP_PASSWORD` — a strong Windows password of at least 16 characters. Keep it private; the workflow never prints it.

### 3. Start a session

1. Make sure your RDP device is connected to the same Tailscale network.
2. In this repository, open **Actions → Temporary Windows RDP runner → Run workflow**. Run it from `main` and choose a duration.
3. In the job log, find the printed Tailscale IP. Connect with Remote Desktop to that IP using username `.\rdpuser` and the `RDP_PASSWORD` secret.

The local RDP account is a standard user, not an administrator. The workflow disables the stock Remote Desktop firewall rules and adds an inbound rule limited to the Tailscale adapter and Tailscale IPv4 range. The runner and its Tailscale node are ephemeral; access ends when the job finishes or times out. GitHub-hosted jobs have a six-hour maximum, so the 330-minute session option uses nearly the full limit.
