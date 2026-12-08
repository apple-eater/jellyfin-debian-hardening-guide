## VERSIONS USED

Debian 13

Jellyfin.Server 12.2.0.0

Docker Engine Community Version 29.10.1

nginx 1.30.7


## What is Needed?
- Debian installation (I would recommend a headless installation)
- A domain name (I used Cloudflare)
- Port forwarding abilities (Not on a CGNAT)
- A good couple hours to dedicate towards deployment.

## System Hardening
1: You'll want to enable automatic updates by installing the unattended-upgrades package. (https://packages.debian.org/stable/unattended-upgrades?pow_referer=https%3A%2F%2Fduckduckgo.com%2F)

2: Use a standard non root account and just use sudo when required.

3: Set up ssh login with keys. (https://www.ssh.com/academy/ssh/keygen)

4: There are many good drop in files to use for ssh hardening and I'd recommend this one (https://github.com/hewcarroll/ssh-hardening)

5: For your firewall you want to deny incoming (sudo ufw default deny incoming) and allow outgoing (sudo ufw default allow outgoing) and for ssh to work you'll need to allow your main LAN through (sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp)

6: It is also good to make sure your system time is correct. (https://en.linuxportal.info/tutorials/system-management/how-to-set-and-keep-the-exact-time-in-sync-on-your-debian-computer-using-systemd-timesyncd)

7: Now you can get rid of unneeded services this can be done by running (sudo ss -tulnp) to see what is actively listening and disable unneeded services like apache, cups, etc. (sudo systemctl disable --now NAMEOFSERVICE)







## W.I.P.
