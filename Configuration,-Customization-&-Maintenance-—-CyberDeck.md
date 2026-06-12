# Configuration, Customization & Maintenance — CyberDeck
**Follows:** MQTT Setup — CyberDeck  
**Purpose:** Change default credentials, customize settings, and manage day-to-day operations.

---

## Default Credentials Reference

These are the credentials set during the build. Change all of them before deploying in any shared environment.

| Service | Username | Default Password | Notes |
|---------|----------|-----------------|-------|
| SSH / Linux | `pi` | *(set during Pi Imager setup)* | Full sudo access |
| WiFi AP | — | *(set during AP setup)* | WPA2 passphrase |
| Samba `www` share | `cyberdeck` | `ChangeMe123!` | Samba-only account |
| MQTT | none | none | Open broker — no auth yet |

---

## Section 1 — Changing Credentials

### 1.1 — Change the SSH / Linux Password

```bash
passwd
```

Enter your current password, then your new password twice. Takes effect immediately.

---

### 1.2 — Change the WiFi AP Password

Edit the hostapd config:
```bash
sudo nano /etc/hostapd/hostapd.conf
```

Find and update:
```
wpa_passphrase=YourNewPasswordHere
```

Save and restart hostapd:
```bash
sudo systemctl restart hostapd
```

> All currently connected WiFi clients will be disconnected and will need to reconnect with the new password.

---

### 1.3 — Change the WiFi AP SSID

Edit the hostapd config:
```bash
sudo nano /etc/hostapd/hostapd.conf
```

Find and update:
```
ssid=YourNewSSIDHere
```

Save and restart hostapd:
```bash
sudo systemctl restart hostapd
```

---

### 1.4 — Change the Samba Password

```bash
sudo smbpasswd cyberdeck
```

Enter and confirm the new password. Takes effect immediately — no restart required.

---

### 1.5 — Change the Samba Username

This requires replacing the Linux system account and Samba database entry:

```bash
# Remove old Samba user
sudo smbpasswd -x cyberdeck

# Remove old Linux account
sudo userdel cyberdeck

# Create new Linux account (replace 'newuser' with your chosen name)
sudo useradd -M -s /sbin/nologin newuser

# Add to Samba
sudo smbpasswd -a newuser

# Fix folder ownership
sudo chown -R newuser:newuser /var/www/cyberdeck

# Update smb.conf
sudo nano /etc/samba/smb.conf
```

In `smb.conf`, update both occurrences under `[www]`:
```ini
valid users = newuser
force user = newuser
```

Restart Samba:
```bash
sudo systemctl restart smbd
```

---

### 1.6 — Add MQTT Authentication

When you're ready to secure the MQTT broker:

**Create a password file:**
```bash
sudo mosquitto_passwd -c /etc/mosquitto/passwd cyberdeck
```

**Add credentials to the config:**
```bash
sudo nano /etc/mosquitto/conf.d/cyberdeck.conf
```

Change:
```
allow_anonymous true
```
To:
```
allow_anonymous false
password_file /etc/mosquitto/passwd
```

Restart Mosquitto:
```bash
sudo systemctl restart mosquitto
```

**To add additional MQTT users** (omit `-c` flag to avoid overwriting the file):
```bash
sudo mosquitto_passwd /etc/mosquitto/passwd anotheruser
```

---

## Section 2 — Customizing Key Settings

### 2.1 — Change the WiFi Channel

Edit the hostapd config:
```bash
sudo nano /etc/hostapd/hostapd.conf
```

Update:
```
channel=7
```

Valid 2.4GHz channels for the US: `1`, `6`, `11` are recommended (non-overlapping). Restart hostapd after saving.

---

### 2.2 — Change the AP Subnet

If `192.168.4.x` conflicts with another network, you can change it. Three files need to be updated consistently:

**hostapd doesn't care about the subnet — no change needed there.**

**wlan0-static-ip.service:**
```bash
sudo nano /etc/systemd/system/wlan0-static-ip.service
```
Update both `ExecStart` and `ExecStop` lines with the new IP.

**dnsmasq.conf:**
```bash
sudo nano /etc/dnsmasq.conf
```
Update `dhcp-range` and `dhcp-option=3` to match the new subnet.

**Nginx virtual hosts:**
```bash
sudo nano /etc/nginx/sites-available/cyberdeck
sudo nano /etc/nginx/sites-available/cyberdeck-proxy
```
Update the `listen` directives to the new gateway IP.

Then reload everything:
```bash
sudo systemctl daemon-reload
sudo systemctl restart wlan0-static-ip dnsmasq nginx
```

---

### 2.3 — Update the Nginx Landing Page

The landing page lives at `/var/www/cyberdeck/index.html` and is editable directly via SSH or via the Samba `www` share from any connected device.

**Via SSH:**
```bash
nano /var/www/cyberdeck/index.html
```

**Via Samba:** Connect to `\\192.168.4.1\www` from Windows or a file manager app, then edit `index.html` directly. Changes are live immediately — no Nginx restart needed.

To mark a service as online, change:
```html
<span class="pending">PENDING</span>
```
To:
```html
<span class="online">ONLINE</span>
```

---

### 2.4 — Add Files to the Public Samba Share

Drop files into `/srv/samba/public` — accessible by anyone on the network with no password:

**Via SSH:**
```bash
cp myfile.txt /srv/samba/public/
```

**Via Samba:** Connect to `\\192.168.4.1\public` from any device — no credentials needed.

---

## Section 3 — Day-to-Day Maintenance

### 3.1 — Check All Service Status at Once

```bash
sudo systemctl status hostapd dnsmasq wlan0-static-ip nftables nginx smbd mosquitto
```

---

### 3.2 — Restart Individual Services

| Service | Command |
|---------|---------|
| WiFi AP | `sudo systemctl restart hostapd` |
| DHCP server | `sudo systemctl restart dnsmasq` |
| Firewall / NAT | `sudo systemctl restart nftables` |
| Web server | `sudo systemctl restart nginx` |
| File sharing | `sudo systemctl restart smbd` |
| MQTT broker | `sudo systemctl restart mosquitto` |
| wlan0 static IP | `sudo systemctl restart wlan0-static-ip` |

---

### 3.3 — View Connected WiFi Clients

```bash
sudo cat /var/lib/misc/dnsmasq.leases
```

Output format: `expiry-timestamp  MAC-address  IP-address  hostname`

---

### 3.4 — Monitor MQTT Traffic in Real Time

Subscribe to all topics to watch live traffic:
```bash
mosquitto_sub -h localhost -t "#" -v
```

Press **Ctrl+C** to stop. The `#` wildcard matches every topic.

Publish a test message:
```bash
mosquitto_pub -h localhost -t "cyberdeck/test" -m "hello"
```

---

### 3.5 — View Nginx Access Logs

```bash
sudo tail -f /var/log/nginx/access.log
```

Error log:
```bash
sudo tail -f /var/log/nginx/error.log
```

---

### 3.6 — View Samba Logs

```bash
sudo tail -f /var/log/samba/log.smbd
```

---

### 3.7 — View Mosquitto Logs

```bash
sudo journalctl -u mosquitto -f
```

---

### 3.8 — System Updates

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt autoremove -y
sudo reboot
```

> After any system update, verify all services came back up with the status check in Section 3.1.

---

### 3.9 — Full Reboot Health Check

After any reboot, run this to confirm everything is up:

```bash
ip a show wlan0 && \
sudo systemctl is-active hostapd dnsmasq wlan0-static-ip nftables nginx smbd mosquitto
```

Expected output:
```
inet 192.168.4.1/24 ...
active
active
active
active
active
active
active
```

---

## Section 4 — Nginx Config Quick Reference

### Add a New Location to the Reverse Proxy

```bash
sudo nano /etc/nginx/sites-available/cyberdeck-proxy
```

Add inside the `server { }` block:
```nginx
location /myservice {
    proxy_pass http://127.0.0.1:PORT;
}
```

Test and reload:
```bash
sudo nginx -t && sudo systemctl reload nginx
```

---

### Serve a New Static Site

```bash
sudo nano /etc/nginx/sites-available/mysite
```

```nginx
server {
    listen 192.168.4.1:80;
    server_name mysite.local;
    root /var/www/mysite;
    index index.html;
}
```

```bash
sudo mkdir -p /var/www/mysite
sudo ln -s /etc/nginx/sites-available/mysite /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

---

## Section 5 — Troubleshooting Quick Reference

| Symptom | First Check | Command |
|---------|------------|---------|
| SSID not visible | hostapd running? | `sudo systemctl status hostapd` |
| WiFi connects but no IP | dnsmasq running? wlan0 has IP? | `ip a show wlan0` |
| WiFi connected, no internet | IP forwarding on? NAT rule present? | `sudo sysctl net.ipv4.ip_forward` then `sudo nft list ruleset` |
| Can't reach 192.168.4.1:80 | Nginx running? Bound to right IP? | `sudo ss -tlnp \| grep nginx` |
| Can't connect to Samba | smbd running? Correct username? | `sudo systemctl status smbd` |
| MQTT not receiving messages | Mosquitto running? Port open? | `sudo ss -tlnp \| grep mosquitto` |
| Service not starting after reboot | Check journal for errors | `sudo journalctl -u SERVICE_NAME -b` |

---

## Full CyberDeck File Map

```
/etc/hostapd/hostapd.conf           — WiFi AP config (SSID, password, channel)
/etc/NetworkManager/conf.d/
    unmanaged.conf                  — Tells NM to ignore wlan0
/etc/systemd/system/
    wlan0-static-ip.service         — Assigns 192.168.4.1 to wlan0 at boot
/etc/dnsmasq.conf                   — DHCP server config
/etc/sysctl.d/99-ap-forward.conf    — Enables IP forwarding
/etc/nftables.conf                  — NAT masquerade rules
/etc/nginx/sites-available/
    cyberdeck                       — Port 80 landing page virtual host
    cyberdeck-proxy                 — Port 8080 reverse proxy virtual host
/var/www/cyberdeck/
    index.html                      — Landing page (also on Samba www share)
/etc/samba/smb.conf                 — Samba share config
/srv/samba/public/                  — Public share folder (no password)
/etc/mosquitto/conf.d/
    cyberdeck.conf                  — Mosquitto listener config
```
