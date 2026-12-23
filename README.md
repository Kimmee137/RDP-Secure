# RDP-Secure

A manually started, temporary Windows GitHub-hosted runner with RDP reachable **only through your Tailscale network**. It is not a permanent Windows machine: each session gets a fresh `windows-2025` runner and ends automatically after 30, 60, 120, or 330 minutes (5 hours 30 minutes).

## One-time setup

### 1. Create a Tailscale auth key

In the Tailscale admin console, create an **ephemeral, reusable auth key** tagged `tag:rdp-runner`. Set the shortest expiration that works for your use; you'll need to rotate the key and update the GitHub secret when it expires. Keep the key private. The workflow uses it only to connect the temporary runner to your tailnet, and Tailscale removes ephemeral nodes after they disconnect.

Restrict access to the runner in your tailnet policy. For example, replace the source with your Tailscale user identity and add a grant allowing only that identity to reach `tag:rdp-runner` on TCP port 3389:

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

- `TS_AUTHKEY` — the ephemeral Tailscale auth key created above.
- `RDP_PASSWORD` — a strong Windows password of at least 16 characters. Keep it private; the workflow never prints it.

### 3. Start a session

1. Make sure your RDP device is connected to the same Tailscale network.
2. In this repository, open **Actions → Temporary Windows RDP runner → Run workflow**. Run it from `main` and choose a duration.
3. In the job log, find the printed Tailscale IP. Connect with Remote Desktop to that IP using username `.\\rdpuser` and the `RDP_PASSWORD` secret.

The `rdpuser` account is a local administrator on the disposable runner, so it can make system-wide changes during the session. Use a unique, strong password. The workflow disables the stock Remote Desktop firewall rules and adds an inbound rule limited to the Tailscale adapter and Tailscale IPv4 range. The runner and its Tailscale node are ephemeral; access ends when the job finishes or times out. GitHub-hosted jobs have a six-hour maximum, so the 330-minute session option uses nearly the full limit.

GitHub's standard `windows-2025` runner provides 8 GB RAM for private repositories and 16 GB for public repositories. Making this repository public also makes its source and workflow public; keep secrets private and review any workflow changes carefully. See [GitHub-hosted runner specifications](https://docs.github.com/en/actions/reference/runners/github-hosted-runners).
