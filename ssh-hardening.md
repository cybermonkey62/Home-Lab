# Hardening an Ubuntu server and testing it with Kali

Locked down SSH and enabled a firewall on an Ubuntu Server VM, then checked the result from a separate Kali Linux VM.

All testing was done on my own lab network, against my own machines.

| Machine | Role |
|---|---|
| ubuntu-lab | Ubuntu Server 26.04 LTS, the target |
| kali-lab | Kali Linux, used for testing |
| Laptop | Windows, used to manage the server |

## Starting point

A service scan from Kali showed one open port, SSH. The server accepted password logins, so anyone on the network could try to guess a password.

```bash
nmap -sV <server-ip>
```

## 1. Create an SSH key and copy it to the server

Run on the laptop, in PowerShell.

```powershell
ssh-keygen -t ed25519
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | ssh <user>@<server-ip> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

Test the key with passwords not allowed for that one connection:

```powershell
ssh -o PasswordAuthentication=no <user>@<server-ip>
```

## 2. Turn off password and root logins

Run on ubuntu-lab, keeping a second session open as a way back in.

```bash
printf "PasswordAuthentication no\nKbdInteractiveAuthentication no\nPermitRootLogin no\n" | sudo tee /etc/ssh/sshd_config.d/10-hardening.conf
sudo sshd -t && sudo systemctl restart ssh
```

## 3. Turn on the firewall

Run on ubuntu-lab. SSH is allowed first so the connection is not cut off.

```bash
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status
```

## Results

Run on Kali.

```bash
nmap -sV <server-ip>
ssh <user>@<server-ip>
```

| Test | Result | Meaning |
|---|---|---|
| Port scan | 1 port open, 999 filtered | The firewall drops everything except SSH |
| Login without the key | `Permission denied (publickey)` | Password guessing no longer works |

## What went wrong

The first time password logins were turned off, new connections were refused. No key had been created yet, because the copy command used Command Prompt syntax in a PowerShell window.

An SSH session was still open, so the change was undone from there. The key was then created, copied, and tested before passwords were turned off again.

**Lesson:** Test the new way in before closing the old one.
