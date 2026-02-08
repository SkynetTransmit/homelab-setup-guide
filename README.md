A practical guide for setting up a home network with reverse proxy to securely access Plex remotely from any client, without relying on Tailscale or similar. *Note this guide can be easily adapted for use with much any service on your network, Plex, Jellyfin, Kiwix, AudioBookshelf etc.*

Follow this guide at your own risk, everyone has different risk appetites and different setups, this explains my own network setup *at a basic level to enable Plex remote access*. I do not go further into detail around other aspects of my own homelab and home network setup which I deem necessary (router level VPN, split tunnelling, PiHole, Authelia auto backups, failovers etc.) as they don't pertain specifically to Plex remote access. I may write further guides about those if requested.

I am a software engineer, not a network engineer, this setup works for me and using tools and techniques I like. If you like something else that is cool, I am only making this guide as someone asked me to, not because I want to argue with someone over what they prefer. There are plenty of tools and resources out there which can get this done differently, but this is working for me. 

The reason I use this method and not Tailscale is that I can't always install Tailscale on every client, nor do I want to be the one to configure or maintain that on every users devices. I also use this setup for many services I host so it is multi use for me.

Do not proceed with this setup if you do not understand or acknowledge the risks involved with exposing parts of your network to the public facing internet.

---

## Table of Contents

- Goals
- Scope
- Architecture
- Prerequisites
- Configure Cloudflare
- Configure Gateway Device
- Configure Router
- Configure Plex
- Conclusion

---

## Goals

- Enable remote access to Plex via HTTPS and a friendly domain name.
- Minimal manual maintenance (renewals, restarts, etc.).

## Scope

**In scope**
- Cloudflare configuration (DNS, proxying, security).
- Router configuration (port forwarding, firewall).
- Reverse proxy for Plex remote access.
- DNS and TLS.
- Configuring Plex for remote access.

**Out of scope**
- Creating and setting up a Plex server or other specific host services.
- Installing server operating systems.
- Physical networking.
- Logging configurations.
- Configuring Fail2Ban for other services than SSH.

## Architecture

High-level flow:
Client ──DNS──> Cloudflare DNS ──A/AAAA──> Client
Client ──HTTPS/443──> Internet ──> Router ──NAT/forward──> Gateway ──> Plex

![](docs/images/Architecture.png)


## Prerequisites

- Knowledge and understanding of networking, Plex and Linux (including nano editor).
- Hardware: 
  - A router which can port forward 80/443, ideally (and this guide assumes) a decent Asus router running Merlin firmware and a USB port. I have an Asus RT-BE88U. This guide will not explain how to install Merlin this is available online and at https://www.asuswrt-merlin.net/.
  - A device to act as your gateway device between your router and your Plex server. I use a Beelink EQ12. This guide assumes it is running Ubuntu Server and will be permanently online.
  - A Plex server on your local network. OS does not matter, provided it is locally accessible on the network e.g. via `192.168.1.100:32400`.
  - A USB formatted as EXT4, 8-16GB.
- Domain: 
  - Any domain name, doesn't matter what it is, but this guide assumes your provider is Cloudflare. If you purchase a domain through another provider then you won't be able to follow this guide for dynamic IPs and additional securities Cloudflare provides.
- ISP situation: 
  - Static or dynamic public IP from ISP, this will not work if you have carrier grade NAT (CGNAT, where your WAN (not local) IP is `10.x`, `192.168.x`, `172.16–31.x`, or `100.64–100.127.x`). 
  - You need to be able to forward port 80/443.
  - A reasonable upload speed to actually allow plex to work remotely.

## Configuring Cloudflare

Log in to your Cloudflare dashboard and navigate to your domain from the 'Domains' menu on the left.

#### Create DNS record for Plex

Once on your domain dashboard, navigate to

DNS ─> Records

Click 'Add Record'

- Type is `A`
- Name is `plex` or whatever you prefer (so this will be `plex`.yourdomain.com)
- IPV4 Address is your public WAN IP, this can be found on the homepage of your router. 
- Proxy Status **MUST BE DISABLED**. It must only be set to DNS only. Do NOT enable the Cloudflare proxy (AKA Orange Cloud) as this is against terms of service for streaming media and may lead to your Cloudflare being permanently disabled.

You only need to set this here once if you have a dynamic IP, in future DDClient will set it automatically for you which we will configure later.

#### Security settings

Assuming you use the 'New application security dashboard' go to 

Security ─> Settings

Ensure that you have enabled:

- AI Labyrinth
- Block AI Bots
- Bot fight mode
- Browser integrity check
- Email Address Obfuscation
- Replace insecure JavaScript libraries
- Schema validation

I would recommend also blocking access from any country you don't intend to access your Plex from remotely. I currently set mine to only my home country and the country I travel to frequently.

You can do this under 

Security ─> Security Rules ─> Create Rules ─> Custom Rule

And then create a rule as you see fit, here is mine:
![](docs/images/SecurityRule.png)

#### Gather credentials for DDClient

Skip this if you have a static public IP.

In order for DDClient to work and keep your DNS records up to date with your dynamic public IP you will need an API key. 

Go to [User API Tokens](https://dash.cloudflare.com/profile/api-tokens) and click 'Create Token'.

On the next page select 'Edit Zone DNS'.

Name it `ddclient`.
Set Permissions to `Zone`, `DNS`, `Edit`.
Set Zone Resources to `Include`, `Specific Zone`, `YOUR_DOMAIN` replacing with your domain as appropriate.

![](docs/images/DDClient%20token.png)

## Configuring Gateway Device

Be aware some of these commands may kick you off a SSH session, so consider plugging in a keyboard, mouse and monitor to the device for initial setup.

### Assumptions
- Connected to router via ethernet cable.
- Installed Ubuntu server and create a user account and password.
- SSH is enabled.
- BIOS power state is set to reboot on power loss - this is important as if there is a power cut or power loss you'd have to manually turn the device back on, which is annoying if you're abroad like I was when it happened to me. If power is lost, remote access is lost.
- You understand how to run commands on Linux, use nano and read outputs.


#### Basic updates
Log in and run the following to update system.

```bash
sudo apt update && sudo apt upgrade -y
```

#### Enable auto security updates
This auto updates device with security updates.

```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

#### Disable IPV6
The below is a single command to copy paste.
```bash
sudo tee /etc/sysctl.d/99-disable-ipv6.conf > /dev/null <<'EOF'
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
EOF
```

```bash
sudo sysctl -p /etc/sysctl.d/99-disable-ipv6.conf
```

#### Install and configure UFW
This is a firewall for the device. Replace `192.168.1.` with whatever your local network IP is. 

```bash
sudo apt install ufw -y
sudo ufw --force reset

sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw allow 443/tcp
sudo ufw allow 80/tcp

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable

sudo ufw status verbose
```

#### Install Fail2Ban
This will allow you to detect and automatically ban IP addresses if they trigger certain rules, such as too many failed login attempts. This is just for SSH, but can be expanded for other things, such as Jellyfin, Plex etc. We will rely on Plex default brute force protection for this guide though.

```bash
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
```

The below is a single command to copy paste.
```bash
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1 192.168.1.0/24

[sshd]
enabled = true
maxretry = 5
findtime = 600
bantime = 3600
EOF
```

```
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

#### Set static IP

This is very important so that your port forwarding works. I choose the IP sequential to my router IP, e.g. router is `192.168.1.1` so this device is `192.168.1.2`.

On the device run the below commands.

Replace `192.168.1` with whatever your local network IP is, it may be the same or it may be something like `192.168.0.1`. 

Replace `192.168.1.1` and `1.1.1.1` with whatever your DNS server preference is, here we are using the local router IP and Cloudflare respectively.

The below is a single command to copy paste.
```bash
sudo tee /etc/netplan/01-enp1s0.yaml > /dev/null <<'EOF'
network:
  version: 2
  renderer: networkd
  ethernets:
    enp1s0:
      dhcp4: no
      dhcp6: no
      accept-ra: no
      link-local: []
      addresses:
        - 192.168.1.2/24
      routes:
        - to: 0.0.0.0/0
          via: 192.168.1.1
      nameservers:
        addresses:
          - 192.168.1.1
          - 1.1.1.1
EOF
```

```bash
sudo chown root:root /etc/netplan/01-enp1s0.yaml
sudo chmod 600 /etc/netplan/01-enp1s0.yaml

sudo netplan try
ip a show enp1s0
ip route
```

#### Install DDClient

You can skip this if you have a static IP. 

If you have a dynamic public IP that changes, this will ensure that Cloudflare always points your domain directly at it.

```bash
sudo apt install ddclient -y
```

Open the configuration file in nano.

```bash
sudo nano /etc/ddclient.conf
```

In the below file content, replace `ENTER_CLOUDFLARE_API_KEY_HERE` (keep the quotes) with your Cloudflare API key and `YOUR_DOMAIN` with your domain (base level only, e.g. `somewebsite.com`). Replace `PLEX_DOMAIN` with your Plex specific domain, e.g. `plex.somewebsite.com`

Content of `/etc/ddclient.conf`:
```BASH
# Configuration file for ddclient
# /etc/ddclient.conf
daemon=300
syslog=yes
ssl=yes
cache=/var/cache/ddclient/ddclient.cache

protocol=cloudflare
use=web, web=ipify-ipv4
zone=YOUR_DOMAIN

password='ENTER_CLOUDFLARE_API_KEY_HERE'

PLEX_DOMAIN
```

```bash
sudo service ddclient restart
sudo service ddclient status
systemctl status ddclient --no-pager
```

#### Install Caddy

This is the reverse proxy itself. 
It will automatically handle SSL certificate creation via Lets Encrypt for any domain you put inside the configuration file.

Note any sites you put behind Cloudflare Proxy (Orange Cloud) will not be able to have certificates auto created by Caddy by default. You will need to install a plugin (github.com/caddy-dns/cloudflare), create an API key and handle that separately which I won't cover here. In addition anything behind orange cloud will need additional configurations for forwarding the real client IP and not the CF edge IP, this would also impact things like Fail2Ban - again I won't cover that here.

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list

chmod o+r /usr/share/keyrings/caddy-stable-archive-keyring.gpg
chmod o+r /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install caddy
```

Configure Caddy:
```bash
sudo nano /etc/caddy/Caddyfile
```

In the below file content, replace `YOUR_EMAIL` with your email. Replace `PLEX_DOMAIN` with your Plex specific domain, e.g. `plex.somewebsite.com`. Replace `192.168.1.4:32400` with the IP and port that your Plex server resides on within your local network.

Content of `/etc/caddy/Caddyfile`
```bash
{
	email YOUR_EMAIL	
}

PLEX_DOMAIN {
	encode zstd gzip
	header {
		Strict-Transport-Security max-age=31536000;
		X-Content-Type-Options nosniff
		X-Frame-Options DENY
		Referrer-Policy no-referrer-when-downgrade
		X-XSS-Protection 1
	}
	reverse_proxy 192.168.1.4:32400 {
		header_up X-Forwarded-For "{http.request.remote.host}"
		header_up X-Real-IP "{http.request.remote.host}"

		transport http {
			response_header_timeout 1m
			keepalive 2m
		}
	}
}
```

```bash
sudo caddy fmt --overwrite /etc/caddy/Caddyfile
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```
*Note: if it hangs for a long time without restarting, just reboot the device.*

```bash
sudo reboot now
```

#### SSL

This is handled by Caddy automatically. you don't need to do anything. 
All inbound http (80) requests will be automatically upgraded to 443 by Caddy.

## Configuring the Router

### Assumptions
- Device connected to internet.
- Merlin firmware installed on device.
- USB you can use for persistant storage on the router.

#### Disable UPnP

You should disable universal plug and play. This is best practice so that applications/services on your network cannot open your router ports without you knowing.

You can do this under 

WAN ─> Internet Connection ─> Enable UPnP

Set it to 'No' then click 'Ok' at the bottom.

#### Disable DoS protection

I found the DoS protection by default to break access to Plex often, as too many requests banned the client IP, but many requests are required for loading assets and media from the server. Disabling DoS is up to you, but you may find that none of this works with it enabled. To disable it go to 

Firewall ─> General ─> Enable DoS protection

Set it to 'Yes' then click 'Apply' at the bottom.

#### Set static IP for Gateway Device

We  set the static IP in the configuration of the Gateway Device, but doing it in the router or your preferred DHCP server (e.g. PiHole) is a good idea. You can do this on your Merlin firmware under 

LAN ─> DHCP Server ─> Manually Assigned IP around the DHCP list

Select or enter the Gateway Device MAC address, set the IP address (e.g. `192.168.1.2`) and click the 'Add' or '+' button followed by 'Apply'.

#### Installing Skynet firewall

**Skynet** is an advanced firewall/security add-on built specifically for Merlin. It enhances the router’s firewall with features like IP reputation/denylisting.

I would **strongly** suggest installing it if you are going to allow public access to your services like Plex.

Plug your EXT4 formatted USB into router. Ensure your router can see it, SSH in to your router using PUTTY or similar. Your username and password will be the same as you use for the web interface. You can check SSH is enabled and what port it uses under 

Administration ─> System ─> Service 

Set 'Enable SSH' to 'LAN only' and set 'Allow Password Login' to 'Yes'. 

Once you are SSH into the router, run

```bash
df -h
```

You should see your USB device listed. If not, ensure it is EXT4 and compatible with your router. You may need to check manual/docs or Google how to mount it.

Once USB is visible, run the following command

```bash
amtm
```

You should see a new screen with options, for `the Asuswrt-Merlin Terminal Menu`. If it asks what theme, just pick default.

Press `i` to see a list of third party scripts. You should see 'Skynet'.
Enter the appropriate number or characters shown in the red box to the left of the 'Skynet' item to install it. Follow the instructions and use your USB to store data on.

Once installed, you can enter `amtm` and select 'Skynet' using the appropriate number or characters shown in the red box to the left of the 'Skynet' item to configure it.

Here are my settings:

```
Select Setting To Toggle:
[1]  --> Skynet Auto-Updates        | [Enabled]
[2]  --> Malware List Auto-Updates  | [daily]
[3]  --> Logging                    | [Enabled]
[4]  --> Log Invalid Packets        | [Disabled]
[5]  --> Log Size                   | [10MB]
[6]  --> Filter Traffic             | [all]
[7]  --> Unban PrivateIP            | [Enabled]
[8]  --> Import AiProtect Data      | [Enabled]
[9]  --> Secure Mode                | [Enabled]
[10] --> Extended Stats             | [Disabled]
[11] --> Fast Switch List           | [Disabled]
[12] --> Syslog Location            | [Default]
[13] --> IOT Blocking               | [Disabled]
[14] --> IOT Logging                | [Enabled]
[15] --> Stats Country Lookup       | [Enabled]
[16] --> CDN Whitelisting           | [Enabled]
[17] --> Display WebUI              | [Enabled]
```

Be aware, this can cause some issues with false positives, but I prefer to keep it enabled. You can whitelist items via the Skynet settings any time you like. There is plenty of information online about this, and lots of guides. 

#### Port forwarding to Gateway Device

Enable port forwarding via the router interface under

WAN ─> Virtual Server / Port Forwarding

Toggle the enable button and click 'Add profile'. 

In the popup, enter the following, replacing `YOUR_GATEWAY_DEVICE_IP` with the IP you assigned your Gateway Device e.g. `192.168.1.2`.

Service Name: `Port 443 Reverse Proxy`
Protocol: `TCP`
External Port: `443`
Internal IP Address: `YOUR_GATEWAY_DEVICE_IP`

Everything else can be left blank. Click 'OK'.

Again, click 'Add profile'. 
In the popup, enter the following, replacing `YOUR_GATEWAY_DEVICE_IP` with the IP you assigned your Gateway Device e.g. `192.168.1.2`.

Service Name: `Port 80 Reverse Proxy`
Protocol: `TCP`
External Port: `80`
Internal IP Address: `YOUR_GATEWAY_DEVICE_IP`

Everything else can be left blank. Click 'OK'.

This will allow requests to your public IP on 80 and 443 to hit your Gateway Device.
![](docs/images/Forwarding.png)

## Configure Plex

Navigate to your Plex dashboard as admin.

Go to 

Settings  ─> Network

Set Client Network to `IPV4 only`
Set Secure connections to `Preferred`
Set LAN Networks to `192.168.1.0/24`
Set Custom server access URLs to `PLEX_DOMAIN` e.g. https://plex.somewebsite.com

While you're here, if you would like Plex to work when your internet goes down you can configure this under 'List of IP addresses and networks that are allowed without auth'. Enter  `192.168.1.0/24` and if you have no internet any device on your network will be able to access plex without logging in. Please be aware this will mean they are an admin by default when accessing Plex on the local network, which might be an issue for your personal setup.

## Conclusion

Once you have done all of the above, you should then be able to login and access Plex remotely. 

This setup may be overkill for just Plex remote access, but bear in mind I use this with additional configurations for maps, Kiwix, websites, AudioBookshelf, Gitea, Memos, Calibre etc. which are not part of this guide. This is just the bare bones required to get going with self hosting.