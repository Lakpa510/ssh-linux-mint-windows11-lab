![Lakpa Sherpa | IT Support Technician and Network Support Assistant](banner.gif)
# SSH Remote Access Lab | Linux Mint VM and Windows 11

<p align="center">By <b></b>Lakpa Sherpa</b>, IT Support Technician and Network Support Assistant, Kathmandu, Nepal.</br> 
GitHub: (https://github.com/lakpa510) | LinkedIn: (https://www.linkedin.com/in/-lakpasherpa/)</p align="center">

How to connect Windows 11 to a Linux Mint VM using SSH: this lab documents Secure Shell (SSH) remote access between a Windows 11 host and a Linux Mint virtual machine running in VMware, including OpenSSH server setup, password authentication, Ed25519 key generation and removal, password-only SSH configuration, SCP file transfer, verification, and troubleshooting.

**Skills proved:** SSH, OpenSSH, Linux Mint, Windows 11, VMware, TCP port 22, IP addressing, password authentication, SSH server configuration, Ed25519 key-based authentication and key management, SCP file transfer, remote troubleshooting

## Project Overview

This lab builds a real remote-support path between two operating systems. Windows 11 connects to the Linux Mint VM over SSH for command-line administration using password authentication. An Ed25519 key pair was generated on Windows, then removed as a key-management exercise, and the Mint SSH server was configured for password-only login with root login disabled. SCP was used successfully to transfer a file over the SSH connection, proving the connection is useful for day-to-day IT support work, not only login.

An optional final section reverses the direction: Linux Mint connects to the OpenSSH Server on Windows 11.

## Topology

```mermaid
flowchart LR
    WIN["Windows 11 Host<br/>SSH Client / OpenSSH Server"]
    VMNET["VMware NAT Network<br/>192.168.146.0/24"]
    MINT["Linux Mint VM<br/>OpenSSH Server<br/>192.168.146.10/24"]
    WIN -->|"SSH TCP 22"| VMNET
    VMNET --> MINT
    MINT -.->|"Optional reverse SSH TCP 22"| WIN
```

## Addressing Plan

| Device | Role | Interface | IP Address | Notes |
|---|---|---|---|---|
| Windows 11 host | SSH client | VMware VMnet8 adapter | Check with `ipconfig` | Usually `192.168.146.1` on this NAT network |
| Linux Mint VM | SSH server | `ens33` | `192.168.146.10/24` | Static IP |
| VMware NAT gateway | Gateway / DNS | - | `192.168.146.2` | Existing lab gateway |

> Replace `test` and `<windows-username>` in the commands below with the real usernames. Never publish a password or a private key in this repository.

## Prerequisites

- Windows 11 with VMware and a running Linux Mint VM
- Linux Mint VM reachable at `192.168.146.10`
- Administrator / `sudo` access on both systems
- Windows Terminal or PowerShell

First confirm basic connectivity before touching SSH:

```powershell
ping 192.168.146.10
```

```bash
ip -br addr
ip route
hostname
whoami
```

## Part A - Install OpenSSH Server on Linux Mint

Run on Linux Mint:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

Allow SSH through the Mint firewall if UFW is enabled:

```bash
sudo ufw allow OpenSSH
sudo ufw status
```

Verify that the server is listening on TCP port 22:

```bash
sudo ss -tulnp | grep :22
```

Expected result: `sshd` listening on `0.0.0.0:22` and/or `[::]:22`.

## Part B - Connect from Windows 11 to Linux Mint

Run in Windows PowerShell or Windows Terminal:

```powershell
ssh -V
ping 192.168.146.10
Test-NetConnection 192.168.146.10 -Port 22
```

Expected result: `TcpTestSucceeded : True`.

Now connect:

```powershell
ssh test@192.168.146.10
```

On the first connection, Windows shows the Mint host key fingerprint. Type `yes` only after confirming this is your own VM. Then prove the remote session:

```bash
whoami
hostname
ip -br addr
uptime
exit
```

## Part C - Generate an Ed25519 Key Pair

Password login works, but key-based login is the professional standard. Generate an Ed25519 key pair on Windows:

```powershell
ssh-keygen -t ed25519
```

Press Enter to accept the default location. A passphrase is recommended.

Copy only the **public** key to Linux Mint:

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | ssh test@192.168.146.10 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Test a new login. It should use the key instead of asking for the Mint account password:

```powershell
ssh test@192.168.146.10
```

### Optional hardening

Only after key login works, disable password and root login on Mint. Keep the current SSH session open while testing a second new session, so a mistake does not lock you out.

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
sudo nano /etc/ssh/sshd_config
```

Set:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Apply and verify:

```bash
sudo sshd -t
sudo systemctl restart ssh
sudo systemctl status ssh
```

## Part D - Restore Password-Only SSH Authentication

- Backed up the existing `authorized_keys` file.
- Removed the Windows client's Ed25519 public key from `authorized_keys`.
- Created an SSH server configuration drop-in.
- Enabled password authentication.
- Disabled public-key authentication.
- Disabled root SSH login.
- Validated SSH configuration using `sshd -t`.
- Restarted the SSH service.
- Successfully verified password-based SSH login from Windows 11.

### SSH Server Configuration

```text
PasswordAuthentication yes
PubkeyAuthentication no
PermitRootLogin no
```

### Commands Used

On Linux Mint:

```bash
cp ~/.ssh/authorized_keys ~/.ssh/authorized_keys.backup
sed -i '/lakpa-windows11-ssh-lab/d' ~/.ssh/authorized_keys
sudo tee /etc/ssh/sshd_config.d/99-password-login.conf > /dev/null <<'EOF'
PasswordAuthentication yes
PubkeyAuthentication no
PermitRootLogin no
EOF
sudo sshd -t
sudo systemctl restart ssh
```

Password login was tested from a new PowerShell window before deleting the Windows key files, keeping the original session open to avoid lockout:

```powershell
ssh -o PubkeyAuthentication=no test@192.168.146.10
Remove-Item $env:USERPROFILE\.ssh\id_ed25519
Remove-Item $env:USERPROFILE\.ssh\id_ed25519.pub
ssh test@192.168.146.10
```

Final result: normal SSH login prompts for the Linux password and succeeds. To use a key again later, remove `/etc/ssh/sshd_config.d/99-password-login.conf`, restart SSH, generate a new key pair, and copy the new public key to Mint.

## Part E - File Transfer with SCP

SCP file transfer was completed successfully in this lab. Run SCP from Windows PowerShell when Windows is the local side; a Windows drive path such as `E:\` is not understood inside the Linux session. Create a test file on Windows and copy it to Mint:

```powershell
"SSH lab file transfer test" | Out-File test.txt
scp test.txt test@192.168.146.10:~/
ssh test@192.168.146.10 "cat ~/test.txt"
```

This proves SSH is also a secure file-transfer channel for support work such as moving logs, scripts, and configuration backups.

## Part F - Optional: Connect from Linux Mint to Windows 11

Install and start OpenSSH Server on Windows. Run PowerShell as Administrator:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-Service sshd
```

Check that Windows is listening on port 22 and find the VMware VMnet8 address:

```powershell
netstat -an | findstr :22
ipconfig
```

From Linux Mint, test and connect to the Windows VMnet8 address:

```bash
ping -c 3 <windows-vmnet8-ip>
nc -vz <windows-vmnet8-ip> 22
ssh <windows-username>@<windows-vmnet8-ip>
```

After login, prove the Windows session:

```powershell
whoami
hostname
ipconfig
exit
```

Note: SSH password login to Windows needs the account password. A Windows Hello PIN does not work as an SSH password.

## Verification

| Check | Command | Expected Result |
|---|---|---|
| Mint IP address | `ip -br addr` | `ens33` shows `192.168.146.10/24` |
| SSH service | `systemctl status ssh` | `active (running)` |
| Listening port | `sudo ss -tulnp \| grep :22` | `sshd` listening on port 22 |
| Network reachability | `ping 192.168.146.10` | Replies with 0% loss |
| TCP port test | `Test-NetConnection 192.168.146.10 -Port 22` | `TcpTestSucceeded : True` |
| Remote login | `ssh test@192.168.146.10` | Mint shell prompt |
| Identity proof | `whoami` and `hostname` | Mint username and hostname |
| Password-only login | `ssh -o PubkeyAuthentication=no test@192.168.146.10` | Linux password prompt, login succeeds |
| Key removal | Normal `ssh` after deleting Windows key files | Password prompt, login succeeds |
| File transfer | `scp` from Windows PowerShell | File transferred successfully over SSH |

## Screenshots

Real screenshots from this lab, in the order the work was done.

| File | What it proves |
|---|---|
| `screenshot/01-install-openssh-server.png` | OpenSSH server installation on Linux Mint |
| `screenshot/02-ssh-service-status.png` | SSH service active and running on Linux Mint |
| `screenshot/03-ping-from-windows.png` | Windows 11 ping to the Mint VM with 0% packet loss |
| `screenshot/04-windows-port-test.png` | `Test-NetConnection` to TCP port 22 with `TcpTestSucceeded : True` |
| `screenshot/05-windows-to-mint-ssh-login.png` | First SSH login from Windows 11 to Linux Mint, host key accepted |
| `screenshot/06-ssh-key-based-login.png` | SSH login using the Ed25519 key, no password prompt |
| `screenshot/07-remove-public-key-linux-config.png` | Public key removed from `authorized_keys` and password-only SSH configuration applied on Mint |
| `screenshot/08-password-only-login-test.png` | Password-only login test with `PubkeyAuthentication=no` |
| `screenshot/09-remove-windows-key-final-login.png` | Windows key files deleted, final password login succeeds |
| `screenshot/10-scp-file-transfer.png` | SCP file transfer from Linux Mint to Windows 11, 100% complete |

![Installing OpenSSH server on Linux Mint with apt](screenshot/01-install-openssh-server.png)

![Linux Mint OpenSSH server service active and running](screenshot/02-ssh-service-status.png)

![Windows 11 ping to Linux Mint VM 192.168.146.10 with 0 percent packet loss](screenshot/03-ping-from-windows.png)

![Windows 11 Test-NetConnection to Linux Mint SSH port 22 succeeded](screenshot/04-windows-port-test.png)

![SSH login from Windows 11 PowerShell to Linux Mint VM accepting the host key](screenshot/05-windows-to-mint-ssh-login.png)

![SSH key-based login from Windows 11 to Linux Mint without a password prompt](screenshot/06-ssh-key-based-login.png)

![Removing the SSH public key and applying password-only SSH configuration on Linux Mint](screenshot/07-remove-public-key-linux-config.png)

![Testing password-only SSH login from Windows 11 with public-key authentication disabled](screenshot/08-password-only-login-test.png)

![Deleting the Ed25519 key files on Windows 11 and verifying password SSH login](screenshot/09-remove-windows-key-final-login.png)

![SCP file transfer from Linux Mint VM to Windows 11 completed 100 percent](screenshot/10-scp-file-transfer.png)

Before uploading, hide passwords, private keys, public IP addresses, and personal email addresses. A public key is safe to share; a private key must never be uploaded.

## Troubleshooting

| Problem | Likely Cause | Check |
|---|---|---|
| `ping` fails | VM stopped, wrong IP, or network adapter disconnected | VM power state, `ip -br addr`, VMware network adapter |
| `Connection refused` | SSH server not installed or not running | `systemctl status ssh`, `sudo ss -tulnp \| grep :22` |
| Connection times out | Firewall blocking TCP 22 | `sudo ufw status`, Windows Defender Firewall rule |
| `Permission denied` | Wrong username or password | `whoami` on Mint, Caps Lock, account password |
| `Permission denied (publickey)` | Key not copied or wrong file permissions | `~/.ssh` is `700`, `authorized_keys` is `600` |
| Host key verification failed | VM rebuilt or IP reused by another machine | Confirm the VM identity before removing the old entry with `ssh-keygen -R 192.168.146.10` |
| Windows reverse SSH login fails | OpenSSH Server stopped, firewall, or PIN used instead of password | `Get-Service sshd`, firewall rule, account password |

## Security Notes

- SSH encrypts the session on TCP port 22; Telnet does not.
- Key-based authentication is stronger than password-only login.
- Root SSH login should stay disabled.
- Keep a working session open when changing `sshd_config`, and test a second session before closing the first.
- Never commit `id_ed25519`, any private key, passwords, or unredacted configuration secrets to GitHub.

## What I Learned

- How an SSH client and server negotiate an encrypted session and verify host identity with a fingerprint
- Why a listening-port check (`ss`) and a TCP test (`Test-NetConnection`) separate a network problem from an SSH problem
- How an Ed25519 key pair is generated, and how to remove a key cleanly from both the client and the server
- How SCP transfers files over the SSH connection, and why the command must run on the side that owns the local path
- How `sshd_config` drop-in files control password, public-key, and root login, and why a second session should be tested before closing the first
- How VMware NAT addressing affects which IP address each side should connect to

## CV Line

Configured OpenSSH remote access between Windows 11 and a Linux Mint VMware VM, including static IP addressing, password authentication, SSH server configuration, Ed25519 key generation and removal, SCP file transfer, and connection troubleshooting.
<img src="footer-wave.gif" width="100%" alt=""/>
