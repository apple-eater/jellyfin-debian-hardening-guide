### Please use the documentation along with this guide, as without properly reading I spent way too much time trying to fix simple issues that could have been avoided if I had just reviewed the documentation properly.

- https://jellyfin.org/docs/
- https://docs.docker.com/
- https://nginx.org/en/docs/
- https://www.debian.org/doc/
- https://eff-certbot.readthedocs.io/en/stable/


## Versions Used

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

- Make sure you set your server up on a static IP address before doing anything that needs an IP adress in the config, etc.

1: You'll want to enable automatic updates by installing the unattended-upgrades package. (https://packages.debian.org/stable/unattended-upgrades?pow_referer=https%3A%2F%2Fduckduckgo.com%2F)

2: Use a standard non root account and just use sudo when required.

3: Set up ssh login with keys. (https://www.ssh.com/academy/ssh/keygen)

4: There are many good drop in files to use for ssh hardening and I'd recommend this one (https://github.com/hewcarroll/ssh-hardening)

5: For your firewall you want to deny incoming (sudo ufw default deny incoming) and allow outgoing (sudo ufw default allow outgoing) and for ssh to work you'll need to allow your main LAN through (sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp)

6: It is also good to make sure your system time is correct. (https://en.linuxportal.info/tutorials/system-management/how-to-set-and-keep-the-exact-time-in-sync-on-your-debian-computer-using-systemd-timesyncd)

7: Now you can get rid of unneeded services this can be done by running (sudo ss -tulnp) to see what is actively listening and disable unneeded services like apache, cups, etc. (sudo systemctl disable --now NAMEOFSERVICE)

## Storage

1: You'll need to configure auto mounting, this is done by editing your /etc/fstab file (here is a simple guide I've used in the past. https://ostechnix.com/mount-a-drive-permanently-in-linux-using-fstab/)

2: You'll now need to change your permissions for the directory that you made for your media. (sudo chown -R USER:USER /LOCATION/MEDIA) and (sudo chmod -R u+rwX,go+rX /LOCATION/MEDIA) Make sure to replace USER and /LOCATION/MEDIA with the values you used.

## Docker

1: You'll want to add your user to the docker group. (sudo groupadd docker) and (sudo usermod -aG docker USER)

2: Docker by default doesn't have a limit on logs so you'll need to set a cap, this guide is what I used. (https://linuxiac.com/reducing-docker-logs-file-size/)

3: Now you need to edit your docker-compose.yml file mine looks like this below but you don't need to worry about that local port I just set it up so I can ssh into it over the network. Here is a good guide if you have different needs. (https://gearsifttech.com/2026/11/12/jellyfin-docker-setup-compose-file/)
```
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    restart: unless-stopped
    volumes:
      - /srv/music:/media/music:ro
      - ./config:/config
      - ./cache:/cache
    ports:
      - "127.0.0.1:8096:8096"   # admin via: ssh -L 8096:localhost:8096 nas
    networks: [proxy]

  nginx:
    image: nginx:stable
    container_name: nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./certbot/etc:/etc/letsencrypt:ro
    depends_on: [jellyfin]
    networks: [proxy]
```
4: Make sure to not use (network_mode host) to (privileged: true) on your docker-compose.yml if you intend on having anything more than just local access.

## Jellyfin Config

1: Inside of the Jellyfin dashboard go to the Users tab and make sure to do the following.
- Make a new user for yourself without admin permissions.
- You can hide each user on the login screen but you should really only do this for admin accounts.
- Set up failed login attempts to like 3-5 and maximum users sessions to 1.
- Disable the ability to delete media from all non-admin accounts.
  
2: Again from the dashboard go to the Networking tab.
- Make sure that HTTPS is disabled.
- Make sure to allow remote connections.
- Under known proxies type "nginx". Make restart Jellyfin after changing this setting. (docker compose restart jellyfin)
- The Base URL should be blank.

## DNS / Cloudflare / nginx

1: Create a record.
- I used Cloudflare to do this project so be going based on that but there are other alternatives but I imagine they are somewhat similar.
- Inside of Cloudflare make a type A record and set the IP to your public facing IP (this can be found by running "ip addr" in your terminal or just by looking up "what's my ip?). Make sure to set the proxy status to "Proxied" which is better for security.
  
2: In Cloudflare you'll need to create an API token with DNS write permission.
- You'll need to get certificates working and encrypted I suggest following this guide as it explains it better than I could. It also shows you how to set up nginx with a proper config. (https://github.com/kofismartgh/certbot-cloudflare-dns-guide)

## Networking
- For your server I'd recommend separating it and putting it on a separate VLAN. (This is very router/switch dependent so it's best to search for a guide based on your router/switch.)
- You will also need to set up port forwarding for your server on port 443 and if you haven't already make sure your server is on a static IP. 

## Fail2ban & Lynis Scanner

- I used fail2ban and a security scanner for my server. (https://github.com/fail2ban/fail2ban and https://github.com/CISOfy/lynis)
- fail2ban will prevent brute force attacks and can be setup with a simple config located under /etc/fail2ban/jail.d/jellyfin.local I'll one below but I suggest looking at the Github page for it.

```
[jellyfin]
enabled  = true
backend  = auto
filter   = jellyfin
port     = 80,443
protocol = tcp
logpath  = /home/USER/LOCATION/jellyfin/config/log/log_*.log
maxretry = #
findtime = #m
bantime  = #h
ignoreip = 127.0.0.1/8 192.168.10.0/24 172.30.0.0/24
action   = iptables-allports[name=jellyfin, chain=DOCKER-USER]
```
- Make sure to change the log path, max retries, fintime, and bantime. Also, if you decided to set up ssh you should set up fail2ban for that as well.

1: As for Lynis scanner install it with (sudo apt install lynis) and run it with (sudo lynis audit system)
 - Make sure to go through it's output as it can find a bunch of security issues on your system (Although some stuff is a bit overkill).

2: As for a final thing to set up, I would recommend setting up system backups in case something ever goes wrong with your server.

- Hopefully this guide is helpful to someone and I apologize for anything that isn't clear or is incorrect as this was the first time I've done more than just setting up port forwarding. Good luck with your server setup and make sure to keep everything updated!
 
