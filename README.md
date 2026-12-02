# NaiveProxy VPS installer

The installer sets up an authenticated NaiveProxy server with HTTPS (HTTP/2), QUIC (HTTP/3), automatic TLS, and TCP BBR. Supported systems are Ubuntu 24.04 LTS, Ubuntu 26.04 LTS, Debian 12, and Debian 13 on an x86-64 VPS running systemd.

## Install

1. Point a public domain's DNS A record to the VPS. Add an AAAA record only if the VPS also accepts traffic at that IPv6 address. Use DNS-only records if your DNS provider offers a proxy toggle.
2. In your VPS provider's firewall or security group, allow inbound TCP 80, TCP 443, and UDP 443. Keep access to your existing SSH port.
3. Before installation, put your website in `/var/www/html` on the VPS. For the domain's home page, provide an `index.html` readable by the `naiveproxy` service user. Only put files you intend to publish in this directory.
4. Run this command over SSH from Bash as root. The VPS needs `curl` to download the installer from the repository's default branch.

   ```bash
   bash <(curl -fsSL https://raw.githubusercontent.com/AlexLopatin-hub/install-naive-proxy/HEAD/install.sh)
   ```

   If you are signed in as a regular user with sudo access, run:

   ```bash
   sudo bash -c 'bash <(curl -fsSL https://raw.githubusercontent.com/AlexLopatin-hub/install-naive-proxy/HEAD/install.sh)'
   ```

Enter the domain when prompted. Opening the domain in a browser serves your website. On success, the installer prints two import links.

```text
naive+https://USER:PASSWORD@DOMAIN:443#naive-https
naive+quic://USER:PASSWORD@DOMAIN:443#naive-quic
```

Import either link into a compatible client. For the official NaiveProxy CLI, securely copy `/etc/naiveproxy/client.json` to your device and run `naive client.json`. The client listens on `127.0.0.1:1080`. Set the JSON proxy scheme to `quic://` to use QUIC with the CLI.

The links contain the proxy password. Store them securely. The installer saves a root-only copy at `/etc/naiveproxy/links.txt`. Rerunning the installer with the same domain preserves the credentials.

## Update

Run the same GitHub command again and enter the installed domain. Each run downloads the latest stable server release published by the NaiveProxy author and verifies the archive against the SHA-256 digest published by GitHub.

If the server binary has changed, the installer validates the existing configuration, replaces the binary, and briefly restarts the service. Your domain, password, and client links stay the same. If the new binary fails to start or fails its readiness check, the installer restores the previous binary and exits with an error. If the latest binary is already installed and running, the service keeps running without a restart.

## Firewall and Fail2ban

The installer asks about the firewall and Fail2ban separately. Press Enter to skip either option.

The installer skips firewall setup unless SSH is listening exclusively on TCP 22. NaiveProxy setup and the separate Fail2ban prompt continue.

- **Ubuntu** uses UFW. If UFW is inactive and you opt in, the installer adds `ufw allow OpenSSH` and allows the proxy ports before enabling UFW during the same run. The first activation can briefly interrupt the current SSH session. If UFW is already active, the installer adds proxy rules while preserving the existing SSH rules and policy.
- **Debian** uses a dedicated nftables input table. If you opt in, it allows TCP 22/80/443, UDP 443, and existing connections. It drops other new inbound traffic except loopback, ICMP, and DHCP replies.
- **Fail2ban** protects SSH using the systemd journal. On a remote run, the current SSH client IP is exempted before the jail starts. The installer skips firewall changes or Fail2ban setup when it cannot identify the information needed to protect SSH access or detects a conflicting configuration.

## Uninstall

Remove the proxy service, binary, configuration, client files, and Caddy's certificate storage. Back up anything you want to keep. Your website files in `/var/www/html` are separate.

1. If you enabled the installer-managed firewall on Debian, remove its systemd unit before deleting the proxy configuration. Stopping the unit removes its dedicated nftables table. This also removes the restrictions that table enforced.

   ```bash
   sudo systemctl disable --now naiveproxy-firewall.service &&
     sudo rm -- /etc/systemd/system/naiveproxy-firewall.service
   ```

2. Stop and remove NaiveProxy.

   ```bash
   sudo systemctl disable --now naiveproxy.service &&
     sudo rm -f -- /etc/systemd/system/naiveproxy.service /usr/local/bin/naiveproxy-caddy /usr/local/bin/naiveproxy-caddy.rollback &&
     sudo systemctl daemon-reload &&
     sudo rm -r -- /etc/naiveproxy /var/lib/naiveproxy &&
     sudo userdel naiveproxy
   ```

3. If you also want to undo the optional or system-wide settings, use the relevant steps below.

   - **Ubuntu UFW.** Review `sudo ufw status numbered`. If the installer added the proxy rules and you no longer need them, remove them with `sudo ufw delete allow 80/tcp`, `sudo ufw delete allow 443/tcp`, and `sudo ufw delete allow 443/udp`. Keep the OpenSSH rule and any rules other services use.
   - **Fail2ban.** If the installer set up a dedicated Fail2ban service and you want to stop SSH protection, run `sudo systemctl disable --now fail2ban.service && sudo rm -- /etc/fail2ban/jail.d/99-naiveproxy-sshd.local`. If you manage other Fail2ban jails on the server, review your existing configuration before removing the SSH settings.
   - **TCP BBR.** Run `sudo rm -- /etc/sysctl.d/99-naiveproxy-bbr.conf` if you no longer want the installer to set BBR at boot. The current kernel setting remains effective until it is changed or the VPS reboots.

## Check the service

```bash
sudo systemctl status naiveproxy.service
sudo journalctl -u naiveproxy.service -b
sysctl net.ipv4.tcp_congestion_control
```

If the readiness check times out, check that DNS points to this VPS and that the provider permits inbound traffic. Then rerun the installer. Readiness uses an authenticated HTTPS request through the local proxy and verifies that Caddy is listening on UDP 443. Test the QUIC link from a separate network to confirm UDP 443 is reachable from outside the VPS.

Upstream references are the [NaiveProxy server documentation](https://github.com/klzgrad/naiveproxy#server-setup) and [Caddy's automatic HTTPS requirements](https://caddyserver.com/docs/automatic-https).
