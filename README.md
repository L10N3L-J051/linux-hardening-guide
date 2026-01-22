# 🛡️ Linux Server Hardening Checklist
A simple, step-by-step guide to securing a fresh Linux server installation.

## 1. Update & Upgrade
Always start by ensuring the system is up to date.
- [ ] `sudo apt update && sudo apt upgrade -y`

## 2. User Security
Avoid using the 'root' user for daily tasks.
- [ ] Create a new sudo user: `adduser <username>`
- [ ] Add user to sudo group: `usermod -aG sudo <username>`
- [ ] Disable Root Login via SSH.

## 3. SSH Hardening
Secure the doorway to your server.
- [ ] Change default SSH port (e.g., from 22 to 2234).
- [ ] Disable password authentication (use SSH Keys instead).
- [ ] Command: `sudo nano /etc/ssh/sshd_config`

## 4. Firewall Setup (UFW)
Only allow necessary traffic.
- [ ] Install UFW: `sudo apt install ufw`
- [ ] Allow SSH: `sudo ufw allow 22` (or your custom port)
- [ ] Allow HTTP/HTTPS: `sudo ufw allow 80`, `sudo ufw allow 443`
- [ ] Enable Firewall: `sudo ufw enable`

## 5. Automated Security
- [ ] Install **Fail2Ban** to prevent brute-force attacks:
  `sudo apt install fail2ban`

---
*Disclaimer: This is a basic checklist. Always tailor security measures to your specific environment.*
