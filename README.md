# Tunneling Home: Securely Accessing My Kali Machine Anywhere with Azure and SSH

Hi everyone! I’m excited to share how I made my Kali Linux home machine accessible from anywhere, practically for free, despite a dynamic IP and a router that doesn’t support port forwarding. My passion for SSH tunneling began with Capture The Flag (CTF) challenges on TryHackMe, OverTheWire Bandit, and HackTheBox, where I discovered the power of `-L` and `-R` flags. SSH’s encryption ensures my data—coding sessions, RDP—stays secure on public networks. Using a Microsoft Azure VM as a jump host with a reverse SSH tunnel, I set up SSH and RDP access, costing nothing for the first 30 days and only pennies for the static IP for six months after. This setup has transformed how I code from college, letting me use my home machine seamlessly. Here’s how I did it, with Ubuntu 22.04 on the VM and Kali Linux at home. Always back up your systems before starting!

## 1. Selecting a Cloud Provider

My home network’s dynamic IP and lack of port forwarding required a cloud-based jump host to relay connections. My requirements were:

- A static IP or reliable hostname.
- Linux support for SSH tunnels and RDP relays.
- Minimal cost to avoid unexpected cloud bills.

I evaluated AWS EC2, Google Cloud, Oracle Cloud, and Microsoft Azure. AWS’s free tier was exhausted from past projects. Oracle’s free tier required a credit card, which I don’t have. Google Cloud demanded an upfront deposit, which didn’t fit my budget. Azure stood out with its easy signup, free trial credits covering a VM and static IP for 30 days, and only the static IP cost (a few dollars) for the next six months. After that, I’ll pay for the VM too (\~$5-10/month for a B1s tier). This makes it *almost free* for seven months, perfect for my budget! Azure’s global data centers provided low latency, and its portal was user-friendly. My paranoia about hidden cloud charges—those horror stories of massive bills—made Azure’s pricing transparency a relief.

I launched a small Ubuntu 22.04 VM (1 vCPU, 1GB RAM, 30GB SSD) with a static public IP as my jump host.

## 2. Setting up SSH for Remote Access

Directly exposing my Kali machine’s SSH port was impossible (no port forwarding) and risky (brute-force attacks). CTFs showed me SSH’s encryption strength, so I used the Azure VM as a jump host with a reverse tunnel to reach my home machine securely.

I used two SSH keys:

- **Key1** (`ikol_key`): Generated on Kali without a passphrase for an automated reverse tunnel. Its public key is in the VM’s `~/.ssh/authorized_keys`.
- **Key2**: Generated on the VM with a passphrase for security. I store it on my mobile for convenience, transferring it to my laptop when needed. Its public key is in Kali’s `~/.ssh/authorized_keys`. The passphrase ensures safety if the key is stolen.
- **Key3 (Abandoned)**: I considered a third key on the VM for direct access but dropped it—storing keys on a cloud VM was too risky. Instead, I reuse Key2 with SSH agent forwarding (`-A`) to avoid uploading it to the VM.

This keeps Key1 on Kali, Key2 secure with a passphrase, and no keys on the VM.

## 3. Configuring SSH Access

Here’s how I set up SSH with a reverse tunnel:

1. **Generate SSH Keys**:
   - On Kali: `ssh-keygen -t ed25519 -f ~/.ssh/ikol_key` (no passphrase for automation).
   - On VM: `ssh-keygen -t ed25519 -f ~/.ssh/key2` (with passphrase).
2. **Copy Public Keys**:
   - Key1 to VM: `ssh-copy-id -i ~/.ssh/ikol_key user@vm_ip` (from Kali).
   - Key2 to Kali: `ssh-copy-id -i ~/.ssh/key2 homeuser@home_local_ip` (from VM, via temporary LAN access).
3. **Set Up Reverse Tunnel**: On Kali, I created a systemd service for the reverse tunnel:

   ```ini
   [Unit]
   Description=Reverse SSH tunnel to Azure VM
   After=network-online.target ssh.service
   Wants=network-online.target ssh.service
   StartLimitIntervalSec=300
   StartLimitBurst=5
   
   [Service]
   User=root
   ExecStart=/usr/bin/ssh -i /root/.ssh/ikol_key -N -o ServerAliveInterval=60 -o ExitOnForwardFailure=yes -R 22022:localhost:22 user@vm_ip -C -q
   Restart=always
   RestartSec=10
   StandardOutput=journal
   StandardError=journal
   
   [Install]
   WantedBy=multi-user.target
   ```

   Enabled with: `sudo systemctl enable ssh-tunnel.service && sudo systemctl start ssh-tunnel.service`.
4. **Access Home Machine**: From my laptop, I use:

   ```bash
   ssh -A -J user@vm_ip -p 22022 homeuser@127.0.0.1
   ```

   The `-J` flag jumps through the VM to Kali’s SSH (port 22022 via reverse tunnel). The `-A` flag forwards my SSH agent, letting the VM use Key2 (loaded via `ssh-add ~/.ssh/key2`) without storing it on the VM. CTFs made `-L` intuitive, but `-R` took time to master—now it’s essential for my dynamic IP!

I disabled password authentication in `/etc/ssh/sshd_config` on both systems (`PasswordAuthentication no`) and restarted SSH (`sudo systemctl restart ssh`).

## 4. Setting up RDP Access (xrdp)

For GUI access to Kali, I needed a remote desktop solution. New to xrdp, I used ChatGPT for guidance and installed xrdp with XFCE, a lightweight desktop environment suited for Kali’s resource constraints. On Kali:

```bash
sudo apt update && sudo apt install xrdp xfce4 xfce4-goodies
echo "xfce4-session" > ~/.xsession
sudo systemctl enable xrdp && sudo systemctl start xrdp
```

Kali often runs as root, so I ensured `.xsession` was set for the user (or `/root/.xsession` for root) to start XFCE. I tweaked `/etc/xrdp/startwm.sh` to include `startxfce4` if XFCE didn’t launch properly. I configured xrdp to listen on port 6969 (arbitrarily chosen) by editing `/etc/xrdp/xrdp.ini`:

```ini
[globals]
port=6969
```

Then restarted xrdp: `sudo systemctl restart xrdp`.

I access RDP with:

```bash
ssh -A -J user@vm_ip -p 22022 homeuser@127.0.0.1 -L 6969:127.0.0.1:6969
```

I use Microsoft Remote Desktop (`mstsc`) to connect to `localhost:6969`, tunneling to Kali’s xrdp. I plan to switch to Guacamole for cross-platform access, as `mstsc` is Windows-only.

## 5. Optional Security Enhancements

Kali isn’t public-facing (no static IP, no port forwarding), so I skipped `ufw` or `iptables`, trusting my LAN. On the VM, I locked all ports except SSH (22) via Azure’s network security group. I avoided `ufw` or `iptables` since I access the VM from various networks, making IP restrictions impractical.

- **Fail2ban (VM Only)**: I set up fail2ban on the VM to protect SSH:

  ```ini
  [sshd]
  enabled = true
  port = ssh
  filter = sshd
  logpath = /var/log/auth.log
  maxretry = 3
  findtime = 10m
  bantime = 15m
  ```

  Installed with: `sudo apt install fail2ban`.
- **Knockd**: I plan to add port knocking to hide SSH ports (todo).
- **Monitoring**: I use `sudo journalctl -u ssh` and `sudo journalctl -u xrdp` to track sessions.

## 6. Helpful Commands for SSH Key Management

Here are cross-platform commands to manage SSH keys, which I found invaluable:

**macOS/Linux Setup**:

```bash
chmod 600 /path/to/key2
eval $(ssh-agent -s)
ssh-add /path/to/key2
ssh-add -l
ssh -i /path/to/key2 user@vm_ip
```

**macOS/Linux Cleanup**:

```bash
ssh-add -d /path/to/key2
ssh-add -D
eval $(ssh-agent -k)
rm -f /path/to/key2
```

**Windows (PowerShell) Setup**:

```powershell
icacls C:\temp\key2 /inheritance:r
icacls C:\temp\key2 /grant:r "$($env:USERNAME):(R)"
Get-Service ssh-agent | Set-Service -StartupType Manual
Start-Service ssh-agent
ssh-add C:\temp\key2
ssh-add -l
ssh -i C:\temp\key2 user@vm_ip
```

**Windows (PowerShell) Cleanup**:

```powershell
ssh-add -d C:\temp\key2
ssh-add -D
Stop-Service ssh-agent
Remove-Item C:\temp\key2
```

## Summary of Key Takeaways

- My dynamic IP and router’s limitations made a reverse SSH tunnel via an Azure VM essential—almost free for seven months!
- Key1 (`ikol_key`, no passphrase) powers the reverse tunnel; Key2 (passphrase-protected, stored on mobile) is reused with `-A` and `-J` for secure access.
- Ditching Key3 avoided storing keys on the VM, with agent forwarding as the safer solution.
- xrdp with XFCE on port 6969 and a tunnel (`-L 6969:127.0.0.1:6969`) enables GUI access, with Guacamole planned for cross-platform support.
- Fail2ban on the VM (not Kali) and planned knockd add security, while SSH’s encryption protects my data.
- This setup made coding from college seamless, blending CTF skills with real-world needs.
- I plan to use Apache Guacamole, which ables me to access the machine with just SSH and browser.

This project was a thrilling mix of CTF lessons and practical remote access. Tip: Store your passphrase-protected key on your mobile for easy access and choose unique ports like 6969 to avoid conflicts. 
