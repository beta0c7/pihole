# Pi-hole + Unbound Recursive DNS Setup

This project provides an automated Ansible playbook to deploy a secure, private, and recursive DNS solution using **Pi-hole** and **Unbound**.

## Features
- **Pi-hole**: Network-wide ad-blocking via DNS sinkhole.
- **Unbound**: A validating, recursive, caching DNS resolver.
- **Automatic Root Hints**: Monthly automatic updates via cron.
- **SSH Ready**: Pre-configured `ansible.cfg` for easy connection to your Raspberry Pi.

## Prerequisites
- A target machine running a Debian-based OS (e.g., Raspberry Pi OS).
- SSH enabled on the target machine.
- Ansible installed on your local host machine.

## How to Run

### 1. SSH Setup (Important)
Ensure you can SSH into your Pi from your host machine. It is highly recommended to use SSH keys:
```bash
ssh-copy-id pi@192.168.1.10
```
*If you haven't enabled SSH on your Pi, create an empty file named `ssh` in the boot partition of the SD card.*

### 2. Configure Variables
Open `pihole-unbound-setup.yml` and check the `vars` section:
- `pihole_interface`: Ensure this matches your Pi's interface (e.g., `eth0` or `wlan0`).

### 3. Execute Playbook
Run the following command:
```bash
ansible-playbook pihole-unbound-setup.yml --ask-become-pass
```
*Note: The playbook runs interactively. It will prompt you for the target IP, SSH user, SSH password, Pi-hole CIDR, and web password.*

### 4. Non-interactive Execution (Optional)
You can skip the prompts by passing variables directly using the `-e` flag:
```bash
ansible-playbook pihole-unbound-setup.yml --ask-become-pass \
  -e "target_host_ip=192.168.0.10 \
      target_ssh_user=sshuser \
      target_ssh_password=mypassword \
      pihole_ip_address_cidr=192.168.0.254/24 \
      pihole_webpassword=admin"
```
*Variables available: `target_host_ip`, `target_ssh_user`, `target_ssh_password`, `pihole_ip_address_cidr`, `pihole_webpassword`.*

## Troubleshooting SSH
If you have trouble connecting:
- Verify the Pi is reachable: `ping 192.168.1.10`
- Ensure the user you provide has sudo privileges.
- If you aren't using SSH keys, add `--ask-pass` to the `ansible-playbook` command (requires `sshpass` on your host).
